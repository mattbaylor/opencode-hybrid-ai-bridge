# Implementation vs Runtime Model Strategy

## TL;DR

**For Implementation (Building the Router):**
- Use `github-copilot/claude-sonnet-4.5` (you already have access)
- Cost: **$0-10** for entire implementation (included in your GitHub Copilot)

**For Runtime (Router Managing These Models):**
- Local: `ollama/qwen2.5:7b`, `ollama/deepseek-coder:6.7b` (free, P40s)
- Cloud: `github-copilot/claude-sonnet-4.5` for 20% of complex tasks

**Total Implementation Cost: ~$10** (all within existing subscriptions)

---

## Two Distinct Phases

### Phase 1: Building the Router (Development Time)

**You need:** A capable AI model to help you write the router code

**Available in OpenCode:**

| Model | Provider | Cost | Use For | Recommended? |
|-------|----------|------|---------|--------------|
| `github-copilot/claude-opus-4.5` | GitHub Copilot | Included | Complex architecture, reasoning | ✅ Yes (for design decisions) |
| `github-copilot/claude-sonnet-4.5` | GitHub Copilot | Included | Code generation, refactoring | ✅ **Best choice** (fast + capable) |
| `github-copilot/claude-haiku-4.0` | GitHub Copilot | Included | Simple tasks, boilerplate | ⚠️ Too simple for this |
| `opencode/glm-4.7-free` | OpenCode Free Tier | Free | Basic code generation | ⚠️ May struggle with complexity |
| `opencode/minimax-m2.1-free` | OpenCode Free Tier | Free | Simple tasks | ❌ Not suitable |

**Recommendation for Implementation:**

```bash
# Use OpenCode with Sonnet to build the router
cd ~/repo/opencode

# Set agent to use Sonnet
opencode --agent build "
I need to implement an adaptive routing brain for OpenCode following the design in:
~/repo/opencode-hybrid-ai-bridge/ADAPTIVE_ROUTING_DESIGN.md

Phase 1: Create TypeScript interfaces for:
1. Hardware detection (GPU VRAM, CPU, memory)
2. Engine scanner (Ollama, vLLM)
3. Model registry (capabilities, cost class, privacy)
4. Routing constraints and results

Create these in packages/router-adaptive/src/types.ts
"
```

**Why Sonnet (not Opus)?**
- Opus is overkill for code generation (slower, same quality)
- Sonnet is 3x faster, still excellent at TypeScript
- Save Opus for architectural decisions only

**Cost Analysis:**
- GitHub Copilot subscription: **Already paid**
- Sonnet usage for 60 hours of implementation: **$0** (unlimited in Copilot)
- Opus usage for 5 hours of design review: **$0** (unlimited in Copilot)
- **Total: $0**

---

### Phase 2: Router Runtime (Production Use)

**Router manages:** All model selection for espace and edify-lm

**Available Models to Route:**

#### Local Models (Free, runs on P40)

| Model | Provider | Size | Best For | Speed | Quality |
|-------|----------|------|----------|-------|---------|
| `ollama/qwen2.5:7b` | Ollama | 4.7GB | General coding, exploration | Fast (40+ tok/s) | Good |
| `ollama/deepseek-coder:6.7b` | Ollama | 6.7GB | Coding, debugging | Fast (35+ tok/s) | Good |
| `ollama/llama3.1:8b` | Ollama | 4GB | Large context (128k) | Medium (30+ tok/s) | Good |
| `ollama/codestral:22b` | Ollama | 13GB | Complex coding | Slower (15-20 tok/s) | Excellent |
| `ollama/qwen2.5:14b` | Ollama | 8.5GB | Better reasoning | Medium (25+ tok/s) | Excellent |
| `ollama-remote/qwen3-coder:30b` | Remote Ollama | 30GB | Production code (edify-lm) | Fast (remote) | Excellent |

#### Cloud Models (Paid, via GitHub Copilot)

| Model | Provider | Cost Tier | Best For | Context | Quality |
|-------|----------|-----------|----------|---------|---------|
| `github-copilot/claude-opus-4.5` | Anthropic | High ($0.015/1k) | Complex reasoning, architecture | 200k | Excellent |
| `github-copilot/claude-sonnet-4.5` | Anthropic | Medium ($0.003/1k) | General reasoning, coding | 200k | Excellent |
| `github-copilot/claude-haiku-4.0` | Anthropic | Low ($0.00025/1k) | Simple tasks, fast | 200k | Good |

