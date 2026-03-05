# AskUserQuestion Runtime Toggle — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add a per-execution runtime toggle that lets users enable/disable Claude Code's AskUserQuestion tool from the Vibe Kanban UI.

**Architecture:** A shared `Arc<AtomicBool>` is created at execution spawn time, stored both in `ClaudeAgentClient` (for checking) and `LocalContainerService` (for API access). A new REST endpoint flips the bool. The frontend shows a toggle button in the chat toolbar during execution.

**Tech Stack:** Rust (axum, tokio, Arc<AtomicBool>), React/TypeScript, existing Vibe Kanban UI component library.

---

### Task 1: Add `questions_enabled` to `ClaudeAgentClient`

**Files:**
- Modify: `crates/executors/src/executors/claude/client.rs:1-58`

**Step 1: Add the field and update constructor**

Add `Arc<AtomicBool>` to the struct and constructor. The constructor accepts it as a parameter and stores it.

```rust
// At top of file, add import:
use std::sync::atomic::{AtomicBool, Ordering};

// In struct ClaudeAgentClient, add field:
pub struct ClaudeAgentClient {
    log_writer: LogWriter,
    approvals: Option<Arc<dyn ExecutorApprovalService>>,
    auto_approve: bool,
    repo_context: RepoContext,
    commit_reminder_prompt: String,
    cancel: CancellationToken,
    questions_enabled: Arc<AtomicBool>,
}

// Update constructor to accept and store it:
pub fn new(
    log_writer: LogWriter,
    approvals: Option<Arc<dyn ExecutorApprovalService>>,
    repo_context: RepoContext,
    commit_reminder_prompt: String,
    cancel: CancellationToken,
    questions_enabled: Arc<AtomicBool>,
) -> Arc<Self> {
    let auto_approve = approvals.is_none();
    Arc::new(Self {
        log_writer,
        approvals,
        auto_approve,
        repo_context,
        commit_reminder_prompt,
        cancel,
        questions_enabled,
    })
}
```

**Step 2: Add the deny message constant and gate in `on_can_use_tool`**

In the `on_can_use_tool` method (line 286), check `questions_enabled` before routing to `handle_question`:

```rust
// Add constant near the top of the file, after TOOL_DENY_PREFIX:
const QUESTIONS_DISABLED_MESSAGE: &str = "The user has disabled interactive questions for this session. Make your best judgment and proceed autonomously. IMPORTANT: Note what decision you made and why, and include it in your final summary so the user can review your choices.";

// In on_can_use_tool, replace the AskUserQuestion block:
if tool_name == ASK_USER_QUESTION_NAME {
    if !self.questions_enabled.load(Ordering::Relaxed) {
        return Ok(PermissionResult::Deny {
            message: QUESTIONS_DISABLED_MESSAGE.to_string(),
            interrupt: Some(false),
        });
    }
    if let Some(latest_tool_use_id) = tool_use_id {
        return self
            .handle_question(latest_tool_use_id, tool_name, input)
            .await;
    } else {
        tracing::warn!("AskUserQuestion without tool_use_id, cannot route to approval");
        return Ok(PermissionResult::Deny {
            message:
                "AskUserQuestion requires user interaction but no tool_use_id was provided"
                    .to_string(),
            interrupt: Some(false),
        });
    }
}
```

**Step 3: Compile check**

Run: `cargo check -p executors 2>&1 | tail -5`
Expected: Compilation errors in `claude.rs` where `ClaudeAgentClient::new` is called (missing argument). This is expected and fixed in Task 2.

**Step 4: Commit**

```bash
git add crates/executors/src/executors/claude/client.rs
git commit -m "feat: add questions_enabled AtomicBool to ClaudeAgentClient"
```

---

### Task 2: Thread `questions_enabled` through spawn and into `SpawnedChild`

**Files:**
- Modify: `crates/executors/src/executors/mod.rs:322-329`
- Modify: `crates/executors/src/executors/claude.rs:630-676`

**Step 1: Add `questions_enabled` to `SpawnedChild`**

