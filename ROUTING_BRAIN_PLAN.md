# Routing Brain Implementation Plan for OpenCode

## Overview
Build a routing brain as an injectable OpenCode plugin that automatically selects models based on task characteristics, context, constraints, and model capabilities. The router acts as an abstraction layer over OpenCode's existing provider system.

## Design Philosophy (Updated from Executive Summary)

### Model-Agnostic Principles

**Core Tenet:** Treat all models (open-source and commercial) as **equal options** in the registry. The routing brain selects the optimal model for each specific task based on quality requirements, latency constraints, and cost considerations—**NOT** based on artificial preferences or quotas.

**Key Principles:**

1. **No Hardcoded Preferences**
   - NO "primary vs. fallback" hierarchy
   - NO "local first, cloud as fallback" logic
   - NO "minimize commercial API usage" constraints
   - **YES:** Dynamic selection based on task requirements

2. **Commercial APIs = Limited, Targeted Use**
   - Commercial APIs (Claude, GPT-4) are tools in the registry
   - Selected when routing brain determines they're **optimal for the task**
   - **General preference for local models** driven by:
     - **IP protection** (on-prem execution)
     - **Vendor independence** (owned hardware)
     - **Cost management** (zero marginal cost for 80-90% of work)
   - Estimated 10-20% commercial API usage (realistic, not artificially constrained)

3. **Quality-Driven, Cost-Aware Routing**
   - Routing brain knows costs BUT prioritizes **optimal model selection**
   - Use 7B-32B for interactive tasks (fast, local)
   - Use 32B-70B for moderate complexity (good quality, local)
   - Use 70B-236B for complex tasks (high quality, local or cloud burst)
   - Use 405B-671B OR commercial APIs for critical tasks (best quality, cloud or API)

4. **Workload-Specific Execution Location**
   - **Interactive (latency <1s required):** Run small models locally (7B-32B on edge AI)
   - **Moderate (latency <5s acceptable):** Run medium models locally (32B-70B on edge AI)
   - **Autonomous (latency minutes OK):** Large models on local (if hardware) OR cloud burst (if cost-effective)
   - **Critical:** Best available model, regardless of location (local, cloud, or commercial API)

### Hardware Architecture Assumptions

The routing brain must support **4 potential hardware configurations** (see Executive Summary):

1. **Pure Edge AI (3-8× DGX Spark):** All models run locally, minimal commercial APIs
2. **Hybrid Edge + Cloud Burst (2-3× DGX Spark + H100/H200 rental):** ⭐ **RECOMMENDED**
   - 7B-236B models run locally
   - 405B-671B models use cloud GPU burst (Lambda/RunPod/VastAI)
   - Commercial APIs for critical tasks
3. **Tiered (No 671B) (2-3× DGX Spark):** Up to 236B locally, commercial APIs for larger
4. **Smart Routing (3× DGX Spark + dynamic):** Sophisticated routing optimizes cost/performance

**Routing Brain Requirements:**
- ✅ Detect available hardware capacity (local edge AI memory)
- ✅ Route to cloud GPU providers (Lambda, RunPod, VastAI) for large models
- ✅ Route to commercial APIs (Claude, GPT-4) when optimal
- ✅ Track costs across all execution locations
- ✅ Learn from outcomes to improve routing decisions

### Model Registry Philosophy

**Continuous Evaluation & Evolution:**
- Model registry is **dynamic**, not static
- Add new models as released: Llama 4, Qwen 3.0, DeepSeek V4, etc.
- Automated benchmark suite runs weekly
- Routing brain adopts better models automatically (zero switching cost)

**Model Size Tiers (as of Jan 2026):**
- **7B-32B:** Qwen 2.5 Coder, Phi-4, CodeLlama (interactive, fast)
- **32B-70B:** Llama 3.3 70B, DeepSeek-R1-Distill-Qwen-32B (moderate complexity)
- **70B-236B:** DeepSeek-R1-Distill-Llama-70B, DeepSeek Coder V2 236B (complex tasks)
- **405B-671B:** Llama 3.1 405B, DeepSeek-R1 671B (frontier open models, cloud burst)
- **Commercial:** Claude Sonnet 4.5, GPT-4o (critical tasks, targeted use)

**Investment Appreciation Strategy:**
- Open models improve 25-100% annually on hard benchmarks
- System captures value from entire open-source ecosystem
- Commercial API dependency naturally decreases as open models improve (15% → 8% → 3% over 3 years)
- Hardware investment **appreciates** as models improve (vs. SaaS which stays flat)

### Routing Decision Framework

**Task Categorization (espace workload distribution):**
- **60-70% Interactive:** Autocomplete, refactor, simple queries → 7B-32B local
- **20-25% Moderate:** API endpoints, test generation, migrations → 32B-70B local
- **8-12% Complex:** Tech debt, large refactors, debugging → 70B-236B local or cloud
- **3-5% Critical:** Novel problems, high-stakes code, critical bugs → 671B cloud or Claude

**Routing Algorithm Priorities:**
1. **Quality:** Does model meet task quality requirements?
2. **Latency:** Does execution location meet latency requirements?
3. **Availability:** Is hardware/API available right now?
4. **Cost:** Among viable options, which is most cost-effective?

**NOT:**
1. ~~Minimize commercial API calls~~
2. ~~Always prefer local over cloud~~
3. ~~Use smallest model that "might work"~~

**Instead:**
- Use **optimal model** for each task
- Bias toward local when quality equivalent (for IP protection + cost)
- Use commercial/cloud when quality justifies the cost

## Current OpenCode Architecture Analysis

### Key Integration Points
1. **Model Selection**: Currently done via:
   - Config `model` field (global default)
   - Agent `model` field (agent-specific)
   - Command `model` field (command-specific)
   - Session message `model` tracking (providerID + modelID)

2. **Provider System** (`src/provider/provider.ts`):
   - BUNDLED_PROVIDERS: Built-in SDK integrations
   - CUSTOM_LOADERS: Provider-specific configuration
   - `Provider.getModel(providerID, modelID)`: Main entry point
   - `Provider.getLanguage(model)`: Gets language model for inference

3. **Agent System** (`src/agent/agent.ts`):
   - Built-in agents: general, explore, build, plan
   - User-defined agents via config
   - Agent model selection falls back to session model if not specified

4. **Session Processing** (`src/session/prompt.ts`, `src/session/processor.ts`):
   - `SessionPrompt.prompt()`: Main inference entry
   - Takes `model: { modelID, providerID }`
   - Calls `Provider.getModel()` then `Provider.getLanguage()`
   - Passes to `streamText()` for inference

5. **Subagent Tool** (`src/tool/task.ts`):
   - `task` tool spawns subagent sessions
   - Model selection: `agent.model ?? { modelID, providerID } from parent session`

### Plugin System
- Plugins loaded from config directory: `plugin/*.{ts,js}`
- Registered via `Config.state()` plugin loading
- `Plugin` namespace in `src/plugin/index.ts` handles registration

## Routing Brain Design

### Core Concept
The router sits between OpenCode and the provider layer. Instead of specifying `model: { modelID, providerID }`, you specify:
```typescript
{
  routing?: {
    mode: "auto" | "local" | "cloud" | "quality" | "speed"
    privacy?: "local_only" | "allow_cloud"
    cost?: "low" | "medium" | "high_quality"
    latency?: "fast" | "normal" | "relaxed"
  }
}
```

### Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    OpenCode Core                             │
│  (agents, sessions, tools, commands)                        │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  Router Abstraction   │
         │  (optional injection) │
         └───────────┬───────────┘
                     │
         ┌───────────┴───────────┐
         │                       │
    ┌────▼────┐           ┌────▼────┐
    │ Router  │           │ Direct  │
    │ Plugin  │           │  Pass   │
    └────┬────┘           └────┬────┘
         │                     │
         └──────────┬──────────┘
                    ▼
         ┌───────────────────────┐
         │   Provider Layer      │
         │ (anthropic, openai,    │
         │  ollama, etc.)         │
         └───────────────────────┘
```

## Implementation Phases

### Phase 0: Foundation (2-3 days)

#### 0.1 Model Registry Schema
Create `src/router/schema.ts`:

```typescript
export namespace Router {
  export const ModelCapability = z.enum([
    "coding",
    "reasoning",
    "summarization",
    "planning",
    "retrieval",
    "vision",
    "general",
  ])

  export const CostClass = z.enum(["free", "low", "medium", "high"])

  export const Privacy = z.enum(["local_only", "cloud_ok"])

  export const ModelMetadata = z.object({
    id: z.string(), // provider/model
    provider: z.string(),
    capabilities: z.array(ModelCapability),
    contextWindow: z.number().optional(),
    costClass: CostClass,
    privacy: Privacy,
    latency: z.enum(["fast", "normal", "slow"]),
    strengths: z.array(z.string()).optional(),
    weaknesses: z.array(z.string()).optional(),
    requiresAuth: z.boolean().optional(),
  })

  export const RoutingConstraints = z.object({
    mode: z.enum(["auto", "local", "cloud", "quality", "speed"]).default("auto"),
    privacy: Privacy.optional(),
    cost: CostClass.optional(),
    latency: z.enum(["fast", "normal", "relaxed"]).optional(),
    capabilities: z.array(ModelCapability).optional(),
    preferredProvider: z.string().optional(), // Hint, not constraint
    executionLocation: z.enum(["local_edge", "cloud_gpu", "commercial_api", "any"]).optional(),
  })

  export const RoutingResult = z.object({
    model: z.object({
      modelID: z.string(),
      providerID: z.string(),
    }),
    executionLocation: z.enum(["local_edge", "cloud_gpu", "commercial_api"]),
    explanation: z.string().optional(), // Why this model was selected
    alternates: z.array( // Other viable options, ranked by preference
      z.object({
        modelID: z.string(),
        providerID: z.string(),
        executionLocation: z.enum(["local_edge", "cloud_gpu", "commercial_api"]),
        tradeoff: z.string().optional(), // Why alternate wasn't selected (e.g., "slower but cheaper")
      })
    ).optional(),
    estimatedCost: z.number().optional(), // Estimated cost in USD
    estimatedLatency: z.number().optional(), // Estimated latency in seconds
    optimizedContext: z.object({ // NEW: CodeMap optimized context
      content: z.string(),
      symbols: z.array(z.object({
        name: z.string(),
        file: z.string(),
        lines: z.tuple([z.number(), z.number()]),
      })),
      tokensEstimated: z.number(),
      reductionPercentage: z.number(),
    }).optional(),
  })
}
```

#### 0.2 Router Interface
Create `src/router/index.ts`:

```typescript
export interface RouterPlugin {
  name: string
  route(options: {
    task: string
    constraints: Router.RoutingConstraints
    context?: {
      tokens?: number
      hasCode?: boolean
      hasVision?: boolean
    }
  }): Promise<Router.RoutingResult>
}

export namespace Router {
  let router: RouterPlugin | null = null

  export function register(plugin: RouterPlugin) {
    router = plugin
  }

  export async function route(options: RouterPlugin extends Record<string, any> ? {
    task: string
    constraints?: Partial<Router.RoutingConstraints>
    context?: Record<string, any>
  } : never): Promise<Router.RoutingResult> {
    if (!router) throw new Error("No router registered")
    return router.route(options)
  }

  export function isAvailable(): boolean {
    return router !== null
  }
}
```

#### 0.3 Model Registry Loader
Create `src/router/registry.ts`:

```typescript
export namespace Registry {
  const state = Instance.state(async () => {
    const cfg = await Config.get()
    const providerModels = await Provider.listModels()

    // Transform provider models into router metadata
    const models: Router.ModelMetadata[] = []

    for (const [providerID, modelsList] of Object.entries(providerModels)) {
      for (const model of modelsList) {
        // Infer capabilities from model name/metadata
        const capabilities = inferCapabilities(model)
        const costClass = inferCostClass(model)
        const privacy = providerID.startsWith("ollama") || providerID.startsWith("lm-studio")
          ? "local_only" as const
          : "cloud_ok" as const

        models.push({
          id: `${providerID}/${model.id}`,
          provider: providerID,
          capabilities,
          contextWindow: model.capabilities?.maxTokens,
          costClass,
          privacy,
          latency: inferLatency(model),
          strengths: inferStrengths(model),
          weaknesses: inferWeaknesses(model),
          requiresAuth: model.capabilities?.requiresAuth ?? true,
        })
      }
    }

    // Load custom model metadata from config
    const custom = cfg.router?.modelMetadata ?? {}
    for (const [id, meta] of Object.entries(custom)) {
      const existing = models.find(m => m.id === id)
      if (existing) {
        Object.assign(existing, meta)
      } else {
        models.push({
          id,
          ...meta,
        } as Router.ModelMetadata)
      }
    }

    return models
  })

  export async function list() {
    return state().then(x => x)
  }

  export async function filter(filter: Partial<Router.ModelMetadata>) {
    const all = await list()
    return all.filter(m => {
      for (const [key, value] of Object.entries(filter)) {
        if (Array.isArray(value)) {
          if (!value.every(v => (m as any)[key]?.includes(v))) return false
        } else if ((m as any)[key] !== value) {
          return false
        }
      }
      return true
    })
  }
}

// Helper functions for inferring model properties
function inferCapabilities(model: Provider.Model): Router.ModelCapability[] {
  const name = model.id.toLowerCase()
  const caps: Router.ModelCapability[] = []

  if (name.includes("code") || name.includes("codex") || name.includes("qwen")) {
    caps.push("coding")
  }
  if (name.includes("claude") || name.includes("gpt-4") || name.includes("o1")) {
    caps.push("reasoning")
  }
  if (name.includes("vision") || name.includes("multimodal")) {
    caps.push("vision")
  }

  return caps.length > 0 ? caps : ["general"]
}

function inferCostClass(model: Provider.Model): Router.CostClass {
  const name = model.id.toLowerCase()
  if (name.includes("nano") || name.includes("mini")) return "low"
  if (name.includes("haiku") || name.includes("flash")) return "low"
  if (name.includes("sonnet") || name.includes("4o-mini")) return "medium"
  return "high"
}

function inferLatency(model: Provider.Model): "fast" | "normal" | "slow" {
  const name = model.id.toLowerCase()
  if (name.includes("flash") || name.includes("turbo")) return "fast"
  if (name.includes("haiku") || name.includes("nano")) return "fast"
  if (name.includes("o1") || name.includes("claude-3.5")) return "slow"
  return "normal"
}

function inferStrengths(model: Provider.Model): string[] {
  const name = model.id.toLowerCase()
  const strengths: string[] = []

  if (name.includes("code")) strengths.push("code generation", "debugging")
  if (name.includes("claude")) strengths.push("reasoning", "following instructions")
  if (name.includes("gpt-4")) strengths.push("complex reasoning", "planning")
  if (name.includes("vision")) strengths.push("image analysis", "multimodal")

  return strengths
}

