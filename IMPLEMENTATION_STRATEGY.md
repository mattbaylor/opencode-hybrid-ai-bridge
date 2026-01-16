# Implementation Strategy: Cost vs Capability Analysis

## Executive Summary

**Best approach:** Hybrid implementation using **you (human) + AI assistant** with a **phased, incremental strategy**.

**Rationale:**
- This is a **greenfield project** requiring architectural decisions, not just code generation
- OpenCode core integration requires understanding of existing codebase structure
- Hardware-specific optimizations (DGX Spark edge AI units) benefit from iterative tuning
- Budget is constrained, so prefer manual work where high-value

**Timeline:** 4-6 weeks (part-time)  
**Cost:** $50-150 in AI assistance  
**Success rate:** 90%+ (vs 60% fully automated)

---

## Cost vs Capability Matrix

| Approach | Timeline | AI Cost | Success | Pros | Cons |
|----------|----------|---------|---------|------|------|
| **You alone** | 10-12 weeks | $0 | 70% | Full control, deep learning | Slow, TypeScript learning curve |
| **AI coding agent (full autonomy)** | 2-4 weeks | $400-800 | 60% | Fast initial progress | High failure risk, hard to debug, expensive iterations |
| **You + AI assistant (recommended)** | 4-6 weeks | $50-150 | 90% | Balanced speed + control | Requires active involvement |
| **Hire contractor** | 2-3 weeks | $5,000-10,000 | 85% | Professional quality | Very expensive, handoff issues |

---

## Recommended Strategy: Phased Hybrid Approach

### Phase 0: Foundation (Week 1) - **You + AI Assistant**

**What you do:**
- Set up development environment
- Install Ollama, download models
- Fork/clone OpenCode repo
- Run existing tests to understand structure
- Read OpenCode codebase (provider system, agent system)

**What AI does:**
- Generate boilerplate code (TypeScript interfaces, Zod schemas)
- Write hardware detection scripts (nvidia-smi parsing, DGX Spark detection)
- Create test fixtures

**Cost:** ~$10-20 (mostly code generation, low complexity)

**Tools to use:**
- **OpenCode itself** (with Claude Sonnet) - free via GitHub Copilot
- **Cursor/Windsurf** (if you have subscription)
- **GitHub Copilot Chat** (if available)

**Specific tasks:**
```bash
# You do:
git clone ~/repo/opencode
cd opencode
npm install
npm test  # Understand test structure

# Download models based on hardware architecture choice (see EXECUTIVE_SUMMARY_ESPACE.md)
ollama pull qwen2.5:0.5b      # Interactive (fast)
ollama pull qwen2.5:7b         # General purpose
ollama pull qwen2.5-coder:7b   # Code-optimized
ollama pull deepseek-r1:32b    # Reasoning
ollama pull deepseek-r1:70b    # Complex reasoning (if sufficient hardware)

# AI assists:
# "Generate TypeScript interface for GPU detection result"
# "Write function to parse nvidia-smi CSV output"
# "Create Zod schema for RouterConfig with execution location support"
# "Add support for DGX Spark hardware detection"
```

**Output:** Development environment ready, foundational types defined

---

### Phase 1: Core Router + Context Optimization (Week 2-3) - **AI-Heavy with Your Oversight**

**What you do:**
- Review AI-generated code for correctness
- Write integration tests
- Make architectural decisions (alternate model selection strategies, scoring algorithms)
- Test CodeMap integration on espace codebase
- Measure token reduction benchmarks
- Debug edge cases

**What AI does:**
- Implement model registry
- Write engine scanners (Ollama, vLLM, cloud providers)
- Generate capability inference logic
- Write adaptive router scoring algorithm
- Integrate CodeMap for context optimization
- Create metrics collection system

**CodeMap Integration Tasks (NEW):**
1. Install CodeMap CLI: `npm install -g codemap` or build from source
2. Test CodeMap on espace C# codebase:
   ```bash
   cd ~/repo/espace
   codemap scan . --languages csharp --output .codemap/index.json
   time codemap scan .  # Measure build time
   ```
3. Implement `src/router/codemap.ts` (index query interface)
4. Implement `src/router/context-optimizer.ts` (token reduction logic)
5. Integrate with routing logic (update `route()` function)
6. Measure token reduction on sample tasks (target: 41-77%)

**Cost:** ~$20-40 (moderate complexity, some reasoning required)

**Best AI approach:**

