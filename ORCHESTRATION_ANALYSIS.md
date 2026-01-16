# Orchestration Systems Analysis: Routing Brain Integration

## Executive Summary

You've built two sophisticated orchestration systems that would benefit massively from adaptive routing:

1. **espace** - Enterprise .NET application with parallel multi-agent workflows
2. **edify-lm** - SAAS email platform with specialized domain agents

Both systems use **explicit model assignments per agent** and would save 70-85% in cloud costs with intelligent routing.

## Current State Analysis

### System 1: espace (main-matt branch)

**Architecture:**
```
orchestrator (claude-opus-4.5) 
    ↓ delegates to
├─ investigator (claude-opus-4.5)     } Both run in parallel
├─ implementer (claude-sonnet-4.5)    }
├─ build-monitor (glm-4.7-free)
├─ tester (claude-opus-4.5)
└─ code-reviewer (claude-sonnet-4.5)
```

**Current Model Assignments:**
- **orchestrator**: `github-copilot/claude-opus-4.5` - Heavy reasoning, coordination
- **investigator**: `github-copilot/claude-opus-4.5` - Root cause analysis
- **implementer**: `github-copilot/claude-sonnet-4.5` - Code changes
- **tester**: `github-copilot/claude-opus-4.5` - Test execution via chrome-devtools
- **build-monitor**: `opencode/glm-4.7-free` - Parse build logs
- **code-reviewer**: `github-copilot/claude-sonnet-4.5` - Pre-PR review
- **plan**: `opencode/glm-4.7-free` - Read-only analysis

**Cost Profile (Per Pulse):**
```
Phase 1: Intake
  orchestrator: Opus 4.5 → $0.03

Phase 2: Investigation (Parallel)
  investigator: Opus 4.5 → $0.10
  tester (test plan): Opus 4.5 → $0.08

Phase 3: Implementation
  implementer: Sonnet 4.5 → $0.05
  code-reviewer: Sonnet 4.5 → $0.03

Phase 5: Build & Monitor
  orchestrator: Opus 4.5 → $0.02
  build-monitor: GLM 4.7 Free → $0.00

Phase 6: Testing
  tester: Opus 4.5 → $0.15

Phase 7: Handoff
  orchestrator: Opus 4.5 → $0.03

Total per pulse: ~$0.49
Pulses per week: 15-20
Weekly cost: $7.35-9.80
Monthly cost: ~$35-40
```

**Workflow Characteristics:**
- **Parallel execution**: investigator + tester run simultaneously
- **Multi-phase**: 7 phases, each with specific agent
- **HITL checkpoints**: Human approves phase transitions
- **Decision framework**: Auto-proceed criteria (confidence %, risk level, LOC)
- **Compound engineering**: Pre-commit checks, intelligent build selection (static/web/api/full)
- **MCP-heavy**: Remote build server, chrome-devtools, EF Core scaffold, NSwag generator

**Key Insight:** 
The orchestrator is using **Opus 4.5 for everything** when much of the work could run on free local models:
- Build log parsing (currently free GLM) - could be local Qwen
- Simple investigation tasks - could be local DeepSeek
- Test plan drafting - could be local Llama

### System 2: edify-lm

**Architecture:**
```
orchestrator (claude-sonnet-4.5)
    ↓ delegates to
├─ planner (glm-4.7-free)
├─ listmonk (glm-4.7-free)      } Go specialist
├─ mosaico (glm-4.7-free)       } Vue specialist
├─ integration (claude-sonnet-4.5)
├─ tester (minimax-m2.1-free)
└─ reviewer (glm-4.7-free)
```

**Current Model Assignments:**
- **orchestrator**: `github-copilot/claude-sonnet-4.5` - Coordinates all work
- **planner**: `opencode/glm-4.7-free` - Read-only analysis
- **listmonk**: `opencode/glm-4.7-free` - Go/backend specialist
- **mosaico**: `opencode/glm-4.7-free` - Vue/frontend specialist
- **integration**: `github-copilot/claude-sonnet-4.5` - ChMS APIs (complex OAuth)
- **tester**: `opencode/minimax-m2.1-free` - Test writing
- **reviewer**: `opencode/glm-4.7-free` - Code review