function inferWeaknesses(model: Provider.Model): string[] {
  const name = model.id.toLowerCase()
  const weaknesses: string[] = []

  if (name.includes("mini") || name.includes("nano")) {
    weaknesses.push("complex reasoning", "long context")
  }
  if (name.includes("flash")) {
    weaknesses.push("deep reasoning", "nuance")
  }

  return weaknesses
}
```

### Phase 1: Rule-Based Router Plugin (2-3 days)

Create `packages/router-plugin/src/index.ts`:

```typescript
import { Router } from "@opencode-ai/opencode/router"
import { Registry } from "@opencode-ai/opencode/router/registry"
import { Log } from "@opencode-ai/opencode/util/log"

const log = Log.create({ service: "router.plugin" })

export const RouterPlugin: Router.RouterPlugin = {
  name: "rule-based-router",

  async route({ task, constraints, context }) {
    const allModels = await Registry.list()

    // Apply privacy constraint
    let candidates = allModels
    if (constraints.privacy === "local_only") {
      candidates = candidates.filter(m => m.privacy === "local_only")
    } else if (constraints.privacy === "cloud_ok") {
      candidates = candidates.filter(m => m.privacy === "cloud_ok")
    }

    // Apply cost constraint
    if (constraints.cost) {
      const costOrder = { low: 0, medium: 1, high: 2 }
      candidates = candidates.filter(m =>
        costOrder[m.costClass] <= costOrder[constraints.cost!]
      )
    }

    // Apply latency constraint
    if (constraints.latency === "fast") {
      candidates = candidates.filter(m => m.latency === "fast")
    }

    // Infer task type from prompt
    const taskType = inferTaskType(task, context)

    // Route based on mode
    switch (constraints.mode) {
      case "local":
        candidates = candidates.filter(m => m.privacy === "local_only")
        break
      case "cloud":
        candidates = candidates.filter(m => m.privacy === "cloud_ok")
        break
      case "quality":
        candidates = candidates.filter(m =>
          m.capabilities.includes("reasoning") && m.costClass === "high"
        )
        break
      case "speed":
        candidates = candidates.filter(m => m.latency === "fast")
        break
      case "auto":
      default:
        // Auto mode: select based on task characteristics
        candidates = filterForTask(candidates, taskType, context)
    }

    // Apply capability preference
    if (constraints.capabilities) {
      const capabilityScore = (m: Router.ModelMetadata) => {
        return constraints.capabilities!.filter(c => m.capabilities.includes(c)).length
      }
      candidates.sort((a, b) => capabilityScore(b) - capabilityScore(a))
    }

    if (candidates.length === 0) {
      log.warn("No models match routing constraints", { constraints })
      throw new Error("No available models match routing constraints")
    }

    // Score and rank candidates
    const scored = candidates.map(model => ({
      model,
      score: scoreModel(model, taskType, constraints, context),
      estimatedCost: estimateModelCost(model, context),
      estimatedLatency: estimateModelLatency(model, context),
      executionLocation: determineExecutionLocation(model),
    }))

    // Sort by score (higher is better)
    scored.sort((a, b) => b.score - a.score)

    const selected = scored[0]
    const [providerID, modelID] = selected.model.id.split("/")

    return {
      model: { modelID, providerID },
      executionLocation: selected.executionLocation,
      explanation: generateExplanation(selected, constraints, taskType),
      alternates: scored.slice(1, 4).map(s => {
        const [p, mId] = s.model.id.split("/")
        return {
          modelID: mId,
          providerID: p,
          executionLocation: s.executionLocation,
          tradeoff: generateTradeoffExplanation(selected, s),
        }
      }),
      estimatedCost: selected.estimatedCost,
      estimatedLatency: selected.estimatedLatency,
    }
  },
}

function scoreModel(
  model: Router.ModelMetadata,
  taskType: string,
  constraints: Router.RoutingConstraints,
  context?: any
): number {
  let score = 100 // Base score

  // Quality bonus for complex tasks
  if (taskType === "complex_refactor" || taskType === "debugging") {
    if (model.capabilities.includes("reasoning")) score += 30
    if (model.costClass === "high") score += 20 // High-cost models often higher quality
  }

  // Speed bonus for interactive tasks
  if (taskType === "autocomplete" || taskType === "simple_query") {
    if (model.latency === "fast") score += 40
    if (model.privacy === "local_only") score += 20 // Local = faster
  }

  // Cost penalty (but not disqualifying)
  const costPenalty = { free: 0, low: 5, medium: 15, high: 30 }
  score -= costPenalty[model.costClass]

  // Capability matching bonus
  if (constraints.capabilities) {
    const matchedCaps = constraints.capabilities.filter(c => model.capabilities.includes(c)).length
    score += matchedCaps * 10
  }

  // Latency constraint bonus
  if (constraints.latency === "fast" && model.latency === "fast") score += 25
  if (constraints.latency === "relaxed" && model.latency === "slow") score += 10 // OK with slow

  // IP protection preference (not constraint)
  if (model.privacy === "local_only") score += 5 // Slight preference for local

  return score
}

function determineExecutionLocation(model: Router.ModelMetadata): "local_edge" | "cloud_gpu" | "commercial_api" {
  // Logic to determine where model should execute
  // This would check hardware capacity, model size, etc.
  if (model.privacy === "local_only") return "local_edge"
  if (model.costClass === "high") return "commercial_api"
  return "cloud_gpu" // Default for large open models
}

function estimateModelCost(model: Router.ModelMetadata, context?: any): number {
  // Estimate cost in USD based on model and context
  const tokenCount = context?.tokens ?? 1000
  
  if (model.privacy === "local_only") return 0 // Zero marginal cost
  
  const pricePerToken = {
    free: 0,
    low: 0.0000002, // $0.20 per 1M tokens
    medium: 0.000002, // $2 per 1M tokens
    high: 0.00001, // $10 per 1M tokens (Claude/GPT-4)
  }
  
  return tokenCount * pricePerToken[model.costClass]
}

function estimateModelLatency(model: Router.ModelMetadata, context?: any): number {
  // Estimate latency in seconds
  const tokenCount = context?.tokens ?? 1000
  
  const latencyMap = {
    fast: 0.02, // 20ms per token
    normal: 0.05, // 50ms per token
    slow: 0.1, // 100ms per token
  }
  
  const baseLatency = tokenCount * latencyMap[model.latency]
  
  // Add overhead for cloud/API calls
  if (model.privacy === "cloud_ok") return baseLatency + 0.5 // 500ms network overhead
  return baseLatency
}

function generateExplanation(selected: any, constraints: Router.RoutingConstraints, taskType: string): string {
  const model = selected.model
  return `Selected ${model.id} (score: ${selected.score.toFixed(1)}) for ${taskType} task. ` +
    `Execution: ${selected.executionLocation}. ` +
    `Est. cost: $${selected.estimatedCost.toFixed(4)}, latency: ${selected.estimatedLatency.toFixed(2)}s. ` +
    `Reasoning: ${model.capabilities.join(", ")} capabilities, ${model.costClass} cost class, ${model.latency} latency.`
}

function generateTradeoffExplanation(selected: any, alternate: any): string {
  if (alternate.score < selected.score - 20) {
    return "Significantly lower quality score, viable backup option"
  }
  if (alternate.estimatedCost < selected.estimatedCost / 2) {
    return `More cost-effective ($${alternate.estimatedCost.toFixed(4)} vs $${selected.estimatedCost.toFixed(4)}) with acceptable quality`
  }
  if (alternate.estimatedLatency < selected.estimatedLatency / 2) {
    return `Faster response time (${alternate.estimatedLatency.toFixed(2)}s vs ${selected.estimatedLatency.toFixed(2)}s) with different strengths`
  }
  return "Similar quality, different trade-offs"
  },
}