#### Free Tier Cloud (OpenCode)

| Model | Provider | Cost | Best For | Limits |
|-------|----------|------|----------|--------|
| `opencode/glm-4.7-free` | OpenCode | Free | Build monitoring, simple parsing | Rate limited |
| `opencode/minimax-m2.1-free` | OpenCode | Free | Test writing | Rate limited |

---

## Recommended Implementation Strategy

### Use OpenCode to Build Itself

**Meta-strategy:** Use OpenCode (with Sonnet) to implement the routing brain for OpenCode.

#### Step 1: Architecture Phase (Use Opus)

```bash
cd ~/repo/opencode-hybrid-ai-bridge

opencode --model github-copilot/claude-opus-4.5 "
Review all design documents in this directory and answer:

1. What are the critical integration points in OpenCode core?
2. Where exactly should routing logic inject (file:line)?
3. What's the fallback strategy if routing fails?
4. How do we ensure backward compatibility?

Provide a detailed technical review focusing on risks and mitigations.
"
```

**Cost:** ~$0.50 (included in Copilot)  
**Time:** 30 minutes  
**Output:** Architecture validation, risk assessment

#### Step 2: Type Definitions (Use Sonnet)

```bash
cd ~/repo/opencode/packages

opencode --agent build "
Create a new package 'router-adaptive' with TypeScript interfaces for:

1. HardwareInfo (GPU, CPU, memory detection results)
2. InferenceEngine (Ollama, vLLM abstraction)
3. ModelMetadata (capabilities, cost, privacy)
4. RoutingConstraints (mode, privacy, cost preferences)
5. RoutingResult (selected model + fallbacks)

Use Zod schemas for runtime validation.
Follow OpenCode's existing patterns in packages/opencode/src/provider/
"
```

**Cost:** $0 (Copilot included)  
**Time:** 1 hour  
**Output:** Complete type system

#### Step 3: Hardware Detection (Use Sonnet)

```bash
opencode --agent build "
Implement hardware detection in packages/router-adaptive/src/hardware/detector.ts

Requirements:
1. Detect NVIDIA GPUs using nvidia-smi
2. Parse VRAM total/free from CSV output
3. Detect CPU cores and memory
4. Handle missing GPU gracefully (return null)
5. Write tests for detection logic

Use child_process.exec() to run nvidia-smi.
"
```

**Cost:** $0  
**Time:** 2 hours  
**Output:** Working hardware detection with tests

#### Step 4: Engine Scanner (Use Sonnet)

```bash
opencode --agent build "
Implement Ollama scanner in packages/router-adaptive/src/engine/ollama.ts

Requirements:
1. Check if Ollama is running (http://localhost:11434/api/tags)
2. List available models from API
3. Detect loaded models (http://localhost:11434/api/ps)
4. Return engine metadata (endpoint, status, models)
5. Handle timeouts (1 second max)
6. Write tests mocking fetch()

Follow the design in ADAPTIVE_ROUTING_DESIGN.md lines 256-326.
"
```

**Cost:** $0  
**Time:** 2 hours  
**Output:** Ollama integration with tests

#### Step 5: Model Registry (Use Sonnet)

```bash
opencode --agent build "
Implement model registry in packages/router-adaptive/src/registry/index.ts

Requirements:
1. Scan local engines (Ollama) for available models
2. Scan cloud providers (GitHub Copilot) for available models
3. Infer capabilities from model names:
   - 'code', 'qwen', 'deepseek' → coding capability
   - 'claude', 'gpt-4' → reasoning capability
   - 'llama', 'mistral' → general capability
4. Assign cost classes: free (Ollama), low (Haiku), medium (Sonnet), high (Opus)
5. Assign privacy: local_only (Ollama), cloud_ok (GitHub Copilot)
6. Return unified registry of all models

Follow ADAPTIVE_ROUTING_DESIGN.md lines 599-709.
"
```

**Cost:** $0  
**Time:** 3 hours  
**Output:** Model registry with capability inference

#### Step 6: Adaptive Router (Use Sonnet for logic, Opus for review)