```rust
// In crates/executors/src/executors/mod.rs, update SpawnedChild:
use std::sync::atomic::AtomicBool;

#[derive(Debug)]
pub struct SpawnedChild {
    pub child: AsyncGroupChild,
    pub exit_signal: Option<ExecutorExitSignal>,
    pub cancel: Option<CancellationToken>,
    pub questions_enabled: Option<Arc<AtomicBool>>,
}

// Update the From<AsyncGroupChild> impl:
impl From<AsyncGroupChild> for SpawnedChild {
    fn from(child: AsyncGroupChild) -> Self {
        Self {
            child,
            exit_signal: None,
            cancel: None,
            questions_enabled: None,
        }
    }
}
```

**Step 2: Create and pass `Arc<AtomicBool>` in `spawn_internal`**

In `crates/executors/src/executors/claude.rs`, in the `spawn_internal` method (around line 630):

```rust
// After line 630 (let cancel = CancellationToken::new();), add:
let questions_enabled = Arc::new(AtomicBool::new(true));
let questions_enabled_for_client = questions_enabled.clone();

// Update ClaudeAgentClient::new call (line 640) to pass questions_enabled:
let client = ClaudeAgentClient::new(
    log_writer.clone(),
    approvals_clone,
    repo_context,
    commit_reminder_prompt,
    cancel_for_task.clone(),
    questions_enabled_for_client,
);

// Update the return value (line 672) to include questions_enabled:
Ok(SpawnedChild {
    child,
    exit_signal: None,
    cancel: Some(cancel),
    questions_enabled: Some(questions_enabled),
})
```

Add the import at the top of `claude.rs`:

```rust
use std::sync::atomic::AtomicBool;
```

**Step 3: Compile check**

Run: `cargo check -p executors 2>&1 | tail -5`
Expected: PASS (or warnings from other crates about unused field, which is fine)

**Step 4: Commit**

```bash
git add crates/executors/src/executors/mod.rs crates/executors/src/executors/claude.rs
git commit -m "feat: thread questions_enabled through SpawnedChild"
```

---

### Task 3: Store `questions_enabled` per-execution in `LocalContainerService`

**Files:**
- Modify: `crates/local-deployment/src/container.rs:68-88` (struct fields)
- Modify: `crates/local-deployment/src/container.rs:1254-1337` (start_execution_inner)

**Step 1: Add per-execution storage HashMap**

In the `LocalContainerService` struct, add a new field:

```rust
use std::sync::atomic::AtomicBool;

// Add field after exit_monitor_handles:
questions_enabled_flags: Arc<RwLock<HashMap<Uuid, Arc<AtomicBool>>>>,
```

Initialize it in `LocalContainerService::new()` (find the constructor and add):

```rust
questions_enabled_flags: Arc::new(RwLock::new(HashMap::new())),
```

**Step 2: Store the flag after spawning**

In `start_execution_inner` (around line 1320, after `add_child_to_store`), add:

```rust
// Store questions_enabled flag if provided
if let Some(qe) = spawned.questions_enabled {
    self.questions_enabled_flags
        .write()
        .await
        .insert(execution_process.id, qe);
}
```

**Step 3: Add accessor methods**

Add two public methods to `LocalContainerService`:

```rust
pub async fn get_questions_enabled(&self, process_id: &Uuid) -> Option<Arc<AtomicBool>> {
    self.questions_enabled_flags.read().await.get(process_id).cloned()
}
```

**Step 4: Clean up on stop**

In the `stop_execution` method (find where other per-execution state is cleaned up), add:

```rust
self.questions_enabled_flags.write().await.remove(&execution_process.id);
```

**Step 5: Compile check**

Run: `cargo check -p local-deployment 2>&1 | tail -5`
Expected: PASS

**Step 6: Commit**

```bash
git add crates/local-deployment/src/container.rs
git commit -m "feat: store questions_enabled flag per execution in LocalContainerService"
```

---

### Task 4: Add REST API endpoints

**Files:**
- Create: `crates/server/src/routes/questions.rs`
- Modify: `crates/server/src/routes/mod.rs` (add route)

**Step 1: Check existing route registration pattern**

Read `crates/server/src/routes/mod.rs` to see how routes are registered.

**Step 2: Create the route handler file**