function inferTaskType(task: string, context?: any): string {
  const lower = task.toLowerCase()

  if (lower.includes("debug") || lower.includes("fix") || lower.includes("error")) {
    return "debugging"
  }
  if (lower.includes("write") || lower.includes("create") || lower.includes("implement")) {
    return "coding"
  }
  if (lower.includes("summarize") || lower.includes("brief") || lower.includes("short")) {
    return "summarization"
  }
  if (lower.includes("plan") || lower.includes("design") || lower.includes("architecture")) {
    return "planning"
  }
  if (lower.includes("search") || lower.includes("find") || lower.includes("explore")) {
    return "exploration"
  }

  return "general"
}

function filterForTask(
  models: Router.ModelMetadata[],
  taskType: string,
  context?: any
): Router.ModelMetadata[] {
  const hasLargeContext = context?.tokens && context.tokens > 32000

  // Prioritize based on task
  let filtered = models
  switch (taskType) {
    case "coding":
    case "debugging":
      filtered = models.filter(m =>
        m.capabilities.includes("coding") ||
        m.capabilities.includes("reasoning")
      )
      break
    case "planning":
      filtered = models.filter(m => m.capabilities.includes("reasoning"))
      break
    case "exploration":
      // Prefer faster models for exploration
      filtered = models.filter(m => m.latency === "fast" || m.latency === "normal")
      break
  }

  // Large context requirement
  if (hasLargeContext) {
    filtered = models.filter(m =>
      (m.contextWindow ?? 0) > 100000
    )
  }

  return filtered.length > 0 ? filtered : models
}

function generateExplanation(
  model: Router.ModelMetadata,
  constraints: Router.RoutingConstraints,
  taskType: string
): string {
  const parts: string[] = []

  parts.push(`Selected ${model.id}`)

  if (constraints.mode !== "auto") {
    parts.push(`based on ${constraints.mode} mode`)
  }

  if (constraints.privacy) {
    parts.push(`for ${constraints.privacy} privacy`)
  }

  if (taskType !== "general") {
    parts.push(`optimized for ${taskType}`)
  }

  return parts.join(", ") + "."
}

// Register with OpenCode's plugin system
Router.register(RouterPlugin)
```

### Phase 1.5: Context Optimization with CodeMap (2-3 days)

**Goal:** Integrate CodeMap for token efficiency (41-77% reduction)

CodeMap provides lightweight AST-based indexing that allows agents to query for specific symbols (classes, functions) and read only the necessary line ranges, rather than scanning entire files.

**Key Benefits:**
- **Token Reduction:** 41-77% fewer tokens per task
- **Local Edge Enhancement:** Makes 7B-32B models viable for complex tasks with limited context windows
- **Multi-Agent Efficiency:** Shared index prevents redundant scanning (5 agents = 94% reduction vs. independent scans)
- **Cost Reduction:** $11K-20K additional savings over 3 years
- **Language Support:** C#, TypeScript, JavaScript, Python, Java, Go, Rust (espace .NET codebase supported)

#### 1.5.1 CodeMap Index Integration

Create `src/router/codemap.ts`:

```typescript
// src/router/codemap.ts
export namespace CodeMapIndexer {
  interface CodeSymbol {
    name: string
    type: "class" | "function" | "interface" | "type" | "method"
    file: string
    startLine: number
    endLine: number
    hash: string  // For change detection
  }

  interface CodeIndex {
    symbols: CodeSymbol[]
    files: Map<string, {
      hash: string
      lastIndexed: number
    }>
    projectRoot: string
  }

  let cachedIndex: CodeIndex | null = null

  export async function buildIndex(projectRoot: string): Promise<CodeIndex> {
    // Use CodeMap CLI or library to build index
    const codeMapOutput = await exec(`codemap scan ${projectRoot}`)
    
    const symbols: CodeSymbol[] = []
    const files = new Map()
    
    // Parse CodeMap output into our format
    for (const entry of codeMapOutput.symbols) {
      symbols.push({
        name: entry.name,
        type: entry.kind,
        file: entry.file,
        startLine: entry.start,
        endLine: entry.end,
        hash: entry.hash,
      })
      
      if (!files.has(entry.file)) {
        files.set(entry.file, {
          hash: entry.fileHash,
          lastIndexed: Date.now(),
        })
      }
    }
    
    cachedIndex = { symbols, files, projectRoot }
    return cachedIndex
  }

  export async function queryIndex(
    query: string,
    options?: { type?: string[], file?: string }
  ): Promise<CodeSymbol[]> {
    if (!cachedIndex) {
      throw new Error("Index not built. Call buildIndex() first.")
    }
    
    const normalizedQuery = query.toLowerCase()
    
    return cachedIndex.symbols.filter(symbol => {
      // Match by name
      if (!symbol.name.toLowerCase().includes(normalizedQuery)) {
        return false
      }
      
      // Filter by type if specified
      if (options?.type && !options.type.includes(symbol.type)) {
        return false
      }
      
      // Filter by file if specified
      if (options?.file && !symbol.file.includes(options.file)) {
        return false
      }
      
      return true
    })
  }

  export async function validateCache(files: string[]): Promise<boolean> {
    if (!cachedIndex) return false
    
    // Check if any files have changed since indexing
    for (const file of files) {
      const cached = cachedIndex.files.get(file)
      if (!cached) return false
      
      const currentHash = await computeFileHash(file)
      if (currentHash !== cached.hash) return false
    }
    
    return true
  }

  export function getIndex(): CodeIndex | null {
    return cachedIndex
  }
}
```

#### 1.5.2 Context Optimizer

Create `src/router/context-optimizer.ts`:

```typescript
// src/router/context-optimizer.ts
import { CodeMapIndexer } from "./codemap"

export namespace ContextOptimizer {
  interface OptimizedContext {
    content: string
    symbols: Array<{
      name: string
      file: string
      lines: [number, number]
    }>
    tokensEstimated: number
    reductionPercentage: number
  }

  export async function prepareContext(
    task: string,
    model: Router.ModelMetadata,
    projectRoot: string
  ): Promise<OptimizedContext> {
    // 1. Extract relevant terms from task description
    const terms = extractRelevantTerms(task)
    
    // 2. Query CodeMap index for each term
    const allSymbols: CodeMapIndexer.CodeSymbol[] = []
    for (const term of terms) {
      const symbols = await CodeMapIndexer.queryIndex(term)
      allSymbols.push(...symbols)
    }
    
    // 3. Deduplicate and rank by relevance
    const uniqueSymbols = deduplicateSymbols(allSymbols)
    const ranked = rankSymbolsByRelevance(uniqueSymbols, task)
    
    // 4. Calculate token budget (80% of model's context window)
    const tokenBudget = Math.floor((model.contextWindow ?? 8000) * 0.8)
    
    // 5. Read symbols until budget exhausted
    const selected: typeof ranked = []
    let tokensUsed = 0
    
    for (const symbol of ranked) {
      const lineCount = symbol.endLine - symbol.startLine
      const estimatedTokens = lineCount * 4  // ~4 tokens per line average
      
      if (tokensUsed + estimatedTokens > tokenBudget) break
      
      selected.push(symbol)
      tokensUsed += estimatedTokens
    }
    
    // 6. Read actual file content for selected symbols
    const content = await readSymbolContent(selected)
    
    // 7. Calculate reduction vs. reading full files
    const fullFileTokens = await estimateFullFileTokens(
      selected.map(s => s.file)
    )
    const reduction = ((fullFileTokens - tokensUsed) / fullFileTokens) * 100
    
    return {
      content,
      symbols: selected.map(s => ({
        name: s.name,
        file: s.file,
        lines: [s.startLine, s.endLine],
      })),
      tokensEstimated: tokensUsed,
      reductionPercentage: reduction,
    }
  }