```bash
# Generate router logic
opencode --agent build --model github-copilot/claude-sonnet-4.5 "
Implement adaptive router in packages/router-adaptive/src/router/adaptive.ts

Requirements:
1. Filter models by privacy constraint (local_only vs cloud_ok)
2. Filter models by cost constraint (free, low, medium, high)
3. Infer task type from prompt (coding, reasoning, general)
4. Prefer local models when mode='auto'
5. Prefer warm/loaded models for speed
6. Return ranked list (primary + fallbacks)
7. Generate explanation of routing decision

Scoring algorithm:
- Warm model: +50 points
- Loaded model: +30 points
- Capability match: +20 points per capability
- Local: +10 points
- Cost penalty: -20 (high), -10 (medium), 0 (low/free)

Follow ADAPTIVE_ROUTING_DESIGN.md lines 711-902.
"

# Review the implementation
opencode --model github-copilot/claude-opus-4.5 "
Review the adaptive router implementation in:
packages/router-adaptive/src/router/adaptive.ts

Check for:
1. Edge cases (no models match constraints)
2. Fallback logic (what if primary model fails?)
3. Performance (is filtering/scoring efficient?)
4. Privacy leaks (can production code reach cloud?)
5. Budget enforcement integration points

Suggest improvements.
"
```

**Cost:** $0 (Sonnet) + $0.30 (Opus review)  
**Time:** 4 hours  
**Output:** Production-ready router with review notes

#### Step 7: OpenCode Integration (Manual + Opus Review)

```bash
# YOU read the code first (critical!)
cd ~/repo/opencode
code packages/opencode/src/session/prompt.ts
# Study lines 100-200 (model resolution logic)

# Then ask Opus for integration strategy
opencode --model github-copilot/claude-opus-4.5 "
I need to inject routing logic into SessionPrompt.prompt() before model resolution.

Current code (packages/opencode/src/session/prompt.ts lines 100-200):
<paste the model resolution code>

Requirements:
1. Check if router is enabled (config.router?.enabled)
2. Check if agent has explicit model (skip routing if so)
3. Call Router.route() with constraints from agent.routing
4. Parse result into { modelID, providerID }
5. Fall back to existing logic on error
6. Preserve all existing behavior when router disabled

Provide the exact code changes with line numbers.
"
```

**Cost:** $0.50 (Opus for critical integration)  
**Time:** 4 hours (including your manual review)  
**Output:** Integration plan with exact code changes

#### Step 8: Testing (Use Sonnet)

```bash
opencode --agent build "
Write comprehensive tests for the routing brain:

1. Unit tests for hardware detection
2. Unit tests for engine scanner
3. Unit tests for model registry
4. Unit tests for adaptive router
5. Integration tests for SessionPrompt routing
6. Integration tests for Task tool routing

Use OpenCode's existing test patterns from:
packages/opencode/src/__tests__/

Aim for >90% code coverage.
"
```

**Cost:** $0  
**Time:** 3 hours  
**Output:** Test suite with high coverage

---

## Total Cost Breakdown

### Implementation Phase (Building the Router)

| Task | Model | Usage | Cost |
|------|-------|-------|------|
| Architecture review | Opus | 10k tokens | $0.15 (included) |
| Type definitions | Sonnet | 5k tokens | $0.02 (included) |
| Hardware detection | Sonnet | 8k tokens | $0.02 (included) |
| Engine scanner | Sonnet | 10k tokens | $0.03 (included) |
| Model registry | Sonnet | 15k tokens | $0.05 (included) |
| Adaptive router | Sonnet | 20k tokens | $0.06 (included) |
| Router review | Opus | 15k tokens | $0.23 (included) |
| Integration planning | Opus | 20k tokens | $0.30 (included) |
| Test generation | Sonnet | 30k tokens | $0.09 (included) |
| **Total** | | **133k tokens** | **$0.95** ✅ **FREE** (GitHub Copilot) |

**Actual Cost:** $0 (all usage covered by GitHub Copilot subscription you already have)

---

### Runtime Phase (Router in Production)

#### espace Monthly Cost

**Before Routing:**
```
orchestrator:     100 calls × $0.015 (Opus)     = $1.50
investigator:     150 calls × $0.015 (Opus)     = $2.25
implementer:      200 calls × $0.003 (Sonnet)   = $0.60
build-monitor:    100 calls × $0.00  (GLM free) = $0.00
tester:           100 calls × $0.015 (Opus)     = $1.50
code-reviewer:    80 calls  × $0.003 (Sonnet)   = $0.24
Total:                                            $6.09/week × 4.3 = $26.19/month
```