Create `crates/server/src/routes/questions.rs`:

```rust
use axum::{
    Router,
    extract::State,
    http::StatusCode,
    response::Json as ResponseJson,
    routing::{get, put},
};
use deployment::Deployment;
use serde::{Deserialize, Serialize};
use std::sync::atomic::Ordering;
use uuid::Uuid;

use crate::DeploymentImpl;

#[derive(Deserialize)]
pub struct SetQuestionsEnabled {
    pub enabled: bool,
}

#[derive(Serialize)]
pub struct QuestionsEnabledResponse {
    pub enabled: bool,
}

pub async fn set_questions_enabled(
    State(deployment): State<DeploymentImpl>,
    axum::extract::Path(id): axum::extract::Path<Uuid>,
    ResponseJson(body): ResponseJson<SetQuestionsEnabled>,
) -> Result<ResponseJson<QuestionsEnabledResponse>, StatusCode> {
    let flag = deployment
        .container()
        .get_questions_enabled(&id)
        .await
        .ok_or(StatusCode::NOT_FOUND)?;

    flag.store(body.enabled, Ordering::Relaxed);

    Ok(ResponseJson(QuestionsEnabledResponse {
        enabled: body.enabled,
    }))
}

pub async fn get_questions_enabled(
    State(deployment): State<DeploymentImpl>,
    axum::extract::Path(id): axum::extract::Path<Uuid>,
) -> Result<ResponseJson<QuestionsEnabledResponse>, StatusCode> {
    let flag = deployment
        .container()
        .get_questions_enabled(&id)
        .await
        .ok_or(StatusCode::NOT_FOUND)?;

    Ok(ResponseJson(QuestionsEnabledResponse {
        enabled: flag.load(Ordering::Relaxed),
    }))
}

pub fn router() -> Router<DeploymentImpl> {
    Router::new().route(
        "/execution-processes/{id}/questions-enabled",
        put(set_questions_enabled).get(get_questions_enabled),
    )
}
```

**Step 3: Register in mod.rs**

In `crates/server/src/routes/mod.rs`, add `mod questions;` and merge `questions::router()` into the main router (follow the same pattern as `approvals::router()`).

**Step 4: Expose `get_questions_enabled` via `ContainerService` trait**

The route calls `deployment.container().get_questions_enabled()`. This method needs to be on the `ContainerService` trait (or accessible through the deployment). Check how `stop_execution_process` route accesses the container — it likely goes through the `Deployment` trait. Add `get_questions_enabled` to the `ContainerService` trait with a default impl returning `None`, and implement it on `LocalContainerService`.

**Step 5: Compile check**

Run: `cargo check -p server 2>&1 | tail -10`
Expected: PASS

**Step 6: Commit**

```bash
git add crates/server/src/routes/questions.rs crates/server/src/routes/mod.rs
git commit -m "feat: add GET/PUT /execution-processes/{id}/questions-enabled endpoints"
```

---

### Task 5: Add frontend API client function

**Files:**
- Modify: `packages/web-core/src/shared/lib/api.ts:1072-1088`

**Step 1: Add the API functions**

After the `approvalsApi` object, add:

```typescript
// Questions toggle API
export const questionsApi = {
  get: async (processId: string): Promise<{ enabled: boolean }> => {
    const res = await makeRequest(
      `/api/execution-processes/${processId}/questions-enabled`
    );
    return handleApiResponse<{ enabled: boolean }>(res);
  },

  set: async (
    processId: string,
    enabled: boolean
  ): Promise<{ enabled: boolean }> => {
    const res = await makeRequest(
      `/api/execution-processes/${processId}/questions-enabled`,
      {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ enabled }),
      }
    );
    return handleApiResponse<{ enabled: boolean }>(res);
  },
};
```

**Step 2: Commit**

```bash
git add packages/web-core/src/shared/lib/api.ts
git commit -m "feat: add questionsApi client for questions-enabled toggle"
```

---

### Task 6: Add toggle button to `SessionChatBox` UI component

**Files:**
- Modify: `packages/ui/src/components/SessionChatBox.tsx:69-76` (add active state to toolbar item)
- Modify: `packages/ui/src/components/SessionChatBox.tsx:866-875` (render with active style)