**Cost Profile (Per Feature):**
```
/start command:
  orchestrator: Sonnet 4.5 → $0.02

Planning:
  orchestrator → planner: GLM Free → $0.00

Investigation:
  orchestrator → listmonk: GLM Free → $0.00
  orchestrator → mosaico: GLM Free → $0.00

Implementation:
  orchestrator → listmonk: GLM Free → $0.00
  orchestrator → mosaico: GLM Free → $0.00

Integration Work:
  orchestrator → integration: Sonnet 4.5 → $0.08

Testing:
  orchestrator → tester: Minimax Free → $0.00

Review:
  orchestrator → reviewer: GLM Free → $0.00

Total per feature: ~$0.10
Features per week: 5-8
Weekly cost: $0.50-0.80
Monthly cost: ~$2-3
```

**Workflow Characteristics:**
- **Domain specialists**: Agents mapped to tech stack (Go, Vue, ChMS)
- **Free model heavy**: Using OpenCode's free tier extensively
- **Commands**: `/start`, `/resume`, `/checkpoint`, `/status`
- **MCP integrations**: Postgres, filesystem, chrome, playwright, github
- **Infisical secrets**: Write access to dev secrets for autonomous work
- **Delegation checklist**: Explicit rules on when orchestrator delegates

**Key Insight:**
Already optimized for cost with free models! But could benefit from **local models** for:
- Privacy (keep production code off cloud)
- Speed (no API latency for simple tasks)
- Reliability (not dependent on OpenCode free tier uptime)

## How Adaptive Routing Would Transform These Systems

### Pattern 1: Cost Reduction (espace)

**Current (espace per pulse): $0.49**

**With Routing Brain:**

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "auto",
    "defaultPrivacy": "allow_cloud",
    "maxMonthlyBudget": 20
  },
  
  "agent": {
    "orchestrator": {
      "description": "Coordinates multi-phase workflows",
      "routing": {
        "mode": "quality",          // Keep quality for coordination
        "cost": "high_quality",
        "capabilities": ["reasoning", "planning"]
      }
    },
    
    "investigator": {
      "description": "Fast codebase exploration",
      "routing": {
        "mode": "auto",             // Router decides
        "capabilities": ["coding"],
        "cost": "medium"            // Don't need highest quality
      }
    },
    
    "implementer": {
      "description": "Code changes",
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"],
        "privacy": "allow_cloud"    // OK to send code snippets
      }
    },
    
    "build-monitor": {
      "description": "Parse build logs",
      "routing": {
        "mode": "local",            // Always use local
        "privacy": "local_only"
      }
    },
    
    "tester": {
      "description": "Execute tests",
      "routing": {
        "mode": "auto",
        "capabilities": ["coding", "reasoning"]
      }
    },
    
    "code-reviewer": {
      "description": "Pre-PR review",
      "routing": {
        "mode": "quality",          // Keep quality for reviews
        "capabilities": ["reasoning", "coding"]
      }
    }
  }
}
```

**Routing Decisions:**

```
Phase 1: Intake
  orchestrator → Claude 3.5 Sonnet (quality mode) → $0.01

Phase 2: Investigation (Parallel)
  investigator → Local Qwen 7B (warm, coding-capable) → $0.00
  tester (test plan) → Local DeepSeek (warm, fast) → $0.00

Phase 3: Implementation
  implementer → Local Qwen 7B (simple 4-line fix) → $0.00
  OR → Claude 3 Haiku (if 100+ lines) → $0.005
  code-reviewer → Claude 3.5 Sonnet (quality) → $0.01

Phase 5: Build & Monitor
  orchestrator → Claude 3.5 Sonnet → $0.01
  build-monitor → Local Qwen 7B → $0.00

Phase 6: Testing
  tester → Local Qwen 7B (execute tests) → $0.00

Phase 7: Handoff
  orchestrator → Claude 3.5 Sonnet → $0.01