**After Routing:**
```
orchestrator:     100 calls × $0.003 (Sonnet, quality mode)           = $0.30
investigator:     150 calls × $0.00  (Ollama qwen2.5:7b, local)      = $0.00
implementer:      200 calls × $0.00  (Ollama qwen2.5:7b, local)      = $0.00
build-monitor:    100 calls × $0.00  (Ollama qwen2.5:7b, local)      = $0.00
tester:           80 calls  × $0.00  (Ollama qwen2.5:7b, local)      = $0.00
                  20 calls  × $0.003 (Sonnet, complex tests)         = $0.06
code-reviewer:    80 calls  × $0.003 (Sonnet, quality mode)          = $0.24
Total:                                                                 $0.60/week × 4.3 = $2.58/month

Savings: $26.19 - $2.58 = $23.61/month (90% reduction)
```

#### edify-lm Monthly Cost

**Before Routing:**
```
orchestrator:     50 calls  × $0.003 (Sonnet)                = $0.15
planner:          20 calls  × $0.00  (GLM free)              = $0.00
listmonk:         100 calls × $0.00  (Ollama remote, 30b)    = $0.00
mosaico:          100 calls × $0.00  (Ollama remote, 30b)    = $0.00
integration:      30 calls  × $0.003 (Sonnet)                = $0.09
tester:           40 calls  × $0.00  (Minimax free)          = $0.00
reviewer:         30 calls  × $0.00  (GLM free)              = $0.00
Total:                                                         $0.24/week × 4.3 = $1.03/month
```

**After Routing:**
```
orchestrator:     50 calls  × $0.00  (Ollama llama3.1:8b, local)     = $0.00
planner:          20 calls  × $0.00  (Ollama qwen2.5:7b, local)      = $0.00
listmonk:         100 calls × $0.00  (Ollama remote qwen3:30b)       = $0.00
mosaico:          100 calls × $0.00  (Ollama remote qwen3:30b)       = $0.00
integration:      30 calls  × $0.003 (Sonnet, complex OAuth)         = $0.09
tester:           40 calls  × $0.00  (Ollama qwen2.5:7b, local)      = $0.00
reviewer:         30 calls  × $0.00  (Ollama qwen2.5:7b, local)      = $0.00
Total:                                                                 $0.09/week × 4.3 = $0.39/month

Savings: $1.03 - $0.39 = $0.64/month (62% reduction)
```

**Note:** edify-lm already uses local Ollama heavily, so savings are smaller but privacy is greatly improved (100% production code local).

---

## Recommended Model Assignments

### During Implementation (You building the router)

```jsonc
// ~/.opencode/config.json (your personal OpenCode config)
{
  "model": "github-copilot/claude-sonnet-4.5",  // Default for coding
  "agent": {
    "build": {
      "model": "github-copilot/claude-sonnet-4.5",
      "description": "Code generation agent"
    },
    "review": {
      "model": "github-copilot/claude-opus-4.5",
      "description": "Architecture review agent"
    }
  }
}
```

### After Implementation (Runtime routing)