  function extractRelevantTerms(task: string): string[] {
    // Extract class names, function names, etc. from task description
    // Simple implementation: camelCase and PascalCase words
    const words = task.match(/[A-Z][a-z]+|[a-z]+/g) || []
    return [...new Set(words)]
  }

  function deduplicateSymbols(
    symbols: CodeMapIndexer.CodeSymbol[]
  ): CodeMapIndexer.CodeSymbol[] {
    const seen = new Set<string>()
    return symbols.filter(s => {
      const key = `${s.file}:${s.startLine}:${s.name}`
      if (seen.has(key)) return false
      seen.add(key)
      return true
    })
  }

  function rankSymbolsByRelevance(
    symbols: CodeMapIndexer.CodeSymbol[],
    task: string
  ): CodeMapIndexer.CodeSymbol[] {
    const taskLower = task.toLowerCase()
    
    return symbols.sort((a, b) => {
      let scoreA = 0
      let scoreB = 0
      
      // Exact match in task description = highest priority
      if (taskLower.includes(a.name.toLowerCase())) scoreA += 100
      if (taskLower.includes(b.name.toLowerCase())) scoreB += 100
      
      // Classes > functions > other
      if (a.type === "class") scoreA += 10
      if (b.type === "class") scoreB += 10
      if (a.type === "function") scoreA += 5
      if (b.type === "function") scoreB += 5
      
      return scoreB - scoreA
    })
  }

  async function readSymbolContent(
    symbols: CodeMapIndexer.CodeSymbol[]
  ): Promise<string> {
    const contentByFile = new Map<string, string[]>()
    
    for (const symbol of symbols) {
      if (!contentByFile.has(symbol.file)) {
        contentByFile.set(symbol.file, [])
      }
      
      const lines = await readFileLines(
        symbol.file,
        symbol.startLine,
        symbol.endLine
      )
      
      contentByFile.get(symbol.file)!.push(
        `// ${symbol.name} (${symbol.file}:${symbol.startLine}-${symbol.endLine})\n${lines}`
      )
    }
    
    // Format as unified context
    const sections: string[] = []
    for (const [file, contents] of contentByFile.entries()) {
      sections.push(`\n// File: ${file}\n${contents.join("\n\n")}`)
    }
    
    return sections.join("\n")
  }

  async function estimateFullFileTokens(files: string[]): Promise<number> {
    let total = 0
    for (const file of files) {
      const lineCount = await countFileLines(file)
      total += lineCount * 4  // ~4 tokens per line
    }
    return total
  }
}
```

#### 1.5.3 Integration with Routing Logic

Update Phase 1 `route()` function to use context optimization:

```typescript
export const RouterPlugin: Router.Plugin = {
  async route(options: {
    task: string
    constraints?: Partial<Router.RoutingConstraints>
    context?: Router.TaskContext
    projectRoot?: string  // NEW: for CodeMap
  }): Promise<Router.RoutingResult> {
    const registry = await Registry.get()
    const constraints = mergeConstraints(registry.defaultConstraints, options.constraints)

    // NEW: Build/validate CodeMap index if projectRoot provided
    let optimizedContext: ContextOptimizer.OptimizedContext | null = null
    if (options.projectRoot) {
      const index = CodeMapIndexer.getIndex()
      if (!index) {
        await CodeMapIndexer.buildIndex(options.projectRoot)
      } else {
        // Validate cache is still valid
        const valid = await CodeMapIndexer.validateCache(
          options.context?.files || []
        )
        if (!valid) {
          await CodeMapIndexer.buildIndex(options.projectRoot)
        }
      }
    }

    // Select model (same logic as before)
    const allModels = await Registry.listModels()
    const taskType = classifyTask(options.task)
    const candidates = filterCandidates(allModels, constraints, options.context)
    
    if (candidates.length === 0) {
      log.warn("No models match routing constraints", { constraints })
      throw new Error("No available models match routing constraints")
    }

    const scored = candidates.map(model => ({
      model,
      score: scoreModel(model, taskType, constraints, options.context),
      estimatedCost: estimateModelCost(model, options.context),
      estimatedLatency: estimateModelLatency(model, options.context),
      executionLocation: determineExecutionLocation(model),
    }))

    scored.sort((a, b) => b.score - a.score)
    const selected = scored[0]

    // NEW: Optimize context if CodeMap available
    if (options.projectRoot) {
      optimizedContext = await ContextOptimizer.prepareContext(
        options.task,
        selected.model,
        options.projectRoot
      )
      
      log.info("Context optimized via CodeMap", {
        symbols: optimizedContext.symbols.length,
        tokensEstimated: optimizedContext.tokensEstimated,
        reductionPercentage: optimizedContext.reductionPercentage.toFixed(1) + "%",
      })
    }

    const [providerID, modelID] = selected.model.id.split("/")

    return {
      model: { modelID, providerID },
      executionLocation: selected.executionLocation,
      explanation: generateExplanation(selected, constraints, taskType),
      alternates: scored.slice(1, 4).map(s => {
        const [p, mId] = s.model.id.split("/")
        return {
          modelID: mId,
          providerID: p,
          executionLocation: s.executionLocation,
          tradeoff: generateTradeoffExplanation(selected, s),
        }
      }),
      estimatedCost: selected.estimatedCost,
      estimatedLatency: selected.estimatedLatency,
      optimizedContext,  // NEW: Return optimized context if available
    }
  },
}
```

#### 1.5.4 Testing CodeMap Integration

```bash
# Test on espace codebase sample
cd ~/repo/espace
codemap scan . --languages csharp --output .codemap/index.json

# Measure index build time
time codemap scan . --languages csharp

# Test query performance
codemap find "UserService" --index .codemap/index.json
codemap find "AuthController" --index .codemap/index.json

# Measure token reduction on sample task
# Before: Read entire files (e.g., 500 lines)
# After: Read specific symbols (e.g., 75 lines = 85% reduction)
```

**Success Criteria:**
- ✅ Index builds in < 30 seconds for 517K LOC codebase
- ✅ Query latency < 100ms
- ✅ Token reduction 41-77% on sample tasks
- ✅ Hash validation prevents unnecessary re-reads
- ✅ Integration with routing brain transparent to agents

**Estimated Additional Savings:**
- Commercial API: ~$35-80/mo (vs. $100-200/mo without CodeMap)
- Cloud GPU: ~$50-180/mo (vs. $100-300/mo without CodeMap)
- **Total: $11K-20K additional savings over 3 years**

---

### Phase 2: OpenCode Integration (3-4 days)

#### 2.1 Update Config Schema
Modify `src/config/config.ts`:

```typescript
export const RouterConfig = z.object({
  enabled: z.boolean().default(false),
  defaultMode: z.enum(["auto", "local", "cloud", "quality", "speed"]).default("auto"),
  defaultPrivacy: z.enum(["local_only", "allow_cloud"]).default("allow_cloud"),
  modelMetadata: z.record(z.string(), z.object({
    capabilities: z.array(z.string()).optional(),
    strengths: z.array(z.string()).optional(),
    weaknesses: z.array(z.string()).optional(),
    latency: z.enum(["fast", "normal", "slow"]).optional(),
  })).optional(),
})