**Option A: OpenCode Task Agent (Free)**
```bash
# Use OpenCode to build OpenCode routing plugin
cd ~/repo/opencode/packages
mkdir router-adaptive

opencode "Create a TypeScript package for adaptive model routing with:
- Hardware detection (nvidia-smi, DGX Spark detection)
- Ollama API integration
- Model registry with capability inference
- Adaptive routing algorithm
- CodeMap integration for context optimization
Follow the design in ~/repo/opencode-hybrid-ai-bridge/ROUTING_BRAIN_PLAN.md Phase 1 and Phase 1.5"
```

**Option B: Cursor/Windsurf Composer (Paid)**
- Better for multi-file refactoring
- Can reference multiple design docs
- ~$20/month subscription

**Your review checklist:**
- [ ] Does hardware detection handle missing GPUs gracefully?
- [ ] Does Ollama scanner timeout appropriately?
- [ ] Are capabilities inferred correctly from model names?
- [ ] Does scoring algorithm prefer local models?
- [ ] Are metrics collected for all routing decisions?

**Output:** Working router plugin with tests

---

### Phase 2: OpenCode Integration (Week 3-4) - **You-Heavy with AI Assistance**

**What you do:**
- Understand OpenCode's SessionPrompt flow (critical path)
- Identify exact injection points for routing
- Modify core OpenCode files (session/prompt.ts, tool/task.ts)
- Test integration thoroughly
- Handle edge cases (agent without routing, disabled router, etc.)

**What AI does:**
- Generate boilerplate for config schema updates
- Write unit tests for new code paths
- Suggest integration patterns

**Cost:** ~$10-20 (mostly refactoring existing code)

**Why you-heavy:**
This is the **highest risk phase**. Bugs here break OpenCode entirely. You need to:
- Read and understand existing OpenCode code
- Make surgical changes without breaking existing behavior
- Ensure backward compatibility

**AI assistance examples:**
```typescript
// You write the architecture:
// "I need to inject routing before model resolution in SessionPrompt.prompt()"

// AI generates the implementation:
// "Generate TypeScript function that:
// 1. Checks if router enabled in config
// 2. Checks if agent has explicit model (skip routing)
// 3. Calls Router.route() with constraints
// 4. Falls back to existing model resolution on error"
```

**Testing strategy:**
```bash
# You test manually:
cd ~/repo/opencode
npm test
npm run build

# Create test project
mkdir test-router
cd test-router
cat > opencode.json <<EOF
{
  "router": {
    "enabled": true
  },
  "agent": {
    "test": {
      "routing": {
        "mode": "local"
      }
    }
  }
}
EOF

# Test basic functionality
opencode --agent test "Hello world"  # Should route to local model
```

**Output:** Router integrated into OpenCode core, tests passing

---

### Phase 3: espace Integration (Week 4-5) - **Incremental Rollout**

**What you do:**
- Backup espace opencode.json
- Add router config (disabled initially)
- Enable routing for ONE agent first (build-monitor - safest)
- Test with real pulses
- Incrementally enable for other agents
- Monitor costs and quality

**What AI does:**
- Generate routing config from design docs
- Analyze routing logs for issues
- Suggest constraint tuning

**Cost:** ~$5-10 (mostly config generation)

**Incremental rollout schedule:**

**Day 1:** build-monitor only
```jsonc
{
  "router": {
    "enabled": true
  },
  "agent": {
    "build-monitor": {
      "routing": {
        "mode": "local"
      }
    },
    // All other agents: keep explicit models
  }
}
```

**Day 2-3:** Test 3-5 pulses, verify build-monitor routes to local

**Day 4:** Add investigator
```jsonc
"investigator": {
  "routing": {
    "mode": "auto",
    "cost": "low"
  }
}
```

**Day 5-6:** Test 5 pulses, measure cost savings

**Day 7:** Add implementer, tester

**Day 8-10:** Test 10 pulses, verify quality maintained

**Day 11:** Add orchestrator, code-reviewer (last, most critical)

**AI assistance:**
```bash
# Monitor routing decisions
tail -f ~/.opencode/logs/router.log

# Ask AI to analyze
opencode "Analyze router.log and tell me:
1. What % of calls went to local vs cloud?
2. Were any routing decisions suboptimal?
3. What constraints should I adjust?"
```

**Output:** espace fully routed, 70-80% local, costs reduced

---

### Phase 4: edify-lm Integration (Week 5-6) - **Similar to Phase 3**

**What you do:**
- Backup edify-lm opencode.json
- Add router config with privacy constraints
- Test privacy compliance (production code stays local)
- Incrementally enable routing per agent

**What AI does:**
- Generate privacy-focused routing config
- Audit logs for cloud leakage

**Cost:** ~$5-10

