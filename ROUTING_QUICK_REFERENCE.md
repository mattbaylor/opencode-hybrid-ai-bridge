# Quick Reference: OpenCode Router Integration

## Key Integration Points Summary

### 1. Where Routing Happens

**Primary Entry Point**: `src/session/prompt.ts::resolveModel()`
- Called before any inference
- Returns `{ modelID, providerID }` tuple
- Checks `Config.router.enabled` first

**Agent-Level Routing**: `src/agent/agent.ts`
- Each agent can have `routing` config
- Overrides global defaults when set
- Can disable routing per-agent: `routing.enabled: false`

**Subagent Routing**: `src/tool/task.ts`
- Task tool respects routing
- Uses router to select model for subagent sessions
- Falls back to parent session model if routing disabled

### 2. Router Interface

```typescript
// Router abstraction layer
await Router.route({
  task: string,
  constraints: {
    mode: "auto" | "local" | "cloud" | "quality" | "speed",
    privacy?: "local_only" | "allow_cloud",
    cost?: "low" | "medium" | "high_quality",
    latency?: "fast" | "normal" | "relaxed",
    capabilities?: ModelCapability[],
    preferredProvider?: string,
  },
  context?: {
    tokens?: number,
    hasCode?: boolean,
    hasVision?: boolean,
  }
})
// Returns: { model: {modelID, providerID}, explanation?, fallback?[] }
```

### 3. Model Registry Flow

```
Provider.listModels()
  ↓ (transform)
Registry.inferCapabilities()
Registry.inferCostClass()
Registry.inferPrivacy()
  ↓
Registry.list() → ModelMetadata[]
  ↓
Router.route() → selects best match
```

### 4. Config Hierarchy

```
opencode.jsonc
  ├─ router.* (global defaults)
  │   ├─ enabled: bool
  │   ├─ defaultMode: "auto" | ...
  │   ├─ defaultPrivacy: "local_only" | ...
  │   └─ modelMetadata: { [id]: {...} }
  │
  ├─ agent.*
  │   ├─ build
  │   │   ├─ model: "anthropic/claude-3.5-sonnet"  // explicit = no routing
  │   │   └─ routing: { mode: "quality" }           // routing enabled
  │   └─ explore
  │       ├─ model: "auto"                          // special = routing enabled
  │       └─ routing: { mode: "speed" }
  │
  └─ command.*
      └─ my-command
          └─ model: "auto"                         // routing enabled
```

## Plugin Architecture

### Router Plugin Interface

```typescript
interface RouterPlugin {
  name: string
  route(options: {
    task: string
    constraints: RoutingConstraints
    context?: Record<string, any>
  }): Promise<RoutingResult>
}
```

### Registering a Router

```typescript
// In plugin file
import { Router } from "@opencode-ai/opencode/router"

export const MyRouter: RouterPlugin = {
  name: "my-router",
  async route({ task, constraints, context }) {
    // Your routing logic here
    return {
      model: { modelID: "...", providerID: "..." },
      explanation: "...",
      fallback: [...]
    }
  }
}

Router.register(MyRouter)
```

### Plugin Loading

```typescript
// opencode.jsonc
{
  "plugin": [
    "file:///path/to/my-router-plugin.ts"
  ]
}

// Or in .opencode/plugin/ directory
// .opencode/plugin/my-router.ts
```

## Migration: Existing Code

### Before (Direct Model Selection)

```typescript
// Agent config
{
  "model": "anthropic/claude-3.5-sonnet"
}

// Session creation
await SessionPrompt.prompt({
  model: { modelID: "claude-3.5-sonnet", providerID: "anthropic" },
  // ...
})
```

### After (With Routing)

```typescript
// Agent config - option 1: enable routing
{
  "routing": {
    "mode": "quality"
  }
}

// Agent config - option 2: explicit auto routing
{
  "model": "auto"
}

// Session creation - unchanged, routing happens internally
await SessionPrompt.prompt({
  model: { modelID: "...", providerID: "..." }, // Can be placeholder
  // ...
})
```

## Debugging Routing

### Enable Logging

```typescript
// In opencode.jsonc
{
  "router": {
    "enabled": true,
    "debug": true  // Enable detailed routing logs
  }
}
```

### Check Routing Decisions

```bash
# View routing stats
opencode router stats

# View routing history
opencode router history

# View available models with metadata
opencode router models
```

### Debug Mode Output

```
[router] Task: "Debug this React component"
[router] Constraints: { mode: "auto", privacy: "allow_cloud" }
[router] Candidates: 15 models after filtering
[router] Selected: anthropic/claude-3.5-sonnet
[router] Reasoning: Selected based on auto mode, for cloud privacy, optimized for debugging
[router] Fallbacks: anthropic/claude-3-haiku, ollama/qwen2.5:7b
```

## Performance Considerations

### Rule-Based Router
- Latency: ~10-50ms
- Complexity: O(n) where n = number of models
- Good for: Real-time routing, low-latency use cases

### LLM-Assisted Router
- Latency: ~500-2000ms (depends on router model)
- Complexity: O(1) + LLM inference
- Good for: Complex routing decisions, multi-step planning