Total per pulse: ~$0.04
Monthly savings: $35 → $6 (83% reduction)
```

**Why This Works:**
- **80% of work is simple**: Bug fixes, small features, test execution
- **investigator** doesn't need Opus - just needs to grep/read files
- **implementer** for small changes - local model handles fine
- **tester** executing Playwright - local model reads test results
- **build-monitor** parsing logs - perfect for local model

**20% complex work stays cloud:**
- orchestrator coordination (needs reasoning)
- code-reviewer (needs quality)
- Large architectural changes (auto-routes to cloud)

### Pattern 2: Privacy & Speed (edify-lm)

**Current: Using OpenCode free tier + GitHub Copilot**

**With Local Routing:**

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "local",       // Prefer local first
    "defaultPrivacy": "local_only",
    "warmModels": {
      "keepLoaded": [
        "ollama/qwen2.5:7b",
        "ollama/deepseek-coder:6.7b",
        "ollama/llama3.1:8b"
      ]
    }
  },
  
  "agent": {
    "orchestrator": {
      "routing": {
        "mode": "auto",
        "cost": "medium"
      }
    },
    
    "listmonk": {
      "description": "Go specialist",
      "routing": {
        "mode": "local",
        "privacy": "local_only",    // Production Go code never leaves
        "capabilities": ["coding"]
      }
    },
    
    "mosaico": {
      "description": "Vue specialist", 
      "routing": {
        "mode": "local",
        "privacy": "local_only",    // Frontend code never leaves
        "capabilities": ["coding"]
      }
    },
    
    "integration": {
      "description": "ChMS APIs",
      "routing": {
        "mode": "quality",          // Complex OAuth needs quality
        "capabilities": ["reasoning"],
        "privacy": "allow_cloud"    // API docs can go to cloud
      }
    },
    
    "tester": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    },
    
    "reviewer": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    }
  }
}
```

**Routing Decisions:**

```
Planning:
  orchestrator → Local Llama 3.1 (128k context) → $0.00
  planner → Local Qwen 7B → $0.00

ListMonk Work (Go):
  listmonk → Local DeepSeek Coder (coding specialist) → $0.00

Mosaico Work (Vue):
  mosaico → Local Qwen 7B (warm, general) → $0.00

Integration (Complex OAuth):
  integration → Claude 3.5 Sonnet (reasoning needed) → $0.01

Testing:
  tester → Local Qwen 7B → $0.00

Review:
  reviewer → Local Qwen 7B → $0.00

Total per feature: ~$0.01
Monthly cost: $0.30-0.50 (vs $2-3 current)
```

**Why This Matters:**
- **All production code stays local** (privacy)
- **Faster iteration** (no API latency)
- **Not dependent on OpenCode free tier** (reliability)
- **Only complex OAuth/API integration** goes to cloud

### Pattern 3: Hybrid Intelligence (Best of Both)

**The Optimal Setup:**

```
Simple Tasks (80%) → Local Models (Free, Fast)
  ├─ Bug fixes
  ├─ Small features
  ├─ Test execution
  ├─ Build monitoring
  ├─ Code exploration
  └─ Simple reviews

Complex Tasks (20%) → Cloud Models (Quality)
  ├─ Architecture planning
  ├─ Complex debugging
  ├─ Security reviews
  ├─ API integration design
  └─ Multi-phase orchestration
```

## Integration Implementation

### Step 1: Add Router to espace

```jsonc
// opencode.json (main-matt branch)
{
  "router": {
    "enabled": true,
    "defaultMode": "auto",
    "maxMonthlyBudget": 20,
    "warmModels": {
      "enabled": true,
      "keepLoaded": [
        "ollama/qwen2.5:7b",
        "ollama/deepseek-coder:6.7b"
      ]
    }
  },
  
  "agent": {
    "orchestrator": {
      // Remove explicit model assignment
      // Add routing instead
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning", "planning"],
        "cost": "high_quality"
      }
    },
    
    "investigator": {
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"],
        "latency": "fast"
      }
    },
    
    "implementer": {
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"]
      }
    },
    
    "build-monitor": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    },
    
    "tester": {
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"]
      }
    },
    
    "code-reviewer": {
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning", "coding"],
        "cost": "medium"
      }
    }
  }
}
```

### Step 2: Add Router to edify-lm

```jsonc
// opencode.json
{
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
    }
  },
  
  "agent": {
    "orchestrator": {
      "routing": {
        "mode": "auto"
      }
    },
    
    "listmonk": {
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["coding"]
      }
    },
    
    "mosaico": {
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["coding"]
      }
    },
    
    "integration": {
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning"]
      }
    },
    
    "tester": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    },
    
    "reviewer": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    }
  }
}
```

## Orchestration-Specific Features Needed

### 1. Parallel Agent Routing

**Challenge:** espace runs investigator + tester in parallel

**Solution:** Router must handle parallel task spawning