**Privacy verification:**
```bash
# Run feature end-to-end
cd ~/repo/edify-lm
opencode /start "Add email validation to subscriber import"

# Audit logs for privacy violations
grep -i "github-copilot" ~/.opencode/logs/router.log | grep -i "listmonk\|mosaico"
# Expected: No matches (production code agents never used cloud)

# Ask AI to verify
opencode "Analyze router logs and verify that:
1. No production Go code was sent to cloud
2. No production Vue code was sent to cloud
3. Only integration agent used cloud (OAuth documentation)"
```

**Output:** edify-lm fully routed, 95% local, 100% production code private

---

## Total Cost Breakdown

### AI Assistance Costs

| Phase | Approach | Estimated Cost | Notes |
|-------|----------|----------------|-------|
| Phase 0: Foundation | OpenCode free tier | $0-5 | Simple code generation |
| Phase 1: Core Router | OpenCode + occasional Claude Sonnet | $20-40 | Complex logic, but mostly deterministic |
| Phase 2: OpenCode Integration | Mostly manual, light AI assist | $10-20 | Critical path, your expertise needed |
| Phase 3: espace Integration | Config generation + log analysis | $5-10 | Mostly configuration |
| Phase 4: edify-lm Integration | Config generation + privacy audit | $5-10 | Similar to Phase 3 |
| Testing & Tuning | OpenCode for analysis | $10-30 | Iterative refinement |
| **Total** | | **$50-115** | |

### Time Investment

| Phase | Your Time | AI Time | Total Wall Time |
|-------|-----------|---------|-----------------|
| Phase 0: Foundation | 8 hours | 2 hours | 2-3 days |
| Phase 1: Core Router | 12 hours | 8 hours | 5-7 days |
| Phase 2: OpenCode Integration | 16 hours | 4 hours | 5-7 days |
| Phase 3: espace Integration | 8 hours | 2 hours | 5-7 days |
| Phase 4: edify-lm Integration | 6 hours | 2 hours | 3-5 days |
| Testing & Tuning | 10 hours | 2 hours | 5-7 days |
| **Total** | **60 hours** | **20 hours** | **4-6 weeks** |

**Your availability:** Assume 10-15 hours/week = 4-6 weeks calendar time

---

## Alternative Approaches (Not Recommended)

### ❌ Approach A: Fully Autonomous AI Agent

**Example:** Use Devin, Replit Agent, or similar

**Pros:**
- Fastest initial progress (days, not weeks)
- Minimal your time investment

**Cons:**
- **High cost:** $400-800 for full implementation
- **High failure risk:** AI agents struggle with:
  - Cross-package refactoring (OpenCode has multiple packages)
  - Understanding existing architecture without docs
  - Debugging integration issues
  - Hardware-specific optimizations (DGX Spark edge AI units, cloud GPU burst capability)
- **Hard to recover:** If AI gets stuck, you inherit messy half-finished code
- **Poor learning:** You don't understand the system you built

**When to use:** Never for this project (too complex, too critical)

---

### ❌ Approach B: You Alone (No AI)

**Pros:**
- Zero AI cost
- Deep learning experience
- Full control

**Cons:**
- **Very slow:** 10-12 weeks (vs 4-6 with AI)
- **TypeScript learning curve:** If not experienced
- **Boilerplate fatigue:** Lots of tedious type definitions, schemas, tests
- **Debugging alone:** No pair-programming benefit

**When to use:** If you have 3+ months and want to deeply learn TypeScript/OpenCode internals

---

### ⚠️ Approach C: Hire Contractor

**Pros:**
- Professional quality
- Fast completion (2-3 weeks)
- Can handle full implementation

**Cons:**
- **Very expensive:** $5,000-$10,000 for 40-60 hours @ $100-150/hr
- **Handoff issues:** You still need to maintain it
- **Less customization:** Contractor may not optimize for your specific workflows

**When to use:** If this is mission-critical and you have budget

---

## Recommended Tool Stack

### Primary: OpenCode Itself (Free)

**Why:**
- You're building an OpenCode plugin - use OpenCode to build it!
- Free via GitHub Copilot access
- Understands OpenCode architecture (if you provide context)
- Good at TypeScript generation

**How to use:**
```bash
cd ~/repo/opencode/packages/router-adaptive

# Provide context
cat ~/repo/opencode-hybrid-ai-bridge/ADAPTIVE_ROUTING_DESIGN.md

opencode "Implement the HardwareDetector namespace from ADAPTIVE_ROUTING_DESIGN.md.
Focus on detecting NVIDIA GPUs using nvidia-smi.
Write tests using the OpenCode test patterns I showed you."
```