// Add to Info schema
export const Info = z.object({
  // ... existing fields ...
  router: RouterConfig.optional(),
})
```

#### 2.2 Add Routing to SessionPrompt
Modify `src/session/prompt.ts` - add routing logic before model resolution:

```typescript
async function resolveModel(
  input: { modelID: string; providerID: string },
  agent?: Agent.Info
): Promise<{ modelID: string; providerID: string }> {
  const cfg = await Config.get()

  // Check if routing is enabled
  if (cfg.router?.enabled && Router.isAvailable()) {
    const task = inferTaskFromContext()
    const constraints: Router.RoutingConstraints = {
      mode: cfg.router.defaultMode,
      privacy: cfg.router.defaultPrivacy,
    }

    // Override from agent config if present
    if (agent?.model) {
      // Agent has explicit model, use it
      return agent.model
    }

    // Use router to select model
    try {
      const result = await Router.route({
        task,
        constraints,
        context: {
          tokens: estimateTokenCount(),
        },
      })

      log.info("Router selected model", {
        model: result.model,
        executionLocation: result.executionLocation,
        estimatedCost: result.estimatedCost,
        explanation: result.explanation,
      })

      return result.model
    } catch (err) {
      log.warn("Routing failed, using default model", { error: err })
      // Fall through to default behavior
    }
  }

  // Default: use agent's explicit model or inherit from parent
  if (agent?.model) {
    return agent.model
  }

  return input
}

function inferTaskFromContext(): string {
  // Analyze recent messages to infer task type
  // This would look at user messages, tool calls, etc.
  return "general"
}
```

#### 2.3 Update Agent Info Schema
Modify `src/agent/agent.ts` - add routing options to agent config:

```typescript
export const Info = z.object({
  // ... existing fields ...
  routing: z.object({
    enabled: z.boolean().default(true),
    mode: z.enum(["auto", "local", "cloud", "quality", "speed"]).default("auto"),
    privacy: z.enum(["local_only", "allow_cloud"]).optional(),
    capabilities: z.array(Router.ModelCapability).optional(),
  }).optional(),
})
```

#### 2.4 Update Task Tool
Modify `src/tool/task.ts` - respect routing in subagent calls:

```typescript
async execute(params, ctx) {
  const agent = await Agent.get(params.subagent_type)
  const msg = await MessageV2.get({ sessionID: ctx.sessionID, messageID: ctx.messageID })

  let model: { modelID: string; providerID: string }

  const cfg = await Config.get()
  if (cfg.router?.enabled && Router.isAvailable() && agent?.routing?.enabled !== false) {
    // Use router to select model for subagent
    const result = await Router.route({
      task: params.prompt,
      constraints: {
        mode: agent.routing?.mode ?? cfg.router.defaultMode,
        privacy: agent.routing?.privacy ?? cfg.router.defaultPrivacy,
        capabilities: agent.routing?.capabilities,
      },
    })
    model = result.model
  } else {
    model = agent?.model ?? { modelID: msg.info.modelID, providerID: msg.info.providerID }
  }

  // ... rest of task tool implementation
}
```

### Phase 3: LLM-Assisted Routing (4-5 days)

Create `packages/router-plugin-llm/src/index.ts`:

```typescript
import { Router } from "@opencode-ai/opencode/router"
import { Registry } from "@opencode-ai/opencode/router/registry"
import { Provider } from "@opencode-ai/opencode/provider/provider"
import { generateObject } from "ai"

export const LLMRouterPlugin: Router.RouterPlugin = {
  name: "llm-router",

  async route({ task, constraints, context }) {
    const allModels = await Registry.list()

    // Build model summary for the router LLM
    const modelSummary = allModels.map(m => ({
      id: m.id,
      capabilities: m.capabilities,
      cost: m.costClass,
      privacy: m.privacy,
      latency: m.latency,
      context: m.contextWindow,
    }))

    // Use a small fast model for routing
    const routerModel = await Provider.getModel(
      "ollama", // or a configured small cloud model
      "qwen2.5:0.5b"
    )
    const language = await Provider.getLanguage(routerModel)

    const result = await generateObject({
      model: language,
      schema: z.object({
        selectedModel: z.string(),
        alternateModels: z.array(z.object({
          id: z.string(),
          tradeoff: z.string(),
        })),
        reasoning: z.string(),
        executionLocation: z.enum(["local_edge", "cloud_gpu", "commercial_api", "any"]),
      }),
      prompt: [
        {
          role: "system",
          content: `You are an intelligent routing system for AI models. Given a task and constraints, select the best model based on quality, latency, availability, and cost (in that order).

**Design Philosophy:**
- All models are treated as equal options (no inherent hierarchy)
- General preference for local models (IP protection, vendor independence, cost management)
- Commercial APIs for limited, targeted use (10-20% realistic estimate)
- Quality-driven, cost-aware routing (NOT cost minimization)
- Select execution location based on model size and hardware availability

Available models:
${modelSummary.map(m => `- ${m.id}: ${m.capabilities.join(", ")}, ${m.cost}, ${m.privacy}, ${m.latency}, context: ${m.context}`).join("\n")}

Routing constraints:
- mode: ${constraints.mode}
- privacy: ${constraints.privacy ?? "any"}
- cost: ${constraints.cost ?? "any"}
- latency: ${constraints.latency ?? "any"}
- capabilities: ${constraints.capabilities?.join(", ") ?? "any"}

Task: ${task}

Select the BEST model for this task, then provide 2-3 alternate viable options with their tradeoffs. Also determine execution location based on model size:
- local_edge: Models up to 70B (7B-70B range)
- cloud_gpu: Large models 70B-671B (burst to cloud GPU rental)
- commercial_api: Claude Sonnet, GPT-4, etc.
- any: Can run anywhere`,
        },
      ],
    })

    const selected = allModels.find(m => m.id === result.object.selectedModel)!
    const [providerID, modelID] = selected.id.split("/")

    return {
      model: { modelID, providerID },
      explanation: result.object.reasoning,
      executionLocation: result.object.executionLocation,
      alternates: result.object.alternateModels.map(alt => {
        const m = allModels.find(m => m.id === alt.id)!
        const [p, mId] = m.id.split("/")
        return { 
          modelID: mId, 
          providerID: p,
          tradeoff: alt.tradeoff,
        }
      }),
    }
  },
}
```

### Phase 4: Observability & Feedback (2-3 days)

#### 4.1 Metrics Collection
Create `src/router/metrics.ts`:

```typescript
export namespace Metrics {
  type CallRecord = {
    timestamp: number
    modelId: string
    providerId: string
    executionLocation: "local_edge" | "cloud_gpu" | "commercial_api" | "any"
    task: string
    constraints: Router.RoutingConstraints
    explanation: string
    latency: number
    estimatedLatency?: number
    success: boolean
    error?: string
    alternateUsed: boolean
    estimatedCost?: number
    actualCost?: number
  }

  const records: CallRecord[] = []

  export function record(call: CallRecord) {
    records.push(call)
  }

  export function getStats(modelId: string) {
    const modelRecords = records.filter(r => r.modelId === modelId)
    const avgLatency = modelRecords.reduce((sum, r) => sum + r.latency, 0) / modelRecords.length
    const successRate = modelRecords.filter(r => r.success).length / modelRecords.length
    const alternateRate = modelRecords.filter(r => r.alternateUsed).length / modelRecords.length
    
    // Execution location distribution
    const locationDist = {
      local_edge: modelRecords.filter(r => r.executionLocation === "local_edge").length,
      cloud_gpu: modelRecords.filter(r => r.executionLocation === "cloud_gpu").length,
      commercial_api: modelRecords.filter(r => r.executionLocation === "commercial_api").length,
    }
    
    // Cost tracking
    const totalCost = modelRecords.reduce((sum, r) => sum + (r.actualCost ?? 0), 0)
    const avgCost = totalCost / modelRecords.length
    
    // Latency accuracy
    const latencyAccuracy = modelRecords
      .filter(r => r.estimatedLatency && r.latency)
      .reduce((sum, r) => sum + Math.abs((r.latency - r.estimatedLatency!) / r.estimatedLatency!), 0) / modelRecords.length

    return { 
      avgLatency, 
      successRate, 
      alternateRate,
      locationDist,
      totalCost,
      avgCost,
      latencyAccuracy,
    }
  }