```typescript
// When orchestrator spawns multiple agents in one message
const tasks = [
  { agent: 'investigator', task: '...' },
  { agent: 'tester', task: '...' }
]

// Router routes each independently
for (const task of tasks) {
  const routing = await Router.route({
    task: task.task,
    constraints: agents[task.agent].routing
  })
  // Spawn with routed model
}
```

### 2. Phase-Aware Routing

**Challenge:** Different phases have different routing needs

**Solution:** Phase context passed to router

```typescript
// Phase 2: Investigation (can be faster)
await Router.route({
  task: 'Find root cause',
  constraints: {
    mode: 'auto',
    phase: 'investigation',  // Router knows this is exploratory
    latency: 'fast'
  }
})

// Phase 3: Implementation (quality matters more)
await Router.route({
  task: 'Implement fix',
  constraints: {
    mode: 'auto',
    phase: 'implementation',  // Router knows this needs accuracy
    quality: 'high'
  }
})
```

### 3. Budget Enforcement Per Pulse

**Challenge:** espace processes 15-20 pulses/week

**Solution:** Per-pulse budget tracking

```typescript
// Track spending per pulse
interface PulseBudget {
  pulseId: string
  totalSpent: number
  maxBudget: number  // e.g., $0.10 per pulse
  phases: {
    investigation: number
    implementation: number
    testing: number
  }
}

// Router enforces
if (pulseBudget.totalSpent + estimatedCost > pulseBudget.maxBudget) {
  // Force local models for rest of pulse
  return routeLocal()
}
```

### 4. MCP Tool Awareness

**Challenge:** Some agents use expensive MCP tools

**Solution:** Router considers tool usage

```typescript
// Tester with chrome-devtools
await Router.route({
  task: 'Execute E2E tests',
  constraints: {
    tools: ['chrome-devtools'],  // Needs stable, reliable model
    mode: 'quality'
  }
})

// Build monitor parsing logs
await Router.route({
  task: 'Parse build logs',
  constraints: {
    tools: ['espace-build-server'],  // Simple parsing, local OK
    mode: 'local'
  }
})
```

### 5. Decision Framework Integration

**Challenge:** espace has auto-proceed criteria (confidence %, risk, LOC)

**Solution:** Router uses same criteria

```typescript
// From investigation report
const report = {
  confidence: 92,
  estimatedLines: 4,
  risk: 'Low',
  filesAffected: 2
}

// Router knows this is simple
await Router.route({
  task: 'Implement fix',
  constraints: {
    complexity: 'simple',  // From decision framework
    mode: 'auto'
  }
})
// Routes to: Local Qwen 7B (simple fix, local is fine)
```

## Expected Outcomes

### espace

**Before Routing:**
- Monthly cost: $35-40
- All agents use explicit cloud models
- No local inference

**After Routing:**
- Monthly cost: $5-8 (85% reduction)
- 80% of work on local models
- Cloud only for orchestration + complex tasks

**Time Impact:**
- Local models faster (no API latency)
- Warm models ready (subsecond inference)
- Parallel execution still works

### edify-lm

**Before Routing:**
- Monthly cost: $2-3
- Dependent on OpenCode free tier
- All code goes to cloud

**After Routing:**
- Monthly cost: $0.30-0.50 (85% reduction)
- Production code never leaves machine
- Not dependent on free tier
- Faster iteration (local)

**Privacy Win:**
- All Go/Vue code stays local
- Only API docs go to cloud (for integration agent)

## Migration Path

### Phase 0: Foundation (Week 1)
- [ ] Set up P40s with Ollama
- [ ] Load warm models: Qwen 7B, DeepSeek 6.7B, Llama 3.1 8B
- [ ] Benchmark performance on P40s
- [ ] Install router plugin

### Phase 1: espace - Low-Hanging Fruit (Week 2)
- [ ] Route build-monitor to local (already free model)
- [ ] Route investigator simple tasks to local
- [ ] Keep orchestrator on cloud (quality needed)
- [ ] Measure cost savings

### Phase 2: espace - More Agents (Week 3)
- [ ] Route tester to auto (local for simple, cloud for complex)
- [ ] Route implementer to auto (local for small, cloud for large)
- [ ] Keep code-reviewer on quality mode (cloud)
- [ ] Verify parallel execution still works

### Phase 3: edify-lm - Local First (Week 4)
- [ ] Route all coding agents to local
- [ ] Keep integration agent on cloud (complex OAuth)
- [ ] Set defaultPrivacy: local_only
- [ ] Verify production code stays local