### Secondary: Cursor/Windsurf (Optional)

**When to use:**
- Multi-file refactoring (Phase 2 integration)
- Complex debugging sessions
- Pair-programming style

**Cost:** $20/month (Cursor Pro) or $10/month (Cursor free tier may suffice)

### Tertiary: Claude/ChatGPT Web (Budget Option)

**When to use:**
- Architectural questions
- Code review
- Design validation

**Cost:** Free (Claude.ai) or $20/month (ChatGPT Plus)

---

## Risk Mitigation

### Risk 1: OpenCode Integration Breaks Existing Functionality

**Probability:** Medium  
**Impact:** High (espace and edify-lm stop working)

**Mitigation:**
1. Work on fork of OpenCode initially
2. Write comprehensive tests before integration
3. Test with simple agents first (build, plan)
4. Keep explicit model alternates in config
5. Implement feature flag (`router.enabled: false`)

### Risk 2: Local Models Too Slow

**Probability:** Low (DGX Spark units are powerful)  
**Mitigation:**

1. Benchmark DGX Spark performance in Phase 0
2. Keep warm model pool (qwen2.5:7b, deepseek-coder:6.7b)
3. Router can fall back to cloud for large tasks
4. Optimize with smaller models if needed (qwen2.5:3b)

### Risk 3: Cost Savings Don't Materialize

**Probability:** Low (80% local routing likely)  
**Impact:** Medium (wasted effort)

**Mitigation:**
1. Measure baseline costs accurately in Phase 0
2. Track costs per-agent from day 1
3. Tune routing constraints based on actual usage
4. Even 50% local = $15-20/mo savings (pays for itself)

### Risk 4: Quality Degradation with Local Models

**Probability:** Medium (local models are smaller)  
**Impact:** High (bugs, failed reviews)

**Mitigation:**
1. Route critical agents to quality mode (orchestrator, code-reviewer)
2. Monitor pre-commit check pass rates
3. Use larger local models if needed (qwen2.5:14b, codestral:22b)
4. Keep commercial APIs or cloud GPU for complex tasks when quality matters

### Risk 5: Implementation Takes Longer Than Expected

**Probability:** Medium (all software projects do)  
**Impact:** Low (this is an optimization, not blocking)

**Mitigation:**
1. Phased approach allows stopping at any point
2. Even partial implementation (just espace) provides value
3. Can pause and resume without losing progress
4. Budget extra 2 weeks buffer (6 weeks → 8 weeks)

---

## Decision Framework

Use this to decide **when to use AI** vs **do it yourself**:

| Task Type | You | AI | Reason |
|-----------|-----|----|--------|
| **Architectural decisions** | ✅ | ❌ | Requires context, judgment |
| **Reading existing code** | ✅ | ❌ | You need to understand it |
| **Writing new interfaces** | ❌ | ✅ | Boilerplate, tedious |
| **Implementing algorithms** | 🟡 | ✅ | AI first draft, you review |
| **Writing tests** | ❌ | ✅ | AI is good at test generation |
| **Debugging integration** | ✅ | 🟡 | You lead, AI assists |
| **Config generation** | ❌ | ✅ | AI can follow templates |
| **Performance optimization** | ✅ | 🟡 | Requires profiling, iteration |
| **Documentation** | 🟡 | ✅ | AI drafts, you review/edit |

Legend:
- ✅ Primary responsibility
- 🟡 Shared/collaborative
- ❌ Not responsible

---

## Recommended Weekly Schedule

### Week 1: Foundation
- **Mon-Tue:** Set up environment, install Ollama, download models
- **Wed:** Install CodeMap CLI, test on espace C# codebase, measure index build time
- **Thu:** Read OpenCode codebase, understand provider/agent systems
- **Fri:** Generate foundational types with AI (interfaces, schemas)
- **Weekend:** Benchmark DGX Spark performance, measure baseline costs, analyze CodeMap token reduction

### Week 2: Core Router (Part 1)
- **Mon-Tue:** Implement hardware detection + engine scanner (AI-assisted)
- **Wed:** Implement CodeMap integration (codemap.ts, context-optimizer.ts)
- **Thu:** Build model registry + capability inference (AI-generated, you review)
- **Fri:** Write tests for Phase 1 components, validate token reduction metrics
- **Weekend:** Debug any issues

### Week 3: Core Router (Part 2) + Integration Start
- **Mon-Tue:** Implement adaptive routing algorithm (AI first draft, you tune)
- **Wed-Thu:** Add metrics collection + budget enforcement
- **Fri:** Start OpenCode integration (identify injection points)
- **Weekend:** Read SessionPrompt code deeply