  export function exportRecords() {
    return [...records]
  }
}
```

#### 4.2 Router Dashboard CLI Command
Create `src/cli/cmd/router.ts`:

```typescript
import { Metrics } from "@/router/metrics"

export const RouterCommand: CommandModule = {
  command: "router",
  describe: "Manage routing brain",
  builder: (yargs) => {
    return yargs
      .command("stats", "Show routing statistics", () => {}, async () => {
        const stats = Metrics.getStats("*")
        console.table(stats)
      })
      .command("history", "Show routing history", () => {}, async () => {
        const history = Metrics.exportRecords()
        console.log(history)
      })
  },
  handler: async () => {
    // Show default view
  },
}
```

### Phase 5: Configuration & Documentation (1-2 days)

#### 5.1 Example Config
Add to docs:

```jsonc
// opencode.jsonc - Hardware Architecture Options

// Option 1: Pure Edge AI (3-8× DGX Spark, $9-24K)
// - 100% on-prem, runs models up to 236B locally
// - Minimal commercial API usage (emergency only)
{
  "router": {
    "enabled": true,
    "defaultMode": "quality",  // Quality-driven routing
    "defaultPrivacy": "allow_cloud",  // Still allow for targeted use
    "hardware": {
      "architecture": "pure_edge",
      "devices": [
        { "type": "dgx_spark", "count": 8, "memory": "128GB", "location": "local_edge" }
      ],
      "capacity": {
        "maxModelSize": "236B",
        "concurrentUsers": 4,
        "supportsBurst": false
      }
    },
    "executionLocations": {
      "local_edge": {
        "enabled": true,
        "maxModelSize": "236B",
        "modelSizeRanges": ["0.5B-7B", "7B-32B", "32B-70B", "70B-236B"]
      },
      "cloud_gpu": {
        "enabled": false  // No cloud burst in this option
      },
      "commercial_api": {
        "enabled": true,
        "limitedUse": true,  // Emergency/critical tasks only
        "estimatedUsage": "5%"
      }
    },
    "modelMetadata": {
      // Local Edge Models (0.5B-7B: Interactive)
      "ollama/qwen2.5:0.5b": {
        "capabilities": ["coding", "general"],
        "strengths": ["extremely fast", "low resource"],
        "weaknesses": ["limited reasoning"],
        "executionLocation": "local_edge",
        "costPerMToken": 0,
        "avgLatencyMs": 50
      },
      "ollama/qwen2.5-coder:7b": {
        "capabilities": ["coding", "debugging"],
        "strengths": ["fast", "code-optimized"],
        "weaknesses": ["moderate reasoning"],
        "executionLocation": "local_edge",
        "costPerMToken": 0,
        "avgLatencyMs": 200
      },
      // Local Edge Models (32B-70B: Complex)
      "ollama/qwen2.5:32b": {
        "capabilities": ["reasoning", "coding", "general"],
        "strengths": ["strong reasoning", "versatile"],
        "weaknesses": ["slower than 7B"],
        "executionLocation": "local_edge",
        "costPerMToken": 0,
        "avgLatencyMs": 800
      },
      "ollama/deepseek-r1:70b": {
        "capabilities": ["reasoning", "coding", "math"],
        "strengths": ["excellent reasoning", "step-by-step"],
        "weaknesses": ["latency"],
        "executionLocation": "local_edge",
        "costPerMToken": 0,
        "avgLatencyMs": 2000
      },
      // Local Edge Models (70B-236B: Critical)
      "ollama/deepseek-r1:236b": {
        "capabilities": ["reasoning", "coding", "architecture"],
        "strengths": ["top-tier reasoning", "complex tasks"],
        "weaknesses": ["high resource usage"],
        "executionLocation": "local_edge",
        "costPerMToken": 0,
        "avgLatencyMs": 5000
      },
      // Commercial API (Limited Use)
      "anthropic/claude-3.5-sonnet": {
        "capabilities": ["reasoning", "coding", "vision"],
        "strengths": ["best-in-class quality", "reliable"],
        "weaknesses": ["cost", "vendor lock-in risk"],
        "executionLocation": "commercial_api",
        "costPerMToken": 15.0,  // $15 per 1M tokens
        "avgLatencyMs": 3000
      }
    }
  }
}

// Option 2: Hybrid Edge + Cloud Burst ⭐ RECOMMENDED (2-3× DGX Spark, $6-9K hardware + $100-300/mo cloud)
// - 80-90% work on local edge AI (up to 70B)
// - Cloud GPU rental for 236B-671B models during autonomous jobs
// - Commercial APIs for targeted use (10-20%)
{
  "router": {
    "enabled": true,
    "defaultMode": "quality",
    "defaultPrivacy": "allow_cloud",
    "hardware": {
      "architecture": "hybrid_burst",
      "devices": [
        { "type": "dgx_spark", "count": 3, "memory": "128GB", "location": "local_edge" }
      ],
      "capacity": {
        "maxModelSize": "70B",  // Local edge handles up to 70B
        "concurrentUsers": 4,
        "supportsBurst": true
      }
    },
    "executionLocations": {
      "local_edge": {
        "enabled": true,
        "maxModelSize": "70B",
        "modelSizeRanges": ["0.5B-7B", "7B-32B", "32B-70B"]
      },
      "cloud_gpu": {
        "enabled": true,
        "providers": ["runpod", "lambda", "vastai"],
        "modelSizeRanges": ["70B-236B", "236B-671B"],
        "costPerHour": {
          "a100_80gb": 1.79,
          "h100_80gb": 2.50,
          "h200_141gb": 4.31
        },
        "estimatedUsage": "10-20 hours/month"
      },
      "commercial_api": {
        "enabled": true,
        "limitedUse": true,
        "estimatedUsage": "10-20%"
      }
    },
    "modelMetadata": {
      // Local Edge Models (same as Option 1, up to 70B)
      "ollama/qwen2.5:0.5b": { /* ... */ },
      "ollama/qwen2.5-coder:7b": { /* ... */ },
      "ollama/qwen2.5:32b": { /* ... */ },
      "ollama/deepseek-r1:70b": { /* ... */ },
      
      // Cloud GPU Models (236B-671B)
      "runpod/deepseek-r1:236b": {
        "capabilities": ["reasoning", "coding", "architecture"],
        "strengths": ["top-tier reasoning", "cost-effective vs commercial"],
        "weaknesses": ["requires cloud burst"],
        "executionLocation": "cloud_gpu",
        "costPerMToken": 0,  // Pay per GPU hour, not token
        "costPerHour": 1.79,  // A100 80GB pricing
        "avgLatencyMs": 6000
      },
      "runpod/deepseek-r1:671b": {
        "capabilities": ["reasoning", "coding", "complex_planning"],
        "strengths": ["best open model reasoning", "vendor-independent"],
        "weaknesses": ["requires H200", "high latency"],
        "executionLocation": "cloud_gpu",
        "costPerMToken": 0,
        "costPerHour": 4.31,  // H200 141GB pricing
        "avgLatencyMs": 15000
      },
      
      // Commercial API (same as Option 1)
      "anthropic/claude-3.5-sonnet": { /* ... */ }
    }
  }
}