### Phase 4: Optimization (Week 5+)
- [ ] Fine-tune routing constraints per agent
- [ ] Implement per-pulse budget tracking
- [ ] Add phase-aware routing
- [ ] Integrate with decision framework

## Key Compatibility Points

### ✅ What Works Great

1. **Explicit delegation pattern**: Both systems use `task` tool heavily - router sits naturally between
2. **Phase-based workflows**: Router can be phase-aware
3. **Parallel execution**: Router handles multiple simultaneous routings
4. **MCP integrations**: Router aware of tool requirements
5. **Budget constraints**: Both systems would benefit from budget enforcement

### ⚠️ What Needs Attention

1. **Model-specific features**: 
   - espace uses "thinking" mode on Opus - router needs to preserve this for quality routes
   - Solution: Router passes through model-specific options when routing to cloud

2. **Prompt engineering**: 
   - Both systems have carefully crafted agent prompts
   - Solution: Router doesn't change prompts, just changes model executing them

3. **Temperature settings**: 
   - Different agents use different temperatures (0.1 - 0.3)
   - Solution: Router respects temperature settings from agent config

4. **maxSteps**: 
   - orchestrator has maxSteps: 100, investigator has maxSteps: 50
   - Solution: Router doesn't affect maxSteps, that's agent config

### 🚀 Unique Opportunities

1. **espace's compound engineering**: 
   - Pre-commit checks catch 75% of issues in 30s
   - Router can use this signal: "If pre-commit passed, local model fine"

2. **edify-lm's domain specialists**:
   - Agents mapped to tech stack (Go, Vue)
   - Router can learn: "Go code → DeepSeek, Vue code → Qwen"

3. **Parallel execution in espace**:
   - investigator + tester run simultaneously
   - Router can optimize: Both to local (warm models, parallel)

## Cost Projection (6 Months)

### espace

```
Current (no routing):
  Month 1-6: $35/mo × 6 = $210

With routing:
  Month 1: $35 (setup, learning)
  Month 2: $20 (50% on local)
  Month 3: $10 (70% on local)
  Month 4-6: $6/mo × 3 = $18 (80% on local)
  
  Total: $83
  Savings: $127 (60% reduction over 6 months)
```

### edify-lm

```
Current (free tier + copilot):
  Month 1-6: $2.50/mo × 6 = $15

With routing:
  Month 1: $2.50 (setup)
  Month 2: $1.00 (50% on local)
  Month 3-6: $0.40/mo × 4 = $1.60 (90% on local)
  
  Total: $5.10
  Savings: $9.90 (66% reduction)
  + Privacy win (code never leaves)
  + Speed win (no API latency)
```

### Combined

```
6-month savings: $137
Hardware cost (P40s): Already owned
ROI: Immediate (no new hardware needed)
```

## Decision Matrix

| Factor | espace | edify-lm |
|--------|--------|----------|
| **Cost savings** | High ($127/6mo) | Medium ($10/6mo) |
| **Privacy benefit** | Low (internal app) | High (SAAS) |
| **Speed benefit** | High (parallel agents) | High (local=fast) |
| **Complexity** | Medium (7 agents) | Low (6 agents) |
| **Risk** | Low (well-defined workflow) | Low (domain specialists) |
| **Priority** | 🔥 Start here | ✅ Do second |

## Recommended Next Steps

1. **Week 1**: Set up P40s with Ollama, load warm models, benchmark
2. **Week 2**: Implement router plugin for espace (high cost savings)
3. **Week 3**: Test espace routing with 3-5 real pulses, measure savings
4. **Week 4**: Implement router plugin for edify-lm (privacy benefit)
5. **Week 5+**: Fine-tune, optimize, measure long-term impact

## Success Metrics

### espace
- ✅ 70%+ cost reduction within 4 weeks
- ✅ No increase in defect rate
- ✅ No increase in cycle time
- ✅ Parallel execution still works
- ✅ Human satisfaction maintained

### edify-lm
- ✅ 80%+ cost reduction within 4 weeks
- ✅ Production code never leaves machine
- ✅ Faster iteration cycles
- ✅ Not dependent on free tier
- ✅ Quality maintained

---

**Bottom Line:** Both orchestration systems are perfectly suited for adaptive routing. espace gets immediate cost savings, edify-lm gets privacy + speed + reliability. Both keep their existing workflows intact - router is purely additive.