### Week 4: OpenCode Integration
- **Mon-Wed:** Modify SessionPrompt, Task tool for routing
- **Thu-Fri:** Write integration tests, test with simple agents
- **Weekend:** Debug integration issues, ensure tests pass

### Week 5: espace Rollout
- **Mon:** Add router config to espace (disabled)
- **Tue:** Enable build-monitor only, test
- **Wed:** Enable investigator, test 3 pulses
- **Thu:** Enable implementer, tester, test 5 pulses
- **Fri:** Enable orchestrator, code-reviewer, test 5 pulses
- **Weekend:** Measure cost savings, analyze routing decisions

### Week 6: edify-lm Rollout + Tuning
- **Mon:** Add router config to edify-lm
- **Tue-Wed:** Incremental rollout (planner → listmonk → mosaico → tester → reviewer → integration)
- **Thu:** Test 5 features, verify privacy compliance
- **Fri:** Optimize warm model pool, tune constraints
- **Weekend:** Measure final savings, write retrospective

---

## Success Criteria

### Phase 0 Complete
- [ ] DGX Spark edge AI units detected correctly
- [ ] Ollama running, models downloaded
- [ ] Benchmark: qwen2.5:7b achieves > 30 tokens/sec
- [ ] OpenCode builds successfully
- [ ] Baseline costs documented
- [ ] CodeMap tested on espace codebase (index build time < 30 seconds for 517K LOC)
- [ ] CodeMap token reduction measured (target: 41-77% on sample tasks)

### Phase 1 Complete
- [ ] Router plugin compiles without errors
- [ ] Hardware detection works (nvidia-smi parsed)
- [ ] Ollama scanner detects running instance
- [ ] Model registry lists all available models
- [ ] Routing algorithm selects correct model for test cases
- [ ] CodeMap integration working (index query returns relevant symbols)
- [ ] Context optimizer reduces token usage by 41-77% on test tasks
- [ ] All unit tests pass (>90% coverage)

### Phase 2 Complete
- [ ] OpenCode integration compiles
- [ ] All existing OpenCode tests still pass
- [ ] New integration tests pass
- [ ] Routing can be disabled via config
- [ ] Fallback works when router errors

### Phase 3 Complete
- [ ] espace runs with routing enabled
- [ ] At least 70% of calls route to local
- [ ] Workflow quality maintained (pre-commit passes)
- [ ] Cost reduced by > 60%
- [ ] No regressions in existing workflows

### Phase 4 Complete
- [ ] edify-lm runs with routing enabled
- [ ] At least 90% of calls route to local
- [ ] 100% of production code stays local
- [ ] Cost reduced by > 70%
- [ ] Privacy compliance verified

---

## Monthly Budget After Implementation

### AI Assistance (Ongoing)

| Use Case | Frequency | Cost/mo |
|----------|-----------|---------|
| Tuning routing constraints | Weekly | $5-10 |
| Analyzing routing logs | Weekly | $5-10 |
| Debugging routing issues | As needed | $10-20 |
| **Total** | | **$20-40** |

### Cloud Model Usage (Reduced)

| System | Before | After | Savings |
|--------|--------|-------|---------|
| espace | $35 | $6-8 | $27-29 |
| edify-lm | $2.50 | $0.40 | $2.10 |
| **Total** | **$37.50** | **$6.40-8.40** | **$29-31** |

**Net Monthly Savings:** Based on hybrid edge AI + cloud burst model (see EXECUTIVE_SUMMARY_ESPACE.md)

**Payback Period:** $100 implementation cost / $30/mo savings = **3.3 months**

---

## Conclusion

**Best approach: You + AI Assistant (Hybrid)**

**Why:**
1. **Balanced cost:** $50-150 implementation (vs $400-800 for AI agent or $5k-10k for contractor)
2. **High success rate:** 90% (vs 60% for AI agent, 70% for solo)
3. **Learning:** You understand the system you built
4. **Sustainable:** You can maintain and extend it
5. **Incremental:** Can pause/resume at any phase

**Total Investment:**
- **Time:** 60 hours over 6 weeks (10 hrs/week)
- **Cost:** $50-150 in AI assistance
- **Payback:** 3 months of cost savings

**Expected Outcome:**
- espace: 80% local routing, $29/mo savings
- edify-lm: 95% local routing, $2/mo savings, 100% production code private
- **Annual savings:** $324 (vs $100 implementation cost)

**Start when ready!** The phased approach means you can begin with Phase 0 (foundation) and decide whether to continue after seeing results.