**Step 1: Extend `SessionToolbarActionItem` to support toggle state**

```typescript
export interface SessionToolbarActionItem {
  id: string;
  icon: Icon;
  label: string;
  tooltip?: string;
  onClick: () => void;
  disabled?: boolean;
  active?: boolean;       // NEW: toggle active state
  showWhenRunning?: boolean;  // NEW: override isRunning disable
}
```

**Step 2: Update rendering to use active style and respect `showWhenRunning`**

In the toolbar rendering section (around line 866):

```tsx
{toolbarActions?.items.map((item) => (
  <ToolbarIconButton
    key={item.id}
    icon={item.icon}
    aria-label={item.label}
    title={item.tooltip}
    onClick={item.onClick}
    disabled={
      isDisabled ||
      (!item.showWhenRunning && isRunning) ||
      Boolean(item.disabled)
    }
    data-active={item.active ? '' : undefined}
    className={item.active ? 'text-accent-foreground' : undefined}
  />
))}
```

**Step 3: Commit**

```bash
git add packages/ui/src/components/SessionChatBox.tsx
git commit -m "feat: extend SessionToolbarActionItem with active and showWhenRunning"
```

---

### Task 7: Wire toggle into `SessionChatBoxContainer`

**Files:**
- Modify: `packages/web-core/src/features/workspace-chat/ui/SessionChatBoxContainer.tsx`

**Step 1: Add state and API call**

Near the top of the component (after existing hooks), add:

```typescript
import { questionsApi } from '@/shared/lib/api';
import { ChatBubbleIcon } from '@radix-ui/react-icons'; // or a suitable icon

// Inside the component:
const [questionsEnabled, setQuestionsEnabled] = useState(true);

// Get the running process ID
const runningProcessId = processes?.find(
  (p) => p.status === ExecutionProcessStatus.Running
)?.id;

// Reset to true when a new execution starts
useEffect(() => {
  setQuestionsEnabled(true);
}, [runningProcessId]);

const handleToggleQuestions = useCallback(async () => {
  if (!runningProcessId) return;
  const newValue = !questionsEnabled;
  setQuestionsEnabled(newValue);
  try {
    await questionsApi.set(runningProcessId, newValue);
  } catch {
    // Revert on failure
    setQuestionsEnabled(!newValue);
  }
}, [runningProcessId, questionsEnabled]);
```

**Step 2: Add to toolbar items**

In the `toolbarActionItems` memo (around line 710), append the questions toggle item after the existing items:

```typescript
const toolbarActionItems = useMemo(() => {
  const items = toolbarActionsList.flatMap((action) => {
    // ... existing code ...
  });

  // Add questions toggle when execution is running
  if (runningProcessId) {
    items.push({
      id: 'toggle-questions',
      icon: ChatBubbleIcon,
      label: questionsEnabled
        ? 'Disable agent questions'
        : 'Enable agent questions',
      tooltip: questionsEnabled
        ? 'Agent can ask you questions — click to disable'
        : 'Agent will decide autonomously — click to enable questions',
      onClick: handleToggleQuestions,
      active: questionsEnabled,
      showWhenRunning: true,
    });
  }

  return items;
}, [
  toolbarActionsList,
  actionCtx,
  handleToolbarAction,
  runningProcessId,
  questionsEnabled,
  handleToggleQuestions,
]);
```

**Step 3: Verify the UI compiles**

Run: `pnpm run check`
Expected: PASS

**Step 4: Commit**

```bash
git add packages/web-core/src/features/workspace-chat/ui/SessionChatBoxContainer.tsx
git commit -m "feat: add questions toggle button to session chat toolbar"
```

---

### Task 8: Format, lint, and final verification

**Files:** All modified files

**Step 1: Format**

Run: `pnpm run format`

**Step 2: Lint**

Run: `pnpm run lint`

**Step 3: Rust tests**

Run: `cargo test -p executors -- claude`
Expected: All tests pass

**Step 4: Type check**

Run: `pnpm run check`
Expected: PASS

**Step 5: Commit any formatting changes**

```bash
git add -A
git commit -m "chore: format and lint"
```
