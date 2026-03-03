# Steven's Integration Plan: Absurd + Ollama + Local LLM Workflows

## Overview

This document scopes out how to migrate Steven's existing overnight REPL loop setup
(`~/overnight-ralph.sh`) into a fully managed, durable workflow system using Absurd,
local Postgres, and Ollama — with the option to extend to cloud workers later.

---

## Current Setup

- **Script:** `~/overnight-ralph.sh`
- **Command:** `claude-ollama` (custom wrapper)
- **Default model:** GLM-4.7 Flash, 60B parameters, 8-bit quantized, 64k context window (~30GB RAM)
- **Hardware:** Apple M3 Ultra, 96GB unified RAM
- **Pattern:** Multiple REPL loops chained serially via bash, running overnight unattended
- **Approval:** `--dangerously-skip-approval` flag after first loop

### Limitations of Current Setup
- No crash recovery — if a loop fails at 3am, subsequent tasks never run
- No visibility into what ran, what failed, or what each step produced
- No easy way to mix models per task
- Serial only — no controlled concurrency even for lighter tasks

---

## Target Architecture

### Local Stack
| Component | Role |
|---|---|
| Postgres (local) | Single source of truth for all task state and checkpoints |
| Absurd Worker (Node.js) | Pulls tasks from queue, executes REPL loops as durable steps |
| Ollama | Serves local LLM models via API |
| Habitat UI | Local web dashboard to monitor tasks, inspect steps, debug failures |
| absurdctl CLI | Queue management, task spawning, debugging |

### Cloud Extension (Optional Later)
| Component | Role |
|---|---|
| Postgres (Railway or Supabase) | Shared state across local + cloud workers |
| RunPod Worker | Handles large model tasks (70B+) on GPU |
| Railway Worker | Handles small model tasks (3B–7B) cheaply |

---

## Model Registry

Steven has ~500GB of local models. Define a model registry to assign models to task types:

```yaml
models:
  heavy:
    name: glm4-flash
    ollama_model: glm4:60b-q8
    context_window: 64000
    ram_required_gb: 30
    max_concurrent: 1

  medium:
    name: qwen2.5-14b
    ollama_model: qwen2.5:14b-q8
    context_window: 32000
    ram_required_gb: 14
    max_concurrent: 2

  light:
    name: qwen2.5-7b
    ollama_model: qwen2.5:7b-q4
    context_window: 16000
    ram_required_gb: 5
    max_concurrent: 3
```

Tasks declare which model tier they need. The worker checks RAM availability before pulling
a new task, preventing overload.

---

## Task Definition Schema

Each overnight task becomes an Absurd task definition:

```typescript
{
  name: "task-name",
  model: "heavy" | "medium" | "light",       // maps to model registry
  mode: "serial" | "parallel",               // execution preference
  prompt: "path/to/prompt.md or inline",     // the REPL loop prompt
  workingDir: "~/projects/my-project",       // working directory for the loop
  maxSteps: 20,                              // max REPL iterations
  skipApproval: true,                        // --dangerously-skip-approval
  idempotencyKey: "task-name-2025-01-01",    // prevents duplicate runs
}
```

---

## Execution Modes

### Serial (current behavior, now crash-safe)
Tasks run one after another. If task 3 crashes, tasks 4–10 are still queued
and will run after task 3 resumes from its last checkpoint.

```
[Task 1] → [Task 2] → [Task 3 💥 resume] → [Task 4] → ...
```

### Parallel with RAM Budget
Light and medium tasks can run concurrently as long as total RAM usage
stays under a configured threshold (e.g., 80GB out of 96GB).

```
[Heavy Task 1: GLM 60B ~30GB]
[Light Task A: Qwen 7B  ~5GB]  ← runs concurrently
[Light Task B: Qwen 7B  ~5GB]  ← runs concurrently
```

The worker enforces this via a concurrency limiter per model tier.

---

## Step Structure for a REPL Loop Task

Each REPL loop task is broken into checkpointed steps:

```typescript
absurd.registerTask({ name: "overnight-task" }, async (params, ctx) => {

  // Step 1: Validate environment and prompt
  await ctx.step("validate", async () => {
    // check working dir exists, model is loaded in Ollama, etc.
  });

  // Step 2: Spawn the claude-ollama REPL loop
  await ctx.step("run-repl-loop", async () => {
    // spawn child process: claude-ollama --model glm4:60b-q8 --dangerously-skip-approval
    // stream output to logs
    // return exit code and summary
  });

  // Step 3: Capture and store output/artifacts
  await ctx.step("capture-output", async () => {
    // read any generated files, diffs, logs
    // store references in Postgres via Absurd
  });

  // Optional: sleep between tasks if needed
  await ctx.sleepFor("cooldown", 60); // 60 second cooldown
});
```

---

## Overnight Workflow Config

Replace `~/overnight-ralph.sh` with a config file and a single spawn command:

```json
{
  "queue": "overnight",
  "tasks": [
    {
      "name": "refactor-auth-module",
      "model": "heavy",
      "mode": "serial",
      "prompt": "Refactor the auth module to use JWT refresh tokens",
      "workingDir": "~/projects/myapp"
    },
    {
      "name": "write-tests-for-api",
      "model": "medium",
      "mode": "parallel",
      "prompt": "Write comprehensive tests for all API endpoints",
      "workingDir": "~/projects/myapp"
    },
    {
      "name": "update-docs",
      "model": "light",
      "mode": "parallel",
      "prompt": "Update README and API docs to reflect recent changes",
      "workingDir": "~/projects/myapp"
    }
  ]
}
```

Then run: `absurdctl spawn --config overnight-tasks.json`

---

## Local Setup Steps

1. **Install Postgres locally**
   ```bash
   brew install postgresql@16
   brew services start postgresql@16
   createdb absurd
   ```

2. **Initialize Absurd schema**
   ```bash
   ./absurdctl init --db absurd
   ./absurdctl create-queue --name overnight
   ```

3. **Install TypeScript SDK and create worker**
   ```bash
   cd ~/absurd-worker
   npm install absurd-sdk pg
   ```

4. **Start Habitat UI**
   ```bash
   cd habitat
   make build
   ./bin/habitat run -db-name absurd
   # Open http://localhost:3000
   ```

5. **Replace overnight-ralph.sh**
   - Convert each chained loop into a task definition JSON
   - Spawn all tasks at once via absurdctl
   - Worker handles ordering, concurrency, and crash recovery automatically

---

## Cloud Migration Path (Future)

When ready to extend to the cloud:

1. Move Postgres to Railway (or keep local and expose via Tailscale/ngrok)
2. Deploy a lightweight Absurd worker on Railway pointed at small Ollama models (3B–7B)
3. Deploy a GPU worker on RunPod for large model tasks
4. All workers share the same Postgres — tasks are distributed automatically by queue

No code changes needed — just update the `DATABASE_URL` environment variable per worker.

---

## Key Benefits Over Current bash Script

| Feature | overnight-ralph.sh | Absurd Setup |
|---|---|---|
| Crash recovery | ❌ starts over | ✅ resumes from last step |
| Visibility | ❌ terminal logs only | ✅ Habitat UI dashboard |
| Model selection per task | ❌ one global default | ✅ per-task model config |
| Parallel execution | ❌ manual | ✅ RAM-aware concurrency |
| Cloud extension | ❌ rewrite needed | ✅ just point to shared Postgres |
| Audit trail | ❌ none | ✅ every step result stored |

---

## Next Steps for Claude Code

1. Scaffold the Absurd worker project at `~/absurd-worker/`
2. Implement the model registry and RAM budget concurrency limiter
3. Build the task runner that wraps `claude-ollama` as a child process
4. Create the overnight task config JSON schema and loader
5. Write a migration script to convert existing `overnight-ralph.sh` into task configs
6. Set up Habitat and verify local Postgres connection