// Option 3: Tiered (No 671B) (2-3× DGX Spark, $6-9K)
// - Local edge up to 236B
// - Commercial APIs for critical tasks (10-20%)
// - No cloud GPU burst (simpler setup)
{
  "router": {
    "enabled": true,
    "defaultMode": "quality",
    "defaultPrivacy": "allow_cloud",
    "hardware": {
      "architecture": "tiered_no_671b",
      "devices": [
        { "type": "dgx_spark", "count": 3, "memory": "128GB", "location": "local_edge" }
      ],
      "capacity": {
        "maxModelSize": "236B",
        "concurrentUsers": 4,
        "supportsBurst": false
      }
    },
    "executionLocations": {
      "local_edge": {
        "enabled": true,
        "maxModelSize": "236B",
        "modelSizeRanges": ["0.5B-7B", "7B-32B", "32B-70B", "70B-236B"]
      },
      "cloud_gpu": {
        "enabled": false
      },
      "commercial_api": {
        "enabled": true,
        "limitedUse": true,
        "estimatedUsage": "10-20%",
        "note": "For tasks beyond 236B capacity"
      }
    },
    "modelMetadata": {
      // Same as Option 1 (local edge up to 236B + commercial)
    }
  }
}

// Option 4: Smart Routing (3× DGX Spark + Advanced Logic, $9K + $50-200/mo)
// - Sophisticated routing between local/cloud/commercial
// - Optimizes for quality, latency, cost based on task
// - Requires more complex orchestration
{
  "router": {
    "enabled": true,
    "defaultMode": "auto",  // Let router decide
    "defaultPrivacy": "allow_cloud",
    "hardware": {
      "architecture": "smart_routing",
      "devices": [
        { "type": "dgx_spark", "count": 3, "memory": "128GB", "location": "local_edge" }
      ],
      "capacity": {
        "maxModelSize": "70B",
        "concurrentUsers": 4,
        "supportsBurst": true
      }
    },
    "executionLocations": {
      "local_edge": {
        "enabled": true,
        "maxModelSize": "70B",
        "costWeight": 0.2  // Low weight on cost (quality-driven)
      },
      "cloud_gpu": {
        "enabled": true,
        "providers": ["runpod", "lambda", "vastai"],
        "autoSelectProvider": true,
        "costWeight": 0.3
      },
      "commercial_api": {
        "enabled": true,
        "limitedUse": false,  // Router decides when appropriate
        "costWeight": 0.5  // Higher weight (more expensive)
      }
    },
    "routing": {
      "decisionFactors": {
        "quality": 0.40,     // 40% weight on quality
        "latency": 0.30,     // 30% weight on latency
        "availability": 0.20, // 20% weight on availability
        "cost": 0.10         // 10% weight on cost
      },
      "taskTypePreferences": {
        "interactive": {
          "preferredLocation": "local_edge",
          "maxLatency": 500,
          "preferredModels": ["0.5B-7B"]
        },
        "moderate": {
          "preferredLocation": ["local_edge", "cloud_gpu"],
          "maxLatency": 2000,
          "preferredModels": ["32B-70B"]
        },
        "complex": {
          "preferredLocation": ["local_edge", "cloud_gpu"],
          "maxLatency": 10000,
          "preferredModels": ["70B-236B"]
        },
        "critical": {
          "preferredLocation": ["cloud_gpu", "commercial_api"],
          "maxLatency": 30000,
          "preferredModels": ["236B-671B", "claude-3.5-sonnet"]
        }
      }
    },
    "modelMetadata": {
      // Full set: local edge + cloud GPU + commercial
    }
  }
}
```

#### 5.2 Agent Config with Routing
```jsonc
// agent/coding.md
---
model: auto  // Special value to enable routing
routing:
  mode: quality
  capabilities: ["coding", "reasoning"]
  privacy: allow_cloud
---
You are a coding specialist...
```

### Phase 6: Testing (2-3 days)

#### 6.1 Unit Tests
- `test/router/schema.test.ts`
- `test/router/registry.test.ts`
- `test/router/plugin.test.ts`

#### 6.2 Integration Tests
- Router with local models only (Option 1: Pure Edge)
- Router with cloud GPU burst (Option 2: Hybrid)
- Router with commercial APIs (Option 3: Tiered)
- Router with smart routing across all locations (Option 4)
- Alternate model selection when selected model unavailable
- Constraint enforcement (privacy, cost, latency)
- Execution location determination based on model size
- Cost tracking across local/cloud/commercial

#### 6.3 Manual Test Scenarios
1. "Debug this React component" → Should select coding model (7B-32B, local_edge)
2. "Plan a microservice architecture" → Should select reasoning model (32B-70B, local_edge or cloud_gpu)
3. "Find all API endpoints" → Should select fast model (0.5B-7B, local_edge)
4. "Summarize this document" → Should select generalist model (7B-32B, local_edge)
5. With privacy:local_only → Should only select local_edge models
6. With latency:fast → Should prefer flash/haiku/turbo or 0.5B-7B models
7. Complex autonomous task → May select 236B-671B (cloud_gpu) or Claude (commercial_api)
8. Cost-constrained mode → Should prefer local_edge, avoid commercial_api unless critical

## File Structure

```
packages/opencode/src/
├── router/
│   ├── index.ts           # Router interface & registry
│   ├── schema.ts          # Zod schemas
│   ├── registry.ts        # Model registry loading
│   └── metrics.ts         # Metrics & feedback
├── config/
│   └── config.ts          # Add RouterConfig to Info
├── agent/
│   └── agent.ts           # Add routing to Agent schema
├── session/
│   └── prompt.ts          # Add routing to model resolution
├── tool/
│   └── task.ts            # Add routing to subagent spawning
└── cli/cmd/
    └── router.ts          # Router management commands

packages/router-plugin/
├── src/
│   └── index.ts           # Rule-based router implementation
├── package.json

packages/router-plugin-llm/
├── src/
│   └── index.ts           # LLM-assisted router implementation
├── package.json
```

## Dependencies

### Required
- Zod (already in use)
- remeda (already in use)

### Optional
- AI SDK for LLM router (already in use)

## Migration Path

### Existing Users
1. Router disabled by default
2. Existing config continues to work unchanged
3. Opt-in via `"router": { "enabled": true }`

### New Users
1. Router enabled by default
2. Documentation shows router-first patterns
3. Direct model selection still available

## Future Enhancements (Post-MVP)

1. **Learning Router**: Use metrics to improve routing over time
2. **Model Chaining**: Route to multiple models in sequence
3. **Cost Budgeting**: Enforce per-session or per-day cost limits
4. **A/B Testing**: Compare model performance for same task type
5. **Microsoft Fabric Integration**: When available, add as provider with special capabilities
6. **Warm Model Pooling**: Keep frequently-used models loaded locally
7. **Dynamic Capability Discovery**: Probe models to discover actual capabilities
8. **Multi-Region Routing**: Route to closest cloud provider for latency
9. **Privacy Tiers**: Encrypt data before sending to cloud providers
10. **Model Health Monitoring**: Detect and avoid degraded models

## Success Criteria

1. ✅ Router plugin can be installed and enabled via config
2. ✅ Routing respects privacy, cost, latency constraints
3. ✅ Routing can be disabled per-agent or per-task
4. ✅ Fallback to direct model selection when router unavailable
5. ✅ Metrics captured for all routing decisions
6. ✅ Both rule-based and LLM-assisted routers functional
7. ✅ Documentation covers config, usage, and troubleshooting
8. ✅ Tests cover happy path and edge cases
9. ✅ Performance overhead < 100ms for rule-based routing
10. ✅ No breaking changes to existing OpenCode functionality

## Timeline Estimate

- Phase 0: Foundation - 3 days
- Phase 1: Rule-Based Router - 3 days
- Phase 2: OpenCode Integration - 4 days
- Phase 3: LLM-Assisted Routing - 5 days
- Phase 4: Observability - 3 days
- Phase 5: Config & Docs - 2 days
- Phase 6: Testing - 3 days
- Buffer/Polish - 3 days

**Total: ~26 days (4-5 weeks)**