#### espace Routing Config

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "auto",
    "defaultPrivacy": "allow_cloud",
    "warmModels": {
      "keepLoaded": [
        "ollama/qwen2.5:7b",      // General purpose, fast
        "ollama/deepseek-coder:6.7b"  // Coding specialist
      ]
    },
    "maxMonthlyBudget": 10  // Reduced from $26
  },
  "agent": {
    "orchestrator": {
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning"],
        "cost": "medium",  // Allow Sonnet (not Opus)
        "privacy": "allow_cloud"
      }
    },
    "investigator": {
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"],
        "cost": "free",  // Prefer local
        "privacy": "allow_cloud"
      }
    },
    "implementer": {
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"],
        "cost": "free",  // Prefer local
        "privacy": "allow_cloud"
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
        "capabilities": ["coding"],
        "cost": "free",  // Prefer local
        "privacy": "allow_cloud"
      }
    },
    "code-reviewer": {
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning", "coding"],
        "cost": "medium",  // Allow Sonnet
        "privacy": "allow_cloud"
      }
    }
  }
}
```

**Expected Routing:**
- orchestrator: `github-copilot/claude-sonnet-4.5` (quality mode, but Sonnet not Opus)
- investigator: `ollama/qwen2.5:7b` (simple searches, local)
- implementer: `ollama/qwen2.5:7b` (small fixes, local) or `github-copilot/claude-sonnet-4.5` (large changes)
- build-monitor: `ollama/qwen2.5:7b` (always local)
- tester: `ollama/qwen2.5:7b` (test execution, local)
- code-reviewer: `github-copilot/claude-sonnet-4.5` (quality mode)

#### edify-lm Routing Config

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "local",
    "defaultPrivacy": "local_only",  // Production code stays local
    "warmModels": {
      "keepLoaded": [
        "ollama/qwen2.5:7b",
        "ollama/llama3.1:8b"  // Large context
      ]
    },
    "maxMonthlyBudget": 2
  },
  "agent": {
    "orchestrator": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    },
    "planner": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    },
    "listmonk": {
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "preferredModel": "ollama-remote/qwen3-coder:30b"  // Already configured
      }
    },
    "mosaico": {
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "preferredModel": "ollama-remote/qwen3-coder:30b"
      }
    },
    "integration": {
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning"],
        "cost": "medium",
        "privacy": "allow_cloud"  // Only agent that can use cloud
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

**Expected Routing:**
- orchestrator: `ollama/llama3.1:8b` (local coordination)
- planner: `ollama/qwen2.5:7b` (local planning)
- listmonk: `ollama-remote/qwen3-coder:30b` (production Go code, local)
- mosaico: `ollama-remote/qwen3-coder:30b` (production Vue code, local)
- integration: `github-copilot/claude-sonnet-4.5` (complex OAuth, cloud OK)
- tester: `ollama/qwen2.5:7b` (local testing)
- reviewer: `ollama/qwen2.5:7b` (local review)

---

## Quick Start Commands

### Build the Router Using OpenCode

```bash
# Step 1: Create package structure
cd ~/repo/opencode/packages
mkdir -p router-adaptive/src/{hardware,engine,registry,router}

# Step 2: Generate types (use Sonnet)
opencode --agent build "
Create TypeScript type definitions in packages/router-adaptive/src/types.ts
following ADAPTIVE_ROUTING_DESIGN.md. Include:
- Hardware (GPU, CPU, memory)
- Engine (Ollama, vLLM)
- Model (capabilities, cost, privacy)
- Routing (constraints, results)
Use Zod schemas.
"

# Step 3: Implement hardware detection (use Sonnet)
opencode --agent build "
Implement hardware/detector.ts to detect NVIDIA GPUs using nvidia-smi.
Parse CSV output for GPU name, VRAM total, VRAM free.
Include tests.
"

# Step 4: Implement engine scanner (use Sonnet)
opencode --agent build "
Implement engine/ollama.ts to scan for Ollama at localhost:11434.
List models via /api/tags endpoint.
Include tests with fetch mocks.
"

# Step 5: Implement model registry (use Sonnet)
opencode --agent build "
Implement registry/index.ts to build unified model catalog.
Scan local engines (Ollama) and cloud providers (GitHub Copilot).
Infer capabilities from model names.
Include tests.
"

# Step 6: Implement adaptive router (use Sonnet + Opus review)
opencode --agent build "
Implement router/adaptive.ts to select models based on constraints.
Filter by privacy, cost, capabilities.
Score models (warm +50, loaded +30, capability match +20).
Prefer local when mode='auto'.
Include tests.
"

opencode --model github-copilot/claude-opus-4.5 "
Review router/adaptive.ts for edge cases, privacy leaks, performance issues.
"

# Step 7: Integrate with OpenCode core (manual + Opus guidance)
opencode --model github-copilot/claude-opus-4.5 "
How should I integrate the router into SessionPrompt.prompt()?
I need to inject routing before model resolution.
Show me the exact code changes.
"

# Step 8: Test everything
npm test
```

---

## Summary

**For Implementation:**
- Use `github-copilot/claude-sonnet-4.5` for all code generation (fast, capable, included)
- Use `github-copilot/claude-opus-4.5` sparingly for architecture review only
- **Total cost: $0** (included in GitHub Copilot)

**For Runtime:**
- Local: `ollama/qwen2.5:7b`, `ollama/deepseek-coder:6.7b` (80% of tasks, free)
- Cloud: `github-copilot/claude-sonnet-4.5` (20% of tasks, $0.003/1k tokens)
- **espace savings: $23.61/month** (90% reduction)
- **edify-lm savings: $0.64/month** (62% reduction) + 100% privacy

**Total Investment:**
- Implementation time: 60 hours over 6 weeks
- Implementation cost: $0 (using GitHub Copilot you already have)
- Runtime savings: $24.25/month = $291/year

**ROI: Immediate** (no upfront cost, immediate savings)