### Caching Strategy

```typescript
// Cache routing results for similar tasks
interface CacheKey {
  taskType: string
  constraints: RoutingConstraints
}

interface CacheEntry {
  result: RoutingResult
  timestamp: number
}

// 5-minute TTL for cache
const CACHE_TTL = 5 * 60 * 1000
```

## Error Handling

### Router Unavailable

```typescript
if (!Router.isAvailable()) {
  log.warn("Router unavailable, falling back to direct model selection")
  // Use config.model or agent.model
}
```

### No Models Match Constraints

```typescript
try {
  const result = await Router.route({ task, constraints })
} catch (err) {
  if (err instanceof NoModelsMatchError) {
    // Relax constraints and retry
    const relaxed = { ...constraints, mode: "auto" }
    return await Router.route({ task, constraints: relaxed })
  }
}
```

## Testing Routing Logic

### Unit Test Example

```typescript
describe("RuleBasedRouter", () => {
  it("should select local model for local_only constraint", async () => {
    const result = await RouterPlugin.route({
      task: "Write code",
      constraints: { privacy: "local_only" }
    })

    expect(result.model.providerID).toMatch(/ollama|lm-studio/)
  })

  it("should prefer fast models for exploration tasks", async () => {
    const result = await RouterPlugin.route({
      task: "Find all API endpoints",
      constraints: { mode: "speed" }
    })

    expect(result.model.latency).toBe("fast")
  })
})
```

### Integration Test Example

```typescript
describe("Router Integration", () => {
  it("should route subagent tasks", async () => {
    const session = await Session.create({ title: "Test" })
    const msg = await MessageV2.create({
      sessionID: session.id,
      role: "user",
      content: "Debug this code"
    })

    // Should trigger routing
    const processor = await SessionProcessor.create({ ... })
    await processor.process({ ... })

    const usedModel = await getLastUsedModel(session.id)
    expect(usedModel).toBeDefined()
  })
})
```

## Common Patterns

### Pattern 1: Privacy-First Coding

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "local"
  },
  "agent": {
    "build": {
      "routing": {
        "privacy": "local_only",
        "capabilities": ["coding"]
      }
    }
  }
}
```

### Pattern 2: Quality-First Planning

```jsonc
{
  "agent": {
    "plan": {
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning", "planning"]
      }
    }
  }
}
```

### Pattern 3: Speed-First Exploration

```jsonc
{
  "agent": {
    "explore": {
      "routing": {
        "mode": "speed",
        "latency": "fast"
      }
    }
  }
}
```

### Pattern 4: Hybrid Auto Routing

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "auto"
  }
}
```

## Extending the Router

### Custom Rule-Based Router

```typescript
export const CustomRouter: RouterPlugin = {
  name: "custom",
  async route({ task, constraints, context }) {
    // Add custom logic
    if (task.includes("production")) {
      // Enforce quality mode for production tasks
      constraints.mode = "quality"
    }

    // Delegate to base router or implement own
    return { model: {...}, explanation: "..." }
  }
}
```

### Custom LLM Router

```typescript
export const CustomLLMRouter: RouterPlugin = {
  name: "llm-custom",
  async route({ task, constraints, context }) {
    // Use your own LLM for routing
    const result = await generateObject({
      model: yourRouterModel,
      schema: RouterSchema,
      prompt: customPrompt
    })
    // Transform to RoutingResult
    return { model: {...}, explanation: "..." }
  }
}
```

## Troubleshooting

### Router Not Selecting Expected Model

1. Check constraints are being passed correctly
2. Verify model metadata in registry
3. Enable debug logging
4. Check model availability with `opencode models`

### Router Fails to Load

1. Check plugin syntax
2. Verify dependencies are installed
3. Check for runtime errors in logs
4. Test with minimal config first

### High Latency with Routing

1. Switch from LLM router to rule-based router
2. Enable caching
3. Reduce number of candidate models
4. Consider pre-filtering by provider

## Model Metadata Examples

### Local Models

```jsonc
{
  "modelMetadata": {
    "ollama/qwen2.5:7b": {
      "capabilities": ["coding", "general"],
      "strengths": ["fast", "free", "good at code"],
      "weaknesses": ["limited context", "weaker reasoning"],
      "latency": "fast",
      "costClass": "low"
    },
    "ollama/deepseek-coder:6.7b": {
      "capabilities": ["coding"],
      "strengths": ["excellent at code", "free"],
      "weaknesses": ["limited to coding tasks"],
      "latency": "fast",
      "costClass": "low"
    }
  }
}
```

### Cloud Models

```jsonc
{
  "modelMetadata": {
    "anthropic/claude-3.5-sonnet": {
      "capabilities": ["reasoning", "coding", "vision"],
      "strengths": ["complex reasoning", "excellent at code"],
      "weaknesses": ["expensive", "slower"],
      "latency": "slow",
      "costClass": "high"
    },
    "anthropic/claude-3-haiku": {
      "capabilities": ["general", "coding"],
      "strengths": ["fast", "good enough"],
      "weaknesses": ["limited reasoning"],
      "latency": "fast",
      "costClass": "low"
    }
  }
}
```
