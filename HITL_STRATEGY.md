# HITL Strategy: Managing the Human Bottleneck

> **Critical insight from waterfall vs agile conversation:** HITL is simultaneously the ultimate guardrail and ultimate bottleneck. It must be designed as a first-class, production-grade system, not an afterthought.

## Overview

This document defines the Human-in-the-Loop (HITL) strategy for both:
1. **Construction** - Building the routing brain (1-2 weeks)
2. **Runtime** - Operating the routing brain in production (ongoing)

**Core principle:** Design HITL to be **async-first with intelligent fallbacks**, never blocking workflows when humans are unavailable.

---

## Table of Contents

1. [The HITL Problem](#the-hitl-problem)
2. [Three-Tier Fallback Architecture](#three-tier-fallback-architecture)
3. [Construction HITL Strategy](#construction-hitl-strategy)
4. [Runtime HITL Strategy](#runtime-hitl-strategy)
5. [Learning System](#learning-system)
6. [Configuration Examples](#configuration-examples)
7. [Metrics and Success Criteria](#metrics-and-success-criteria)

---

## The HITL Problem

### The Core Tension

HITL is:
- ✅ **The ultimate guardrail** - Prevents catastrophic mistakes
- ❌ **The ultimate bottleneck** - Blocks autonomous progress  
- ⚠️ **Expensive** - Human time, context switching, workflow interruption
- ⚠️ **Unreliable** - Humans aren't always available (asleep, busy, distracted)

### Wrong vs Right Question

❌ **Wrong:** "When should we pause for human input?"

✅ **Right:** "How do we make the system resilient to humans being unavailable?"

### Design Principles

1. **Async-first** - Never block workflows waiting for humans
2. **Three-tier fallbacks** - Human → Conservative → Failsafe
3. **Budget enforcement** - Limit interruptions to stay sane
4. **Aggressive learning** - Reduce HITL 80%+ over 4 weeks
5. **Stratified strategies** - Different contexts need different HITL
6. **Measure everything** - HITL rate, correction rate, cost premium
7. **Use consensus to break Ralph Wiggum Loops** - When stuck, ask other models before asking human

**See also:**
- [RALPH_WIGGUM_LOOP.md](RALPH_WIGGUM_LOOP.md) - Avoiding inappropriate HITL
- [MIXTURE_OF_EXPERTS_CONSENSUS.md](MIXTURE_OF_EXPERTS_CONSENSUS.md) - Multi-model consensus protocol

---

## Three-Tier Fallback Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Tier 1: Human Available                                    │
│  • Best decision quality                                    │
│  • Highest latency (30s - 5min)                            │
│  • Use when: Human present + high stakes                    │
└─────────────────────────────────────────────────────────────┘
                          ↓ fallback if unavailable
┌─────────────────────────────────────────────────────────────┐
│  Tier 2: Conservative Autonomous                            │
│  • Good decision quality                                    │
│  • Low latency (< 1s)                                      │
│  • Use when: Human absent OR low confidence                 │
│  • Strategy: Prefer quality/safety over cost               │
└─────────────────────────────────────────────────────────────┘
                          ↓ fallback if conservative fails
┌─────────────────────────────────────────────────────────────┐
│  Tier 3: Fail-Safe Mode                                    │
│  • Guaranteed to work                                       │
│  • May be expensive (cloud) or slow                        │
│  • Use when: All routing heuristics uncertain              │
│  • Strategy: Known-good model from config                   │
└─────────────────────────────────────────────────────────────┘
```

### Conservative Selection Strategy

When human unavailable, router selects conservatively:

```typescript
function selectConservativeModel(
  decision: RouterDecision,
  constraints: Constraints
): Model {
  // Privacy constraints: Must stay local
  if (constraints.privacy === "local_only") {
    return findModel({
      type: "local",
      capabilities: ["reasoning", "coding"],
      sortBy: "context_window",  // Larger = more capable
      order: "desc"
    })
  }
  
  // High risk: Use best cloud model
  if (constraints.riskLevel === "critical") {
    return findModel({
      id: "github-copilot/claude-sonnet-4.5"  // Known good
    })
  }
  
  // Default: Use first fallback from AI recommendation
  return decision.fallback[0] ?? decision.model
}
```

**Key insight:** Conservative doesn't mean "always use expensive cloud model" - it means "make the safest choice given constraints."

---

## Construction HITL Strategy

### Context: Building the Router

**Environment:**
- Human actively building (present at terminal)
- Focused work sessions (2-4 hour blocks)
- Can respond to prompts in ~1 minute

**Strategy:** Synchronous HITL with checkpoints **during design**, not after implementation

### Checkpoint Placement

```typescript
const constructionCheckpoints = {
  // Before implementation (review design)
  beforeArchitectureDecisions: true,
  beforeSchemaDefinition: true,
  beforeAlgorithmImplementation: true,
  
  // After implementation (validate behavior)
  afterEachComponent: true,
  afterIntegration: true,
  
  // Real-world validation
  requireManualTest: true,      // Test on actual P40 hardware
  requireRealDataTest: true     // Test with real tasks
}
```

### Example: Building Hardware Detector

**Traditional (fail slow):**
```
Week 1: AI writes entire detection system
Week 2: Human discovers it doesn't detect P40s correctly
Week 3: Debug and rewrite detection logic
```

**HITL-assisted (fail fast):**
```
Day 1 Morning:
  AI: "I'll detect GPUs using nvidia-smi. Here's my approach..."
  Human: [Reviews design] "Approved, but also handle missing nvidia-smi"
  AI: [Implements with error handling]
  
Day 1 Afternoon:
  AI: "Implementation complete. Ready to test."
  Human: [Tests on P40 machine] "Works! Detects 24GB VRAM correctly ✓"
  
Result: Component working in 1 day, zero rework needed
```

### Construction Timeline Impact

| Approach | Timeline | Major Rewrites |
|----------|----------|----------------|
| Without HITL | 6 weeks | 2-3 |
| With HITL | 1-2 weeks | 0 |

**Why:** Catching issues during design (30 min review) is 10x faster than catching during testing (2-3 days rework).

---

## Runtime HITL Strategy

### Context: Using the Router

**Environment:**
- 24/7 operation (espace) or active dev sessions (edify-lm)
- High volume (50-100 decisions/day for espace)
- Humans not always available

**Strategy:** Async-first with budget enforcement and aggressive learning

### Decision Framework

```typescript
// When to block (wait for human)
function shouldBlock(decision: RouterDecision): boolean {
  return (
    // First time seeing this pattern + critical risk
    isNovelPattern(decision) && decision.riskLevel === "critical"
    
    // Privacy violation
    || wouldViolatePrivacy(decision)
    
    // Cost explosion
    || estimatedCost(decision) > 1.00
    
    // Very low confidence
    || decision.confidence < 0.3
    
    // Explicit requirement
    || decision.agent.requiresApproval === true
  )
}

// When to queue for async review
function shouldQueueForReview(decision: RouterDecision): boolean {
  return (
    // Medium confidence
    decision.confidence < 0.7 && decision.confidence >= 0.3
    
    // Medium risk
    || decision.riskLevel >= "medium"
    
    // Used conservative fallback
    || decision.tier === "conservative"
    
    // Novel but low risk
    || (isNovelPattern(decision) && decision.riskLevel === "low")
  )
}

// When to go fully autonomous
function canGoAutonomous(decision: RouterDecision): boolean {
  return (
    // High confidence
    decision.confidence >= 0.8
    
    // Learned pattern
    && hasSeenPatternBefore(decision, minApprovals = 5)
    
    // Low risk
    && decision.riskLevel === "low"
    
    // Within budget
    && estimatedCost(decision) < 0.05
    
    // No privacy concerns
    && !hasPrivacyConstraints(decision)
  )
}
```

### Budget Enforcement

**Problem:** HITL overhead is proportional to decision **frequency**, not task **importance**.

**Solution:** Limit interruptions per hour, reserve budget for important decisions.

```typescript
interface BudgetConfig {
  maxBlockingInterruptionsPerHour: number  // e.g., 5
  maxBlockingInterruptionsPerDay: number   // e.g., 20
  maxAsyncReviewsPerDay: number            // e.g., 50
}

class BudgetEnforcer {
  async shouldAskHuman(
    decision: RouterDecision,
    config: BudgetConfig
  ): Promise<boolean> {
    // Already exceeded budget?
    if (this.interruptionsThisHour >= config.maxBlockingInterruptionsPerHour) {
      return false  // Go autonomous, don't bother human
    }
    
    // Calculate decision importance
    const importance = this.calculateImportance(decision)
    
    // Reserve budget for high-importance decisions
    const budgetUsed = this.interruptionsThisHour / config.maxBlockingInterruptionsPerHour
    
    // Only interrupt if importance exceeds budget threshold
    return importance > budgetUsed
  }
  
  private calculateImportance(decision: RouterDecision): number {
    let score = 0
    
    // Confidence gap (low confidence = more important)
    score += (1 - decision.confidence) * 0.4
    
    // Risk level
    if (decision.riskLevel === "critical") score += 0.4
    else if (decision.riskLevel === "high") score += 0.2
    
    // Cost impact
    score += Math.abs(decision.costDelta) * 0.1
    
    // Privacy change
    if (decision.privacyChange) score += 0.2
    
    return Math.min(1.0, score)
  }
}
```

**Effect:**

```
Hour 1 (budget: 5 interruptions):
  Decision 1 (importance: 0.8) → Ask ✓ (1/5 used)
  Decision 2 (importance: 0.3) → Skip, go autonomous
  Decision 3 (importance: 0.9) → Ask ✓ (2/5 used)
  Decision 4 (importance: 0.5) → Skip, budget threshold now 0.4
  Decision 5 (importance: 0.95) → Ask ✓ (3/5 used)
  
Result: Only interrupted for truly important decisions
```

---

## Learning System

### Goal: Reduce HITL 80%+ Over 4 Weeks

```
Week 1: 80% HITL rate (learning phase)
Week 2: 40% HITL rate (common patterns learned)
Week 3: 15% HITL rate (most patterns covered)
Week 4+: 5% HITL rate (steady state)
```

### Pattern Recognition

```typescript
interface LearnedPattern {
  signature: string  // agent::taskType::capabilities::privacy::risk
  humanApprovals: number
  humanRejections: number
  preferredModel: Model | null
  lastSeen: number
}

class AdaptiveLearning {
  private patterns: Map<string, LearnedPattern> = new Map()
  
  async shouldCheckpoint(
    decision: RouterDecision,
    context: Context
  ): Promise<boolean> {
    const signature = this.generateSignature(decision, context)
    const learned = this.patterns.get(signature)
    
    if (!learned) {
      // Never seen this pattern, ask human
      return true
    }
    
    // High confidence pattern (5+ approvals, 0 rejections)
    if (learned.humanApprovals >= 5 && learned.humanRejections === 0) {
      return false  // Go autonomous
    }
    
    // Consistently rejected (2+ rejections)
    if (learned.humanRejections > 2) {
      return true  // Always ask
    }
    
    // Mixed signals, use confidence threshold
    const patternConfidence = learned.humanApprovals / 
      (learned.humanApprovals + learned.humanRejections)
    
    return patternConfidence < 0.8
  }
  
  private generateSignature(
    decision: RouterDecision,
    context: Context
  ): string {
    // Create fuzzy signature that groups similar decisions
    return [
      context.agent,
      this.classifyTask(context.task),
      decision.model.capabilities.sort().join(","),
      context.constraints.privacy,
      context.constraints.riskLevel
    ].join("::")
  }
  
  async recordFeedback(
    decision: RouterDecision,
    context: Context,
    approved: boolean,
    humanChoice?: Model
  ) {
    const signature = this.generateSignature(decision, context)
    const learned = this.patterns.get(signature) ?? {
      signature,
      humanApprovals: 0,
      humanRejections: 0,
      preferredModel: null,
      lastSeen: Date.now()
    }
    
    if (approved) {
      learned.humanApprovals++
      learned.preferredModel = decision.model
    } else {
      learned.humanRejections++
      learned.preferredModel = humanChoice ?? null
    }
    
    learned.lastSeen = Date.now()
    this.patterns.set(signature, learned)
  }
}
```

### Async Review Workflow

Instead of blocking, queue decisions for batch review:

```bash
# Morning routine (5 minutes)
$ opencode router review

┌─────────────────────────────────────────────────────────────┐
│  Overnight Routing Decisions (12 pending)                   │
├─────────────────────────────────────────────────────────────┤
│  1. [23:15] espace/implementer - "Add form validation"      │
│     AI: ollama/qwen2.5:7b                                   │
│     Used: github-copilot/claude-sonnet-4.5 (conservative)  │
│     Reason: Low confidence (0.63)                           │
│     → [a]pprove  [c]orrect  [s]kip                         │
└─────────────────────────────────────────────────────────────┘

Your input: a

✓ Approved. Router learning: implementer + form tasks → sonnet OK

Next? [y/n]: y

# Continue through remaining 11 decisions...

Result: 12 decisions validated in 5 minutes
Router learns patterns, future interruptions reduced
```

---

## Configuration Examples

### espace (24/7 Production .NET App)

**Context:**
- Humans not always available (2am runs)
- High volume (50-100 decisions/day)
- Mixed criticality (orchestrator critical, build-monitor routine)

**Strategy:** Async-first with critical exceptions

```jsonc
{
  "router": {
    "enabled": true,
    "hitl": {
      "strategy": "async-first",
      
      // Conservative fallback when human unavailable
      "fallbackStrategy": "prefer_quality",
      
      // Budget limits
      "budget": {
        "maxBlockingInterruptionsPerDay": 5,
        "maxAsyncReviewsPerDay": 50
      },
      
      // Only block for critical conditions
      "blockingConditions": [
        "first_time_pattern && agent.risk=critical",
        "privacy_violation",
        "cost > $1.00",
        "confidence < 0.3"
      ],
      
      // Queue everything else for morning review
      "asyncReviewConditions": [
        "confidence < 0.7",
        "agent.risk >= medium",
        "chose_fallback"
      ],
      
      // Learning
      "learningEnabled": true,
      "minApprovalsBeforeAutonomous": 5,
      "confidenceThreshold": 0.8
    }
  },
  
  "agent": {
    "orchestrator": {
      "routing": {
        "mode": "quality",
        "riskLevel": "critical",
        "requiresApproval": true  // First run blocks, then learns
      }
    },
    "build-monitor": {
      "routing": {
        "mode": "auto",
        "riskLevel": "low",
        "requiresApproval": false  // Fully autonomous
      }
    },
    "implementer": {
      "routing": {
        "mode": "auto",
        "riskLevel": "medium"
        // Queues for review if confidence < 0.7
      }
    }
  }
}
```

### edify-lm (Active Development SAAS)

**Context:**
- Human actively developing (present at terminal)
- Low volume (5-10 decisions/session)
- High privacy requirements (production code stays local)

**Strategy:** Synchronous with aggressive learning

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "local",
    "defaultPrivacy": "local_only",
    "hitl": {
      "strategy": "synchronous",
      
      // Human present, can respond immediately
      "humanResponseTimeout": 60000,  // 1 minute
      
      // Strict privacy enforcement
      "blockingConditions": [
        "privacy_change_local_to_cloud",  // Always block
        "confidence < 0.7",
        "first_time_pattern"
      ],
      
      // Acceptable interruption rate during active dev
      "budget": {
        "maxBlockingInterruptionsPerSession": 15
      },
      
      // Aggressive learning to reduce future interruptions
      "learningEnabled": true,
      "minApprovalsBeforeAutonomous": 3,  // Learn fast
      "confidenceThreshold": 0.75
    }
  },
  
  "agent": {
    "integration": {
      "routing": {
        "mode": "quality",
        "privacy": "allow_cloud",  // Only agent that can use cloud
        "riskLevel": "high",
        "requiresApproval": true  // Always ask first time
      }
    },
    "listmonk": {
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "riskLevel": "critical"  // Production Go code
        // Will pause if trying to route to cloud
      }
    },
    "planner": {
      "routing": {
        "mode": "auto",
        "privacy": "local_only",
        "riskLevel": "low"
        // Fully autonomous after 3 approvals
      }
    }
  }
}
```

---

## Metrics and Success Criteria

### Construction Metrics

Track during router development:

```typescript
interface ConstructionMetrics {
  // Velocity
  tasksCompletedPerDay: number
  tasksRequiringRework: number
  averageIterationsPerTask: number  // Target: < 1.2
  
  // HITL efficiency
  checkpointsPerTask: number
  averageCheckpointDuration: number
  checkpointsPreventingRework: number  // Should be high
  
  // Quality
  testsPassingFirstTime: number  // Target: > 80%
  integrationIssues: number      // Target: < 3
}
```

**Success criteria:**
- < 1.2 iterations per task (80% right first time)
- Checkpoints save more time than they cost
- 1-2 weeks total construction time

### Runtime Metrics

Track during production operation:

```typescript
interface RuntimeMetrics {
  // HITL frequency
  totalDecisions: number
  humanConsultedSynchronous: number
  humanConsultedAsynchronous: number
  autonomousDecisions: number
  hitlRate: number  // Percentage requiring human
  
  // HITL quality
  humanApprovalsOfAIChoice: number
  humanCorrectionsOfAIChoice: number
  humanCorrectionRate: number  // Target: < 10%
  
  // Cost of HITL
  averageHumanResponseTime: number
  totalHumanTimeSpent: number
  workflowDelayDueToHITL: number
  
  // Learning effectiveness
  hitlRateWeek1: number  // Baseline: 60-80%
  hitlRateWeek4: number  // Target: 5-10%
  hitlRateReduction: number  // Target: 80%+
  
  // Fallback usage
  conservativeFallbacksUsed: number
  failsafeFallbacksUsed: number
  fallbackCostPremium: number  // Target: < 15%
}
```

**Success criteria:**

| Metric | Week 1 | Week 4 | Target |
|--------|--------|--------|--------|
| HITL rate | 60-80% | 5-10% | 80%+ reduction |
| Correction rate | 20-30% | < 10% | Router learning |
| Response time | 2-5 min | < 30 sec | Async review quick |
| Cost premium | 20-30% | < 15% | Conservative not expensive |

### Dashboard

```bash
$ opencode router stats

┌─────────────────────────────────────────────────────────────┐
│  Router HITL Metrics (Last 7 Days)                          │
├─────────────────────────────────────────────────────────────┤
│  Total Decisions:           487                             │
│  Autonomous:                412 (85%)  ✓ Good               │
│  Human Consulted (Sync):    12 (2%)    ✓ Low               │
│  Human Consulted (Async):   63 (13%)   ✓ Acceptable        │
│                                                             │
│  Human Correction Rate:     8%         ✓ Excellent          │
│  Avg Response Time (Async): 8 minutes  ✓ Good              │
│  Fallback Cost Premium:     12%        ✓ Good              │
│                                                             │
│  HITL Rate Trend:                                           │
│    Week 1: 72%                                              │
│    Week 2: 38%                                              │
│    Week 3: 19%                                              │
│    Week 4: 15%  ← Current (79% reduction from week 1) ✓    │
│                                                             │
│  Top Learned Patterns (Autonomous):                         │
│    1. implementer::coding::local_only  (23 approvals)       │
│    2. tester::testing::local_only      (19 approvals)       │
│    3. investigator::exploration::cloud (15 approvals)       │
│                                                             │
│  Pending Review:            8 decisions                     │
└─────────────────────────────────────────────────────────────┘
```

---

## Implementation Roadmap

### Phase 0: Design (Completed)

✅ Define HITL strategy
✅ Design three-tier fallbacks
✅ Design learning system
✅ Design budget enforcement

### Phase 1: Construction Support (Week 1-2)

Implement HITL for building the router:

- [ ] Synchronous checkpoint system
- [ ] Design review prompts
- [ ] Component validation tests
- [ ] Real hardware test harness

### Phase 2: Runtime Core (Week 2)

Implement runtime HITL foundation:

- [ ] Confidence scoring in routing algorithm
- [ ] Three-tier fallback selection
- [ ] Decision logging/queueing
- [ ] Human prompt interface (CLI)

### Phase 3: Learning System (Week 3)

Implement adaptive learning:

- [ ] Pattern signature generation
- [ ] Pattern database
- [ ] Feedback recording
- [ ] Confidence threshold adaptation

### Phase 4: Budget Enforcement (Week 3)

Implement interruption management:

- [ ] Budget tracking (per hour, per day)
- [ ] Importance calculation
- [ ] Threshold-based gating
- [ ] Budget reset logic

### Phase 5: Async Review (Week 4)

Implement deferred decision review:

- [ ] Decision queue
- [ ] CLI review interface
- [ ] Batch approval
- [ ] Notification system (optional)

### Phase 6: Metrics & Tuning (Week 4-6)

Implement observability and optimization:

- [ ] Metrics collection
- [ ] Dashboard CLI command
- [ ] Learning effectiveness tracking
- [ ] Confidence threshold tuning

---

## Key Takeaways

1. **HITL is not optional** - It's the ultimate guardrail for autonomous AI
2. **HITL must be async-first** - Never block workflows waiting for humans
3. **Three-tier fallbacks are critical** - System must work when humans absent
4. **Budget enforcement prevents burnout** - Limit interruptions to stay sane
5. **Learning reduces HITL 80%+** - Week 1: 80% → Week 4: 5%
6. **Different contexts need different strategies** - Construction vs runtime, espace vs edify-lm
7. **Measure everything** - HITL rate, correction rate, cost premium

**The goal is not to eliminate HITL—it's to make it so efficient through learning, budgeting, and async workflows that it becomes nearly invisible while still providing the ultimate safety net.**

---

## References

- [ROUTING_BRAIN_PLAN.md](ROUTING_BRAIN_PLAN.md) - Technical implementation details
- [ORCHESTRATION_INTEGRATION_PLAN.md](ORCHESTRATION_INTEGRATION_PLAN.md) - Integration timeline
- [IMPLEMENTATION_STRATEGY.md](IMPLEMENTATION_STRATEGY.md) - Construction approach
- [Waterfall vs Agile Conversation](docs/waterfall-agile-hitl-discussion.md) - Original motivation
