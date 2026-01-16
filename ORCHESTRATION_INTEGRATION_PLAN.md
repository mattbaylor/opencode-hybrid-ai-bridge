# Orchestration Integration Plan: Routing Brain for espace & edify-lm

## Executive Summary

This document provides a **step-by-step implementation plan** to integrate the adaptive routing brain into both production orchestration systems:

1. **espace** - Enterprise .NET app with 7-agent workflow (~$35/month cloud costs)
2. **edify-lm** - SAAS email platform with 6-agent workflow (~$2-3/month cloud costs)

**Goal**: Reduce combined costs by 80-85% while maintaining quality, adding privacy controls, and improving local inference speed.

**Timeline**: 6 weeks (4 weeks implementation + 2 weeks testing/tuning)

**Expected Savings**: $137 over 6 months

---

## Table of Contents

1. [Prerequisites & Setup](#prerequisites--setup)
2. [Phase 0: Foundation (Week 1)](#phase-0-foundation-week-1)
3. [Phase 1: Router Core Implementation (Week 2)](#phase-1-router-core-implementation-week-2)
4. [Phase 2: espace Integration (Week 3)](#phase-2-espace-integration-week-3)
5. [Phase 3: edify-lm Integration (Week 4)](#phase-3-edify-lm-integration-week-4)
6. [Phase 4: Testing & Validation (Week 5)](#phase-4-testing--validation-week-5)
7. [Phase 5: Optimization & Tuning (Week 6)](#phase-5-optimization--tuning-week-6)
8. [Migration Checklist](#migration-checklist)
9. [Rollback Plan](#rollback-plan)
10. [Success Metrics](#success-metrics)

---

## Prerequisites & Setup

### Hardware Requirements

**Current State:**
- P40 GPUs (24GB VRAM each) - available
- 128GB system RAM - available
- Fast local storage for models - required

**Setup Tasks:**
- [ ] Install Ollama on P40 machine
- [ ] Install vLLM (optional, for advanced users)
- [ ] Verify GPU drivers (nvidia-smi working)
- [ ] Verify CUDA toolkit installed
- [ ] Test basic Ollama inference

### Software Requirements

**OpenCode:**
- [ ] Update OpenCode to latest version (weeks-old copy at ~/repo/opencode)
- [ ] Verify OpenCode builds successfully
- [ ] Test basic agent functionality

**Cloud Providers:**
- [ ] GitHub Copilot access (Anthropic models) - already configured
- [ ] OpenRouter account (optional, for fallback)
- [ ] Verify API keys working

### Model Downloads

**Recommended Warm Pool (3-4 models):**

```bash
# Coding specialist (6.7GB)
ollama pull deepseek-coder:6.7b

# General purpose, large context (4.7GB)
ollama pull qwen2.5:7b

# Fast, lightweight (4GB)
ollama pull llama3.1:8b

# Optional: Larger model for complex tasks (13GB)
ollama pull codestral:22b
```

**Total VRAM Usage:** ~15-18GB (fits comfortably on one P40)

### Benchmark Performance

Run benchmarks to establish baseline:

```bash
# Test inference speed
ollama run qwen2.5:7b "Write a function to calculate factorial"

# Measure tokens/sec
time ollama run deepseek-coder:6.7b "Explain async/await in JavaScript" --verbose
```

**Target Performance:**
- Time to first token: < 500ms
- Decode speed: > 30 tokens/sec
- Cold start: < 5 seconds

---

## Phase 0: Foundation (Week 1)

### Day 1-2: Router Core Infrastructure

#### Task 0.1: Create Router Package Structure

```bash
cd ~/repo/opencode/packages
mkdir -p router-adaptive/src/{hardware,engine,cloud,registry,router,monitor,init}
cd router-adaptive
npm init -y
```

**File Structure:**
```
packages/router-adaptive/
├── src/
│   ├── hardware/
│   │   ├── detector.ts       # GPU/CPU detection
│   │   └── benchmark.ts      # Performance benchmarking
│   ├── engine/
│   │   ├── scanner.ts        # Inference engine discovery
│   │   ├── ollama.ts         # Ollama integration
│   │   └── vllm.ts           # vLLM integration (optional)
│   ├── cloud/
│   │   ├── scanner.ts        # Cloud provider discovery
│   │   ├── anthropic.ts      # Anthropic via GitHub Copilot
│   │   └── openrouter.ts     # OpenRouter fallback
│   ├── registry/
│   │   ├── index.ts          # Model registry
│   │   └── capabilities.ts   # Capability inference
│   ├── router/
│   │   ├── adaptive.ts       # Main routing logic
│   │   ├── strategies.ts     # Routing strategies
│   │   └── fallback.ts       # Fallback handling
│   ├── monitor/
│   │   ├── health.ts         # Engine health monitoring
│   │   ├── metrics.ts        # Cost/performance tracking
│   │   └── budget.ts         # Budget enforcement
│   └── init/
│       └── autoconfig.ts     # Zero-config initialization
├── package.json
└── tsconfig.json
```

#### Task 0.2: Implement Hardware Detection

Create `src/hardware/detector.ts`:

```typescript
// Detect P40 GPUs
export async function detectGPU() {
  try {
    const output = await exec("nvidia-smi --query-gpu=name,memory.total,memory.free --format=csv,noheader")
    const lines = output.trim().split("\n")
    
    return lines.map(line => {
      const [name, total, free] = line.split(",")
      return {
        name: name.trim(),
        vramTotalGB: parseFloat(total) / 1024,
        vramFreeGB: parseFloat(free) / 1024,
      }
    })
  } catch (err) {
    return []
  }
}
```

**Test:**
```bash
npm test -- hardware.test.ts
# Expected: Detects P40s with 24GB VRAM
```

#### Task 0.3: Implement Engine Scanner

Create `src/engine/scanner.ts`:

```typescript
// Scan for Ollama
export async function scanOllama(): Promise<Engine | null> {
  try {
    const response = await fetch("http://localhost:11434/api/tags", {
      signal: AbortSignal.timeout(1000)
    })
    
    if (response.ok) {
      const data = await response.json()
      return {
        id: "ollama",
        name: "Ollama",
        endpoint: "http://localhost:11434",
        status: "running",
        models: data.models.map(m => ({
          id: m.name,
          sizeGB: parseModelSize(m.size),
        }))
      }
    }
  } catch (err) {
    return null
  }
}
```

**Test:**
```bash
# Start Ollama
ollama serve

# Run scanner test
npm test -- engine-scanner.test.ts
# Expected: Detects Ollama with downloaded models
```

### Day 3-4: Model Registry & Capability Inference

#### Task 0.4: Build Model Registry

Create `src/registry/index.ts`:

```typescript
export class ModelRegistry {
  private models: Model[] = []

  async initialize() {
    // Scan local engines
    const ollama = await scanOllama()
    if (ollama) {
      for (const model of ollama.models) {
        this.models.push({
          id: `ollama/${model.id}`,
          engine: "ollama",
          type: "local",
          capabilities: inferCapabilities(model.id),
          costClass: "free",
          privacy: "local_only",
          sizeGB: model.sizeGB,
        })
      }
    }

    // Scan cloud providers
    const githubCopilot = await scanGitHubCopilot()
    if (githubCopilot) {
      this.models.push({
        id: "github-copilot/claude-opus-4.5",
        type: "cloud",
        capabilities: ["reasoning", "coding", "vision"],
        costClass: "high",
        privacy: "cloud_ok",
      })
      this.models.push({
        id: "github-copilot/claude-sonnet-4.5",
        type: "cloud",
        capabilities: ["reasoning", "coding"],
        costClass: "medium",
        privacy: "cloud_ok",
      })
    }
  }

  listModels(filter?: Partial<Model>): Model[] {
    if (!filter) return [...this.models]
    
    return this.models.filter(m => {
      for (const [key, value] of Object.entries(filter)) {
        if (m[key] !== value) return false
      }
      return true
    })
  }
}
```

#### Task 0.5: Capability Inference

Create `src/registry/capabilities.ts`:

```typescript
export function inferCapabilities(modelId: string): Capability[] {
  const lower = modelId.toLowerCase()
  const caps: Capability[] = []

  // Coding models
  if (lower.includes("code") || lower.includes("qwen") || lower.includes("deepseek")) {
    caps.push("coding")
  }

  // Reasoning models
  if (lower.includes("claude") || lower.includes("gpt-4") || lower.includes("o1")) {
    caps.push("reasoning")
  }

  // General purpose
  if (lower.includes("llama") || lower.includes("mistral")) {
    caps.push("general")
  }

  return caps.length > 0 ? caps : ["general"]
}
```

**Test:**
```bash
npm test -- capability-inference.test.ts
# Expected: Correctly infers capabilities from model names
```

### Day 5: Routing Strategy Implementation

#### Task 0.6: Adaptive Router Core

Create `src/router/adaptive.ts`:

```typescript
export class AdaptiveRouter {
  constructor(private registry: ModelRegistry) {}

  async route(options: RoutingOptions): Promise<RoutingResult> {
    const { task, constraints } = options

    // Get all available models
    let candidates = this.registry.listModels()

    // Apply privacy constraint
    if (constraints.privacy === "local_only") {
      candidates = candidates.filter(m => m.privacy === "local_only")
    }

    // Apply cost constraint
    if (constraints.cost) {
      candidates = candidates.filter(m => m.costClass === constraints.cost)
    }

    // Infer task type
    const taskType = this.inferTaskType(task)

    // Filter by capability
    if (taskType === "coding") {
      candidates = candidates.filter(m => 
        m.capabilities.includes("coding") || m.capabilities.includes("reasoning")
      )
    } else if (taskType === "reasoning") {
      candidates = candidates.filter(m => m.capabilities.includes("reasoning"))
    }

    // Prefer local if mode is "auto"
    if (constraints.mode === "auto") {
      const localModels = candidates.filter(m => m.type === "local")
      if (localModels.length > 0) {
        candidates = localModels
      }
    }

    // Rank by preference: local > fast > cheap
    candidates.sort((a, b) => {
      if (a.type === "local" && b.type !== "local") return -1
      if (a.type !== "local" && b.type === "local") return 1
      if (a.costClass === "free" && b.costClass !== "free") return -1
      if (a.costClass !== "free" && b.costClass === "free") return 1
      return 0
    })

    if (candidates.length === 0) {
      throw new Error("No models match routing constraints")
    }

    return {
      model: candidates[0],
      fallback: candidates.slice(1, 3),
      explanation: this.generateExplanation(candidates[0], taskType),
    }
  }

  private inferTaskType(task: string): TaskType {
    const lower = task.toLowerCase()
    if (lower.includes("debug") || lower.includes("fix")) return "coding"
    if (lower.includes("plan") || lower.includes("design")) return "reasoning"
    if (lower.includes("search") || lower.includes("find")) return "exploration"
    return "general"
  }

  private generateExplanation(model: Model, taskType: string): string {
    return `Selected ${model.id} for ${taskType} task (${model.type}, ${model.costClass})`
  }
}
```

**Test:**
```bash
npm test -- adaptive-router.test.ts
# Expected: Routes correctly based on task type and constraints
```

### Day 6-7: Integration with OpenCode Core

#### Task 0.7: Router Plugin Interface

Create OpenCode core integration in `packages/opencode/src/router/index.ts`:

```typescript
export namespace Router {
  let instance: AdaptiveRouter | null = null

  export function register(router: AdaptiveRouter) {
    instance = router
  }

  export function isAvailable(): boolean {
    return instance !== null
  }

  export async function route(options: RoutingOptions): Promise<RoutingResult> {
    if (!instance) {
      throw new Error("Router not initialized")
    }
    return instance.route(options)
  }
}
```

#### Task 0.8: Update Config Schema

Modify `packages/opencode/src/config/config.ts`:

```typescript
export const RouterConfig = z.object({
  enabled: z.boolean().default(false),
  defaultMode: z.enum(["auto", "local", "cloud", "quality"]).default("auto"),
  defaultPrivacy: z.enum(["local_only", "allow_cloud"]).default("allow_cloud"),
  warmModels: z.object({
    keepLoaded: z.array(z.string()).optional(),
  }).optional(),
  maxMonthlyBudget: z.number().optional(),
})

// Add to Info schema
export const Info = z.object({
  // ... existing fields ...
  router: RouterConfig.optional(),
})
```

#### Task 0.9: Update Agent Schema

Modify `packages/opencode/src/agent/agent.ts`:

```typescript
export const Info = z.object({
  // ... existing fields ...
  routing: z.object({
    mode: z.enum(["auto", "local", "cloud", "quality"]).optional(),
    privacy: z.enum(["local_only", "allow_cloud"]).optional(),
    capabilities: z.array(z.string()).optional(),
    cost: z.enum(["free", "low", "medium", "high"]).optional(),
  }).optional(),
})
```

**Test:**
```bash
cd ~/repo/opencode
npm run build
npm test
# Expected: All tests pass, schemas validate
```

---

## Phase 1: Router Core Implementation (Week 2)

### Day 8-9: Implement SessionPrompt Integration

#### Task 1.1: Add Routing to Model Resolution

Modify `packages/opencode/src/session/prompt.ts`:

```typescript
async function resolveModel(
  session: Session,
  agent?: Agent.Info
): Promise<{ modelID: string; providerID: string }> {
  const cfg = await Config.get()

  // Check if routing is enabled
  if (cfg.router?.enabled && Router.isAvailable()) {
    // Check if agent has explicit model (skip routing)
    if (agent?.model && !agent.routing) {
      return agent.model
    }

    // Build routing constraints
    const constraints: RoutingConstraints = {
      mode: agent?.routing?.mode ?? cfg.router.defaultMode,
      privacy: agent?.routing?.privacy ?? cfg.router.defaultPrivacy,
      capabilities: agent?.routing?.capabilities,
      cost: agent?.routing?.cost,
    }

    // Get task description from recent messages
    const task = inferTaskFromSession(session)

    try {
      const result = await Router.route({ task, constraints })
      
      log.info("Router selected model", {
        model: result.model.id,
        explanation: result.explanation,
      })

      // Parse provider/model from result
      const [providerID, modelID] = result.model.id.split("/")
      return { modelID, providerID }
    } catch (err) {
      log.warn("Routing failed, using fallback", { error: err })
      // Fall through to default behavior
    }
  }

  // Existing fallback logic
  if (agent?.model) return agent.model
  return { modelID: session.modelID, providerID: session.providerID }
}

function inferTaskFromSession(session: Session): string {
  // Get last user message
  const lastUserMsg = session.messages
    .filter(m => m.role === "user")
    .pop()

  return lastUserMsg?.content ?? "general task"
}
```

**Test:**
```typescript
// test/router-integration.test.ts
describe("Router Integration", () => {
  it("routes to local model for simple coding task", async () => {
    const session = createTestSession({
      messages: [{ role: "user", content: "Fix this bug in the code" }]
    })
    
    const model = await resolveModel(session)
    
    expect(model.providerID).toBe("ollama")
    expect(model.modelID).toMatch(/qwen|deepseek/)
  })

  it("routes to cloud model for complex reasoning", async () => {
    const session = createTestSession({
      messages: [{ role: "user", content: "Design a microservices architecture" }]
    })
    
    const model = await resolveModel(session)
    
    expect(model.providerID).toBe("github-copilot")
    expect(model.modelID).toMatch(/claude/)
  })
})
```

### Day 10-11: Implement Task Tool Integration

#### Task 1.2: Add Routing to Subagent Spawning

Modify `packages/opencode/src/tool/task.ts`:

```typescript
async execute(params: TaskParams, ctx: ToolContext) {
  const agent = await Agent.get(params.subagent_type)
  const cfg = await Config.get()

  let model: { modelID: string; providerID: string }

  // Check if routing is enabled for this agent
  if (cfg.router?.enabled && Router.isAvailable() && agent?.routing) {
    const constraints: RoutingConstraints = {
      mode: agent.routing.mode ?? cfg.router.defaultMode,
      privacy: agent.routing.privacy ?? cfg.router.defaultPrivacy,
      capabilities: agent.routing.capabilities,
      cost: agent.routing.cost,
    }

    try {
      const result = await Router.route({
        task: params.prompt,
        constraints,
      })

      const [providerID, modelID] = result.model.id.split("/")
      model = { modelID, providerID }

      log.info("Router selected model for subagent", {
        agent: params.subagent_type,
        model: result.model.id,
      })
    } catch (err) {
      log.warn("Subagent routing failed, using fallback", { error: err })
      model = agent.model ?? ctx.session.model
    }
  } else {
    // Use explicit agent model or session model
    model = agent?.model ?? ctx.session.model
  }

  // Spawn subagent with selected model
  return spawnSubagent({
    ...params,
    model,
  })
}
```

**Test:**
```typescript
describe("Task Tool Routing", () => {
  it("routes subagent to local model when privacy=local_only", async () => {
    const agent = {
      name: "investigator",
      routing: {
        mode: "auto",
        privacy: "local_only",
      }
    }

    const result = await taskTool.execute({
      subagent_type: "investigator",
      prompt: "Find all API endpoints"
    }, ctx)

    expect(result.model.providerID).toBe("ollama")
  })
})
```

### Day 12-14: Metrics & Monitoring

#### Task 1.3: Implement Cost Tracking

Create `src/monitor/metrics.ts`:

```typescript
export class MetricsCollector {
  private calls: CallRecord[] = []

  recordCall(record: CallRecord) {
    this.calls.push({
      ...record,
      timestamp: Date.now(),
    })
  }

  getStats(modelId: string) {
    const modelCalls = this.calls.filter(r => r.modelId === modelId)
    
    return {
      totalCalls: modelCalls.length,
      avgLatency: avg(modelCalls.map(r => r.latency)),
      successRate: modelCalls.filter(r => r.success).length / modelCalls.length,
      estimatedCost: sum(modelCalls.map(r => r.estimatedCost)),
    }
  }

  exportToCSV(filepath: string) {
    const csv = this.calls.map(r => [
      r.timestamp,
      r.modelId,
      r.task,
      r.latency,
      r.success,
      r.estimatedCost,
    ].join(",")).join("\n")

    fs.writeFileSync(filepath, csv)
  }
}
```

#### Task 1.4: Budget Enforcement

Create `src/monitor/budget.ts`:

```typescript
export class BudgetEnforcer {
  private spent = 0
  private maxBudget: number

  constructor(maxMonthlyBudget: number) {
    this.maxBudget = maxMonthlyBudget
  }

  async checkBudget(estimatedCost: number): Promise<boolean> {
    if (this.spent + estimatedCost > this.maxBudget) {
      log.warn("Budget exceeded, forcing local models", {
        spent: this.spent,
        max: this.maxBudget,
      })
      return false
    }
    return true
  }

  recordSpending(cost: number) {
    this.spent += cost
  }

  resetMonthly() {
    this.spent = 0
  }
}
```

**Integration:**
```typescript
// In adaptive router
async route(options: RoutingOptions): Promise<RoutingResult> {
  const budget = await BudgetEnforcer.get()
  
  // If budget exceeded, force local
  if (!await budget.checkBudget(0.01)) {
    options.constraints.mode = "local"
  }

  // ... rest of routing logic
}
```

---

## Phase 2: espace Integration (Week 3)

### Day 15-16: Configure espace Routing

#### Task 2.1: Update espace opencode.json

Create backup first:
```bash
cd ~/repo/espace
cp opencode.json opencode.json.backup
```

Add router configuration:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  
  // Add router config
  "router": {
    "enabled": true,
    "defaultMode": "auto",
    "defaultPrivacy": "allow_cloud",
    "warmModels": {
      "keepLoaded": [
        "ollama/qwen2.5:7b",
        "ollama/deepseek-coder:6.7b"
      ]
    },
    "maxMonthlyBudget": 20
  },

  "default_agent": "orchestrator",
  
  "agent": {
    "orchestrator": {
      "mode": "primary",
      "description": "Orchestrates multi-phase workflows",
      // Remove explicit model, add routing
      // OLD: "model": "github-copilot/claude-opus-4.5",
      "routing": {
        "mode": "quality",
        "privacy": "allow_cloud",
        "capabilities": ["reasoning", "planning"],
        "cost": "medium"
      },
      "prompt": "{file:./docs/agents/orchestrator-directive.md}",
      "temperature": 0.2,
      "maxSteps": 100,
      // ... rest unchanged
    },

    "investigator": {
      "mode": "subagent",
      "description": "Fast codebase exploration",
      // OLD: "model": "github-copilot/claude-opus-4.5",
      "routing": {
        "mode": "auto",
        "privacy": "allow_cloud",
        "capabilities": ["coding"],
        "cost": "low"
      },
      "temperature": 0.1,
      "maxSteps": 50,
      // ... rest unchanged
    },

    "implementer": {
      "mode": "subagent",
      "description": "Implements fixes and features",
      // OLD: "model": "github-copilot/claude-sonnet-4.5",
      "routing": {
        "mode": "auto",
        "privacy": "allow_cloud",
        "capabilities": ["coding"],
        "cost": "low"
      },
      "temperature": 0.2,
      "maxSteps": 75,
      // ... rest unchanged
    },

    "build-monitor": {
      "mode": "subagent",
      "description": "Monitors build progress",
      // OLD: "model": "opencode/glm-4.7-free",
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["general"]
      },
      "temperature": 0.1,
      "maxSteps": 40,
      // ... rest unchanged
    },

    "tester": {
      "mode": "subagent",
      "description": "Executes tests",
      // OLD: "model": "github-copilot/claude-opus-4.5",
      "routing": {
        "mode": "auto",
        "privacy": "allow_cloud",
        "capabilities": ["coding"],
        "cost": "low"
      },
      "temperature": 0.2,
      "maxSteps": 40,
      // ... rest unchanged
    },

    "code-reviewer": {
      "mode": "subagent",
      "description": "Pre-PR self-review",
      // OLD: "model": "github-copilot/claude-sonnet-4.5",
      "routing": {
        "mode": "quality",
        "privacy": "allow_cloud",
        "capabilities": ["reasoning", "coding"],
        "cost": "medium"
      },
      "temperature": 0.1,
      "maxSteps": 30,
      // ... rest unchanged
    }
  }
}
```

**Key Changes:**
1. **orchestrator**: `quality` mode (keeps good reasoning, but router may use Sonnet instead of Opus)
2. **investigator**: `auto` mode, `low` cost (prefers local)
3. **implementer**: `auto` mode, `low` cost (prefers local)
4. **build-monitor**: `local` mode (always local)
5. **tester**: `auto` mode (prefers local for simple tests)
6. **code-reviewer**: `quality` mode (keeps quality, uses Sonnet)

### Day 17: Test espace Routing

#### Task 2.2: Dry Run Test

```bash
cd ~/repo/espace
git checkout main-matt

# Test routing without making changes
opencode --agent orchestrator --dry-run "Analyze the authentication flow"

# Expected output:
# Router initialized
# Available models: 2 local, 4 cloud
# Warm models: ollama/qwen2.5:7b, ollama/deepseek-coder:6.7b
# 
# Agent: orchestrator
# Routing: mode=quality, privacy=allow_cloud
# Selected: github-copilot/claude-sonnet-4.5 (reasoning, medium cost)
# Explanation: Quality mode for orchestration, Sonnet sufficient
```

#### Task 2.3: Test Real Pulse

**Simple Bug Fix (should route to local):**

```bash
opencode --agent orchestrator "Fix the typo in UserController.cs line 45"

# Monitor routing decisions:
tail -f ~/.opencode/logs/router.log

# Expected routing:
# - orchestrator: claude-sonnet-4.5 (quality mode)
# - investigator: ollama/qwen2.5:7b (simple search, local)
# - implementer: ollama/qwen2.5:7b (1 line fix, local)
# - code-reviewer: claude-sonnet-4.5 (quality mode)
```

**Complex Architecture Task (should route to cloud):**

```bash
opencode --agent orchestrator "Design a new caching layer for the API"

# Expected routing:
# - orchestrator: claude-sonnet-4.5 (quality mode)
# - investigator: claude-sonnet-4.5 (complex analysis, cloud)
# - implementer: claude-sonnet-4.5 (large changes, cloud)
# - code-reviewer: claude-sonnet-4.5 (quality mode)
```

### Day 18: Measure espace Cost Savings

#### Task 2.4: Run 5 Real Pulses

Track costs for each pulse:

```bash
# Before (all cloud):
# Pulse 1: Fix login bug → $0.49
# Pulse 2: Add API endpoint → $0.52
# Pulse 3: Update UI component → $0.45
# Pulse 4: Fix database query → $0.48
# Pulse 5: Refactor service → $0.51
# Total: $2.45

# After (with routing):
# Pulse 1: Fix login bug → $0.08 (83% local)
# Pulse 2: Add API endpoint → $0.12 (75% local)
# Pulse 3: Update UI component → $0.06 (90% local)
# Pulse 4: Fix database query → $0.10 (80% local)
# Pulse 5: Refactor service → $0.15 (70% local)
# Total: $0.51

# Savings: $1.94 / $2.45 = 79% reduction
```

Export metrics:

```bash
opencode router export --output espace-week3-metrics.csv
```

---

## Phase 3: edify-lm Integration (Week 4)

### Day 19-20: Configure edify-lm Routing

#### Task 3.1: Update edify-lm opencode.json

Create backup:
```bash
cd ~/repo/edify-lm
cp opencode.json opencode.json.backup
```

Add router configuration:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // Add router config
  "router": {
    "enabled": true,
    "defaultMode": "local",
    "defaultPrivacy": "local_only",
    "warmModels": {
      "keepLoaded": [
        "ollama/qwen2.5:7b",
        "ollama/deepseek-coder:6.7b",
        "ollama/llama3.1:8b"
      ]
    },
    "maxMonthlyBudget": 5
  },

  // Keep existing model as fallback
  "model": "github-copilot/claude-sonnet-4.5",
  "small_model": "github-copilot/claude-sonnet-4.5",
  "default_agent": "orchestrator",

  "agent": {
    "orchestrator": {
      "description": "Primary orchestrator for Edify-LM",
      "mode": "primary",
      // OLD: "model": "github-copilot/claude-sonnet-4.5",
      "routing": {
        "mode": "auto",
        "privacy": "allow_cloud",
        "capabilities": ["reasoning", "planning"],
        "cost": "medium"
      },
      "prompt": "{file:.opencode/agent/orchestrator.md}",
      // ... rest unchanged
    },

    "planner": {
      "description": "Read-only planning agent",
      "mode": "primary",
      // OLD: "model": "opencode/glm-4.7-free",
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["general"]
      },
      "prompt": "{file:.opencode/agent/planner.md}",
      // ... rest unchanged
    },

    "listmonk": {
      "description": "Go specialist",
      // NOTE: Already using remote Ollama!
      // OLD: "model": "ollama-remote/qwen3-coder:30b",
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["coding"]
      },
      "prompt": "{file:.opencode/agent/listmonk.md}",
      // ... rest unchanged
    },

    "mosaico": {
      "description": "Vue specialist",
      // OLD: "model": "ollama-remote/qwen3-coder:30b",
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["coding"]
      },
      "prompt": "{file:.opencode/agent/mosaico.md}",
      // ... rest unchanged
    },

    "integration": {
      "description": "ChMS integration specialist",
      // OLD: "model": "github-copilot/claude-sonnet-4.5",
      "routing": {
        "mode": "quality",
        "privacy": "allow_cloud",
        "capabilities": ["reasoning"],
        "cost": "medium"
      },
      "prompt": "{file:.opencode/agent/integration.md}",
      // ... rest unchanged
    },

    "tester": {
      "description": "Test specialist",
      // OLD: "model": "opencode/minimax-m2.1-free",
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["coding"]
      },
      "prompt": "{file:.opencode/agent/tester.md}",
      // ... rest unchanged
    },

    "reviewer": {
      "description": "Code review specialist",
      // OLD: "model": "opencode/glm-4.7-free",
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["general"]
      },
      "prompt": "{file:.opencode/agent/reviewer.md}",
      // ... rest unchanged
    }
  },

  // Keep existing provider config
  "provider": {
    "ollama-remote": {
      "type": "ollama",
      "url": "http://192.168.11.80:11434"
    }
  }
}
```

**Key Changes:**
1. **orchestrator**: `auto` mode (prefers local, cloud for complex)
2. **listmonk**: `local` mode, `local_only` privacy (production Go code stays local)
3. **mosaico**: `local` mode, `local_only` privacy (production Vue code stays local)
4. **integration**: `quality` mode, `allow_cloud` (complex OAuth needs quality)
5. **tester**: `local` mode (test execution is simple)
6. **reviewer**: `local` mode (code review can be local)

**Important Note:**
edify-lm is already using `ollama-remote` for listmonk/mosaico! Router should detect and use that endpoint.

### Day 21: Test edify-lm Routing

#### Task 3.2: Verify Privacy Compliance

```bash
cd ~/repo/edify-lm

# Test that production code stays local
opencode /start "Add email validation to ListMonk subscriber import"

# Monitor routing:
tail -f ~/.opencode/logs/router.log

# Expected routing:
# - orchestrator: ollama/llama3.1:8b (coordination, local)
# - listmonk: ollama-remote/qwen3-coder:30b (Go code, local)
# - tester: ollama/qwen2.5:7b (test writing, local)
# - reviewer: ollama/qwen2.5:7b (code review, local)

# Verify NO cloud calls for production code:
grep "github-copilot" ~/.opencode/logs/router.log
# Expected: No matches (or only for orchestrator coordination)
```

#### Task 3.3: Test Integration Agent (Cloud OK)

```bash
opencode /start "Add Planning Center OAuth integration"

# Expected routing:
# - orchestrator: ollama/llama3.1:8b (local)
# - integration: github-copilot/claude-sonnet-4.5 (complex OAuth, cloud OK)
```

### Day 22: Measure edify-lm Cost Savings

#### Task 3.4: Run 5 Real Features

```bash
# Before (free tier + copilot):
# Feature 1: Add field to subscriber → $0.10
# Feature 2: Update email template → $0.08
# Feature 3: Fix campaign bug → $0.12
# Feature 4: Add ChMS sync → $0.15
# Feature 5: Update UI component → $0.10
# Total: $0.55

# After (with routing):
# Feature 1: Add field → $0.02 (95% local)
# Feature 2: Email template → $0.01 (100% local)
# Feature 3: Fix bug → $0.02 (95% local)
# Feature 4: ChMS sync → $0.08 (integration cloud, rest local)
# Feature 5: UI update → $0.01 (100% local)
# Total: $0.14

# Savings: $0.41 / $0.55 = 75% reduction
# Privacy: 100% of production code stayed local
```

---

## Phase 4: Testing & Validation (Week 5)

### Day 23-24: Comprehensive Testing

#### Task 4.1: Unit Tests

```bash
cd ~/repo/opencode/packages/router-adaptive

# Run all unit tests
npm test

# Expected results:
# ✓ Hardware detection (5 tests)
# ✓ Engine scanner (8 tests)
# ✓ Model registry (12 tests)
# ✓ Capability inference (10 tests)
# ✓ Adaptive router (15 tests)
# ✓ Budget enforcement (6 tests)
# ✓ Metrics collection (8 tests)
# Total: 64 tests passing
```

#### Task 4.2: Integration Tests

```bash
cd ~/repo/opencode

# Test espace integration
npm test -- --grep "espace routing"

# Expected:
# ✓ orchestrator routes to quality model
# ✓ investigator routes to local for simple tasks
# ✓ implementer routes to local for small changes
# ✓ build-monitor always routes to local
# ✓ tester routes to local for test execution
# ✓ code-reviewer routes to quality model

# Test edify-lm integration
npm test -- --grep "edify-lm routing"

# Expected:
# ✓ listmonk routes to local only
# ✓ mosaico routes to local only
# ✓ integration routes to cloud for OAuth
# ✓ production code never sent to cloud
```

#### Task 4.3: End-to-End Testing

**espace E2E:**
```bash
cd ~/repo/espace

# Test complete workflow
opencode --agent orchestrator "Fix the login timeout issue in development environment"

# Verify:
# 1. Workflow completes successfully
# 2. At least 70% of calls routed to local
# 3. Code quality maintained (no new bugs)
# 4. Pre-commit checks pass
# 5. Tests pass
```

**edify-lm E2E:**
```bash
cd ~/repo/edify-lm

# Test complete workflow
opencode /start "Add email bounce tracking to ListMonk campaigns"

# Verify:
# 1. Feature implemented successfully
# 2. 100% of Go/Vue code processed locally
# 3. Tests pass
# 4. Code quality maintained
```

### Day 25-26: Performance Testing

#### Task 4.4: Benchmark Local vs Cloud

```bash
# Benchmark local inference
time opencode --agent investigator "Find all database queries in the codebase"

# Expected:
# - Local (ollama/qwen2.5:7b): ~8 seconds
# - Cloud (claude-sonnet-4.5): ~12 seconds (network latency)

# Conclusion: Local is faster for simple tasks
```

#### Task 4.5: Stress Test Parallel Execution

```bash
# Test espace parallel agents (investigator + tester)
opencode --agent orchestrator "Investigate and test the payment processing flow"

# Monitor:
# - Both agents should start simultaneously
# - Both should route to local models (if simple)
# - No VRAM exhaustion (P40 has 24GB)
# - Total time should be < sum of individual times (parallel benefit)
```

### Day 27-28: Cost Analysis

#### Task 4.6: Weekly Cost Comparison

```bash
# Export metrics for both systems
cd ~/repo/espace
opencode router export --output espace-week5-metrics.csv

cd ~/repo/edify-lm
opencode router export --output edify-lm-week5-metrics.csv

# Analyze with spreadsheet or Python script
python analyze_costs.py espace-week5-metrics.csv edify-lm-week5-metrics.csv
```

**Expected Output:**
```
espace Cost Analysis:
  Total calls: 150
  Local calls: 120 (80%)
  Cloud calls: 30 (20%)
  Total cost: $6.50
  Previous cost: $37.00
  Savings: $30.50 (82%)

edify-lm Cost Analysis:
  Total calls: 80
  Local calls: 76 (95%)
  Cloud calls: 4 (5%)
  Total cost: $0.45
  Previous cost: $2.80
  Savings: $2.35 (84%)

Combined Savings: $32.85/week = $131.40/month
```

---

## Phase 5: Optimization & Tuning (Week 6)

### Day 29-30: Model Pool Optimization

#### Task 5.1: Analyze Model Usage

```bash
# Get model usage stats
opencode router stats

# Expected output:
# Model Usage (Week 5):
# 
# ollama/qwen2.5:7b: 85 calls (56.7%)
#   - Avg latency: 4.2s
#   - Success rate: 98.8%
#   - Use cases: investigation, simple coding
# 
# ollama/deepseek-coder:6.7b: 35 calls (23.3%)
#   - Avg latency: 5.1s
#   - Success rate: 97.1%
#   - Use cases: coding, debugging
# 
# github-copilot/claude-sonnet-4.5: 25 calls (16.7%)
#   - Avg latency: 8.3s
#   - Success rate: 100%
#   - Use cases: orchestration, complex reasoning
# 
# ollama/llama3.1:8b: 5 calls (3.3%)
#   - Avg latency: 6.8s
#   - Success rate: 100%
#   - Use cases: large context tasks
```

#### Task 5.2: Optimize Warm Model Pool

Based on usage, adjust warm models:

```jsonc
// espace opencode.json
{
  "router": {
    "warmModels": {
      "keepLoaded": [
        "ollama/qwen2.5:7b",       // Most used
        "ollama/deepseek-coder:6.7b" // Second most used
        // Remove llama3.1:8b from warm pool (rarely used)
      ]
    }
  }
}
```

**VRAM Usage:**
- qwen2.5:7b: ~4.7GB
- deepseek-coder:6.7b: ~6.7GB
- **Total: ~11.4GB** (fits comfortably on one P40)

### Day 31-32: Fine-Tune Routing Constraints

#### Task 5.3: Adjust Agent Routing Based on Performance

**espace investigator** - increase local preference:

```jsonc
"investigator": {
  "routing": {
    "mode": "local",  // Changed from "auto"
    "privacy": "allow_cloud",
    "capabilities": ["coding"],
    "cost": "free"
  }
}
```

**espace tester** - keep local for simple tests:

```jsonc
"tester": {
  "routing": {
    "mode": "auto",
    "privacy": "allow_cloud",
    "capabilities": ["coding"],
    "cost": "low",
    // Add context hint
    "preferLocal": true
  }
}
```

### Day 33-34: Budget Optimization

#### Task 5.4: Set Per-Agent Budgets

```jsonc
{
  "router": {
    "enabled": true,
    "maxMonthlyBudget": 20,
    "budgetAllocation": {
      "orchestrator": 10,    // 50% (needs quality)
      "code-reviewer": 5,    // 25% (needs quality)
      "investigator": 2,     // 10% (mostly local)
      "implementer": 2,      // 10% (mostly local)
      "tester": 1            // 5% (mostly local)
    }
  }
}
```

#### Task 5.5: Implement Budget Alerts

```typescript
// src/monitor/budget.ts
export class BudgetEnforcer {
  async checkBudget(agent: string, estimatedCost: number): Promise<boolean> {
    const spent = this.agentSpending[agent] ?? 0
    const limit = this.budgetAllocation[agent] ?? 0

    if (spent + estimatedCost > limit) {
      log.warn(`Agent ${agent} budget exceeded`, {
        spent,
        limit,
        forcing: "local",
      })
      
      // Send alert
      await sendBudgetAlert(agent, spent, limit)
      
      return false
    }
    return true
  }
}
```

### Day 35: Documentation

#### Task 5.6: Create User Guide

```markdown
# Routing Brain User Guide

## Quick Start

1. Enable routing in opencode.json:
   ```jsonc
   {
     "router": {
       "enabled": true,
       "defaultMode": "auto"
     }
   }
   ```

2. Configure agents:
   ```jsonc
   "agent": {
     "my-agent": {
       "routing": {
         "mode": "auto",
         "privacy": "local_only"
       }
     }
   }
   ```

3. Run OpenCode normally:
   ```bash
   opencode "Fix this bug"
   ```

## Routing Modes

- **auto**: Router decides based on task complexity
- **local**: Always use local models
- **cloud**: Always use cloud models
- **quality**: Prefer highest quality (usually cloud)

## Privacy Modes

- **local_only**: Never send code to cloud
- **allow_cloud**: Cloud OK for non-sensitive tasks

## Monitoring

View routing decisions:
```bash
opencode router stats
```

Export metrics:
```bash
opencode router export --output metrics.csv
```

## Troubleshooting

### Router not selecting local models

Check:
1. Is Ollama running? `ollama ps`
2. Are models downloaded? `ollama list`
3. Is router enabled? Check opencode.json

### Budget exceeded

Check spending:
```bash
opencode router budget
```

Reset monthly budget:
```bash
opencode router budget reset
```
```

---

## Migration Checklist

### Pre-Migration

- [ ] Backup opencode.json for both espace and edify-lm
- [ ] Document current costs (weekly/monthly)
- [ ] Install Ollama on P40 machine
- [ ] Download warm models (qwen2.5:7b, deepseek-coder:6.7b)
- [ ] Test local inference speed
- [ ] Update OpenCode to latest version

### During Migration

**Week 1: Foundation**
- [ ] Implement hardware detection
- [ ] Implement engine scanner
- [ ] Build model registry
- [ ] Implement adaptive router
- [ ] Integrate with OpenCode core

**Week 2: Router Core**
- [ ] Add routing to SessionPrompt
- [ ] Add routing to Task tool
- [ ] Implement metrics collection
- [ ] Implement budget enforcement

**Week 3: espace**
- [ ] Update espace opencode.json
- [ ] Test routing with dry run
- [ ] Run 5 real pulses
- [ ] Measure cost savings

**Week 4: edify-lm**
- [ ] Update edify-lm opencode.json
- [ ] Verify privacy compliance
- [ ] Run 5 real features
- [ ] Measure cost savings

**Week 5: Testing**
- [ ] Run unit tests
- [ ] Run integration tests
- [ ] Run E2E tests
- [ ] Benchmark performance
- [ ] Weekly cost analysis

**Week 6: Optimization**
- [ ] Optimize warm model pool
- [ ] Fine-tune routing constraints
- [ ] Set per-agent budgets
- [ ] Create documentation

### Post-Migration

- [ ] Monitor costs for 2 weeks
- [ ] Verify quality maintained
- [ ] Document learnings
- [ ] Share results with team

---

## Rollback Plan

### If routing causes issues

**Immediate rollback:**
```bash
# espace
cd ~/repo/espace
cp opencode.json.backup opencode.json

# edify-lm
cd ~/repo/edify-lm
cp opencode.json.backup opencode.json
```

**Disable routing without reverting:**
```jsonc
{
  "router": {
    "enabled": false  // Just disable, keep config
  }
}
```

### If specific agent has issues

Disable routing for one agent:
```jsonc
"agent": {
  "problematic-agent": {
    "model": "github-copilot/claude-sonnet-4.5",  // Explicit model
    "routing": null  // Disable routing
  }
}
```

### If local models are slow

Force cloud for specific agents:
```jsonc
"agent": {
  "slow-agent": {
    "routing": {
      "mode": "cloud"  // Force cloud
    }
  }
}
```

---

## Success Metrics

### Primary Metrics

1. **Cost Reduction**
   - Target: 70-85% reduction
   - espace: $35/mo → $6-8/mo
   - edify-lm: $2-3/mo → $0.30-0.50/mo

2. **Quality Maintained**
   - Pre-commit check pass rate: Same as before
   - Bug introduction rate: Same as before
   - Code review approval rate: Same as before

3. **Performance**
   - Local inference: < 10s for most tasks
   - Total workflow time: Same or better than before
   - No VRAM exhaustion

### Secondary Metrics

4. **Privacy Compliance**
   - edify-lm production code: 0% cloud exposure
   - Sensitive files: 0% cloud exposure

5. **Reliability**
   - Router uptime: > 99%
   - Fallback success rate: 100%
   - Engine health: > 95%

6. **Developer Experience**
   - Setup time: < 30 minutes
   - Routing transparency: Visible in logs
   - Debugging: Easy to understand routing decisions

### Weekly Reporting

```bash
# Generate weekly report
opencode router report --week 5

# Expected output:
# Week 5 Routing Report
# =====================
# 
# espace:
#   Total calls: 150
#   Local: 120 (80%)
#   Cloud: 30 (20%)
#   Cost: $6.50 (vs $37.00 baseline)
#   Savings: $30.50 (82%)
# 
# edify-lm:
#   Total calls: 80
#   Local: 76 (95%)
#   Cloud: 4 (5%)
#   Cost: $0.45 (vs $2.80 baseline)
#   Savings: $2.35 (84%)
# 
# Combined:
#   Total savings: $32.85/week
#   Projected monthly: $131.40
#   Privacy: 100% production code local
#   Quality: No degradation detected
```

---

## Troubleshooting Guide

### Issue: Router not initializing

**Symptoms:**
```
Error: Router not initialized
```

**Solution:**
1. Check if router plugin loaded:
   ```bash
   opencode plugins list | grep router
   ```

2. Check router config:
   ```jsonc
   {
     "router": {
       "enabled": true  // Must be true
     }
   }
   ```

3. Restart OpenCode:
   ```bash
   opencode restart
   ```

### Issue: Local models not detected

**Symptoms:**
```
Warning: No local models found, routing all to cloud
```

**Solution:**
1. Check Ollama running:
   ```bash
   ollama ps
   ```

2. Check models downloaded:
   ```bash
   ollama list
   ```

3. Test Ollama API:
   ```bash
   curl http://localhost:11434/api/tags
   ```

4. Check router logs:
   ```bash
   tail -f ~/.opencode/logs/router.log
   ```

### Issue: Budget exceeded too quickly

**Symptoms:**
```
Warning: Budget exceeded, forcing local models
```

**Solution:**
1. Check spending:
   ```bash
   opencode router budget
   ```

2. Increase budget:
   ```jsonc
   {
     "router": {
       "maxMonthlyBudget": 30  // Increase from 20
     }
   }
   ```

3. Tune agent routing (prefer local):
   ```jsonc
   "agent": {
     "expensive-agent": {
       "routing": {
         "mode": "local"  // Force local
       }
     }
   }
   ```

### Issue: Quality degradation

**Symptoms:**
- More bugs introduced
- Tests failing more often
- Code review rejections

**Solution:**
1. Switch specific agents to quality mode:
   ```jsonc
   "agent": {
     "implementer": {
       "routing": {
         "mode": "quality"  // Force high quality
       }
     }
   }
   ```

2. Increase local model size:
   ```bash
   # Download larger model
   ollama pull qwen2.5:14b
   
   # Update warm pool
   "warmModels": {
     "keepLoaded": ["ollama/qwen2.5:14b"]
   }
   ```

3. Temporarily disable routing:
   ```jsonc
   {
     "router": {
       "enabled": false
     }
   }
   ```

### Issue: Slow local inference

**Symptoms:**
- Tasks taking > 30s locally
- Cloud faster than local

**Solution:**
1. Check GPU utilization:
   ```bash
   nvidia-smi
   ```

2. Verify model loaded in VRAM:
   ```bash
   ollama ps
   ```

3. Use smaller, faster model:
   ```bash
   ollama pull qwen2.5:3b  # Smaller, faster
   ```

4. Increase warm model pool:
   ```jsonc
   "warmModels": {
     "keepLoaded": [
       "ollama/qwen2.5:7b",
       "ollama/qwen2.5:3b"  // Add fast model
     ]
   }
   ```

---

## Cost Projection (6 Months)

### espace

| Month | Cloud % | Local % | Cost | Savings |
|-------|---------|---------|------|---------|
| Baseline | 100% | 0% | $35 | - |
| Month 1 | 50% | 50% | $20 | $15 (43%) |
| Month 2 | 30% | 70% | $12 | $23 (66%) |
| Month 3 | 20% | 80% | $8 | $27 (77%) |
| Month 4 | 20% | 80% | $7 | $28 (80%) |
| Month 5 | 15% | 85% | $6 | $29 (83%) |
| Month 6 | 15% | 85% | $6 | $29 (83%) |
| **Total** | - | - | **$59** | **$151 saved** |

### edify-lm

| Month | Cloud % | Local % | Cost | Savings |
|-------|---------|---------|------|---------|
| Baseline | 100% | 0% | $2.50 | - |
| Month 1 | 50% | 50% | $1.50 | $1.00 (40%) |
| Month 2 | 20% | 80% | $0.80 | $1.70 (68%) |
| Month 3 | 10% | 90% | $0.50 | $2.00 (80%) |
| Month 4 | 5% | 95% | $0.40 | $2.10 (84%) |
| Month 5 | 5% | 95% | $0.40 | $2.10 (84%) |
| Month 6 | 5% | 95% | $0.40 | $2.10 (84%) |
| **Total** | - | - | **$4** | **$11 saved** |

### Combined Savings

- **6-month savings**: $162
- **Hardware cost**: $0 (P40s already owned)
- **ROI**: Immediate
- **Annual savings**: $324

---

## Next Steps

1. **Week 1-2**: Implement router core and OpenCode integration
2. **Week 3**: Integrate with espace, run test pulses
3. **Week 4**: Integrate with edify-lm, verify privacy compliance
4. **Week 5**: Comprehensive testing and validation
5. **Week 6**: Optimization, tuning, and documentation

**Start Date**: TBD

**Questions?**
- Review ADAPTIVE_ROUTING_DESIGN.md for technical details
- Review ROUTING_BRAIN_PLAN.md for OpenCode integration details
- Review ORCHESTRATION_ANALYSIS.md for system-specific analysis
