# Architecture Revision Plan: Hybrid Ralph Loop + Multi-Agent System

**Date:** January 15, 2026  
**Status:** Planning Phase  
**Purpose:** Revise the architecture to combine Ralph loop's commit-based foundation with multi-agent orchestration patterns

---

## Executive Summary

Based on research showing that:
1. **Multi-agent systems can achieve top performance** (OpenHands: 77.6% SWE-bench)
2. **Commit-based relay provides safety and familiarity** (Ralph loop: proven in production)
3. **The choice between single/multi-agent depends on task characteristics**

We will revise the architecture to create a **hybrid system** that:
- Uses **Git commits as state boundaries** (Ralph loop foundation)
- Supports **both single-agent and multi-agent execution** (task-dependent)
- Provides **clear decision framework** for when to use each pattern
- Integrates with **OpenCode** for enterprise .NET and Go/Vue projects

---

## Revision Process Overview

### Phase 1: Analysis & Planning (This Document)
- Review existing specifications
- Identify conflicts and synergies
- Create decision framework for single vs multi-agent
- Deep dive into OpenHands SDK

### Phase 2: Architecture Design (Next Document)
- Design hybrid orchestration layer
- Specify agent coordination patterns
- Define state management strategy
- Plan OpenCode integration points

### Phase 3: Validation & Refinement
- Validate against espace (.NET) requirements
- Validate against edify-lm (Go/Vue) requirements
- Identify implementation risks
- Create proof-of-concept plan

---

## Part 1: Hybrid Ralph Loop + Multi-Agent Architecture

### 1.1 Current State Analysis

#### Existing Specifications to Review

1. **RELAY_ORCHESTRATION_SPEC.md** (Ralph loop foundation)
   - Commit-based relay pattern
   - Stateless agents (spawn → work → commit → exit)
   - Task queue as state machine
   - Git as single source of truth

2. **ORCHESTRATION_FRAMEWORK_SPEC.md** (Original session-based)
   - Centralized orchestrator
   - Session-based context
   - Multi-model consensus
   - Complex state management

3. **ARCHITECTURE_COMPARISON_RALPH_VS_SESSION.md**
   - Deep analysis of trade-offs
   - Identified fundamental incompatibilities
   - Led to Ralph loop pivot

4. **autonomous-coding-agents-research.md**
   - 15 system analysis
   - Originally concluded "single agent wins"
   - Now superseded by multi-agent analysis

5. **multi_agent_analysis.md** (New findings)
   - Multi-agent can achieve 77.6% (OpenHands)
   - Task-dependent architecture choice
   - Coordination overhead vs specialization gains

#### Key Insights from Analysis

**What to Keep:**
- ✅ Git commits as state boundaries (Ralph loop)
- ✅ Stateless agent execution between commits
- ✅ Task queue for work management
- ✅ Routing brain for quality-driven, cost-aware routing
- ✅ Quality verification (pre/post commit)
- ✅ Learning system for pattern recognition

**What to Add:**
- ➕ Multi-agent orchestration capability
- ➕ Decision framework (when to use single vs multi)
- ➕ Agent specialization patterns
- ➕ Coordination mechanisms (sequential, parallel, hierarchical)
- ➕ Dynamic agent selection based on task characteristics

**What to Reconcile:**
- 🔄 Session state vs stateless (hybrid approach needed)
- 🔄 Single orchestrator vs distributed agents
- 🔄 Long-running sessions vs commit boundaries
- 🔄 Context management across agents

### 1.2 Hybrid Architecture Vision

#### Core Principle

**Git commits as checkpoints, sessions as work units**

```
Task arrives
    ↓
Analyze task characteristics
    ↓
Decision Framework → Single Agent OR Multi-Agent
    ↓
Session starts (in-memory state)
    ↓
Agent(s) work on task
    ↓
Checkpoint: Git commit (state persisted)
    ↓
Continue OR Complete
    ↓
Session ends
    ↓
Next task inherits from Git HEAD
```

#### Key Components

**1. Task Analyzer**
- Examines incoming task
- Determines complexity, domains, parallelism potential
- Routes to appropriate pattern

**2. Agent Orchestrator**
- Manages single-agent execution
- Coordinates multi-agent teams
- Handles session lifecycle

**3. State Manager**
- Session state (ephemeral, in-memory)
- Git commits (persistent, immutable)
- Bridge between session and commit state

**4. Routing Brain**
- Model selection per agent/task
- Cost optimization
- Performance vs accuracy trade-offs

**5. Quality Verifier**
- Pre-commit checks
- Post-commit validation
- Multi-stage verification

### 1.3 Reconciliation Strategy

#### Issue 1: Session State vs Stateless Agents

**Solution: Hybrid State Model**

```
Session Layer (Ephemeral):
  - Task context
  - Agent coordination state
  - Intermediate results
  - Communication between agents
  - Planning and decision state

Commit Layer (Persistent):
  - Code changes
  - Test results
  - Quality metrics
  - Task completion markers
  - Design decisions (symlinked docs)
```

**Rules:**
- Session state exists ONLY during task execution
- Session state is discarded after commit
- Next task reads ONLY from Git (commit layer)
- No session state crosses task boundaries

**Benefits:**
- Multi-agent can coordinate within session
- Git remains single source of truth
- Ralph loop principle preserved
- Flexibility for complex coordination

#### Issue 2: Centralized vs Distributed Control

**Solution: Hierarchical Orchestration**

```
Task Queue (Centralized)
    ↓
Task Analyzer (Centralized)
    ↓
Orchestrator (Centralized coordination)
    ↓
Agent Execution (Distributed)
    - Single agent: Direct execution
    - Multi-agent: Coordinator + Specialists
    ↓
State Manager (Centralized)
    ↓
Git Commit (Persistent)
```

**Benefits:**
- Clear control point (task queue)
- Flexibility in execution (single or multi)
- Coordination when needed
- Simplicity when possible

#### Issue 3: Long-Running vs Commit Boundaries

**Solution: Progressive Checkpointing**

```
Task → Session → Checkpoint (commit) → Continue → Checkpoint → Complete
```

**Checkpoint criteria:**
- Unit of work complete (file, function, test)
- Tests pass
- Natural boundary reached
- Time limit (max 1 hour without checkpoint)

**Benefits:**
- Long-running tasks supported
- Safety via frequent commits
- Rollback at any checkpoint
- Progress preserved

### 1.4 Architecture Layers

#### Layer 1: Task Management
```
Component: Task Queue (.opencode/task_queue.md)
Responsibility: Work item tracking
State: Markdown file in git
Pattern: Ralph loop original
```

#### Layer 2: Task Analysis & Routing
```
Component: Task Analyzer + Routing Brain
Responsibility: Determine execution strategy
Inputs: Task description, context, history
Outputs: Execution plan (single/multi-agent, model selection)
Pattern: NEW - combines routing brain + decision framework
```

#### Layer 3: Orchestration
```
Component: Orchestrator
Responsibility: Manage session, coordinate agents
Patterns:
  - Single agent: Direct execution
  - Sequential multi-agent: Handoff coordination
  - Parallel multi-agent: Concurrent execution + aggregation
  - Hierarchical multi-agent: Manager + workers
```

#### Layer 4: Agent Execution
```
Component: Agents (single or multiple)
Responsibility: Execute work
Capabilities:
  - Code reading/writing
  - Tool use (LSP, tests, linters)
  - Context retrieval
  - Communication (multi-agent only)
```

#### Layer 5: State Management
```
Component: State Manager
Responsibility: Session ↔ Commit bridge
Patterns:
  - Session: In-memory during execution
  - Checkpoint: Commit to git
  - Recovery: Read from git HEAD
```

#### Layer 6: Quality Verification
```
Component: Quality Verifier
Responsibility: Multi-stage verification
Stages:
  - Real-time: Syntax, type checking
  - Pre-commit: Lint, unit tests
  - Post-commit: Integration tests, agenticQA
  - Human review: Final gate
```

### 1.5 Revision Action Items

**To create revised architecture:**

1. **Merge specifications:**
   - Take Ralph loop foundation (RELAY_ORCHESTRATION_SPEC.md)
   - Add multi-agent patterns (from multi_agent_analysis.md)
   - Keep routing brain (ROUTING_BRAIN_PLAN.md)
   - Keep quality verification (QUALITY_VERIFICATION.md)
   - Keep learning system concepts

2. **Add new components:**
   - Task Analyzer (decision framework)
   - Multi-agent orchestration layer
   - Session state manager
   - Coordination protocols

3. **Update existing components:**
   - ralph.sh → supports single AND multi-agent
   - Task queue → includes task characteristics metadata
   - State management → hybrid session + commit
   - Routing brain → per-agent model selection

4. **Define integration points:**
   - OpenCode integration (CLI, LSP, IDE)
   - Language-specific tooling (.NET, Go, Vue)
   - CI/CD integration
   - Human-in-the-loop touchpoints

---

## Part 2: Decision Framework for Single vs Multi-Agent

### 2.1 Decision Framework Overview

**Goal:** Automatically determine optimal agent pattern for each task

**Inputs:**
- Task description
- Codebase context
- Historical performance data
- Resource constraints (time, cost)

**Output:**
- Execution strategy (single or multi-agent)
- Agent configuration
- Model selection
- Expected cost/time

### 2.2 Task Characteristics Analysis

#### Dimension 1: Task Complexity

**Simple (Score: 1)**
- Single file modification
- Clear specification
- No dependencies
- Examples: Bug fix, typo correction, simple refactor

**Medium (Score: 2)**
- Multiple file modifications
- Some ambiguity in spec
- Limited dependencies
- Examples: Add parameter to function + update callers, simple feature

**Complex (Score: 3)**
- Cross-cutting changes
- Ambiguous requirements
- Many dependencies
- Examples: Architectural change, new feature with multiple concerns

**Scoring impact:**
- Simple → Prefer single agent
- Medium → Consider single agent with planning
- Complex → Consider multi-agent

#### Dimension 2: Domain Expertise Required

**Single Domain (Score: 1)**
- Only requires one type of expertise
- Examples: Pure code generation, pure testing, pure documentation

**Multiple Domains (Score: 2)**
- Requires 2 distinct expertise areas
- Examples: Code + tests, Implementation + security review

**Many Domains (Score: 3)**
- Requires 3+ distinct expertise areas
- Examples: Code + tests + security + performance + documentation

**Scoring impact:**
- Single domain → Single agent
- Multiple domains → Consider specialized multi-agent
- Many domains → Strongly favor multi-agent specialists

#### Dimension 3: Parallelization Potential

**Sequential Only (Score: 1)**
- Tasks must be done in order
- Strong dependencies between steps
- Examples: Refactor then update callers, Design then implement

**Partially Parallel (Score: 2)**
- Some tasks can be done concurrently
- Examples: Generate tests while writing code, Update multiple independent modules

**Fully Parallel (Score: 3)**
- Tasks are independent
- No dependencies
- Examples: Analyze multiple files, Generate documentation for multiple modules

**Scoring impact:**
- Sequential → Single agent (no parallelism benefit)
- Partially parallel → Consider parallel multi-agent
- Fully parallel → Strongly favor parallel multi-agent

#### Dimension 4: Quality Requirements

**Standard (Score: 1)**
- Normal quality checks
- Examples: Internal tools, prototypes

**High (Score: 2)**
- Enhanced verification needed
- Examples: Production code, API changes

**Critical (Score: 3)**
- Maximum verification required
- Examples: Security-critical, payment processing, core infrastructure

**Scoring impact:**
- Standard → Single agent sufficient
- High → Consider generator + reviewer pattern
- Critical → Strongly favor generator + multiple reviewers (security, performance, correctness)

#### Dimension 5: Historical Success Rate

**High Success (Score: 1)**
- Similar tasks succeeded with single agent
- Low error rate
- Examples: Repeated patterns, familiar domains

**Medium Success (Score: 2)**
- Mixed results with single agent
- Moderate error rate

**Low Success (Score: 3)**
- Single agent frequently fails
- High error rate
- Examples: Novel patterns, unfamiliar domains

**Scoring impact:**
- High success → Continue with single agent
- Medium success → Consider multi-agent
- Low success → Try different pattern (likely multi-agent)

### 2.3 Decision Algorithm

#### Scoring Formula

```python
def calculate_agent_strategy_score(task):
    """
    Returns score indicating multi-agent preference.
    Higher score = more likely to benefit from multi-agent.
    """
    complexity_score = analyze_complexity(task)  # 1-3
    domain_score = analyze_domains(task)  # 1-3
    parallel_score = analyze_parallelism(task)  # 1-3
    quality_score = analyze_quality_requirements(task)  # 1-3
    history_score = analyze_historical_success(task)  # 1-3
    
    # Weighted sum
    total_score = (
        complexity_score * 1.0 +
        domain_score * 1.5 +      # Domain expertise weighted higher
        parallel_score * 1.2 +
        quality_score * 1.3 +
        history_score * 0.8
    )
    
    return total_score
```

#### Decision Thresholds

```python
score = calculate_agent_strategy_score(task)

if score < 8.0:
    strategy = "single_agent"
    reasoning = "Task is simple enough for single agent execution"
    
elif score < 12.0:
    strategy = "single_agent_with_planning"
    reasoning = "Medium complexity - use planning phase"
    
elif domain_score >= 2 and quality_score >= 2:
    strategy = "generator_plus_reviewers"
    reasoning = "Multiple domains + high quality requirements"
    
elif parallel_score >= 2:
    strategy = "parallel_multi_agent"
    reasoning = "Tasks can be parallelized"
    
else:
    strategy = "sequential_multi_agent"
    reasoning = "Complex task requiring specialized agents"
```

### 2.4 Agent Pattern Templates

#### Pattern 1: Single Agent

**When to use:**
- Score < 8.0
- Simple, single-domain tasks
- Low coordination overhead

**Architecture:**
```
Agent
  ↓
Plan → Execute → Verify → Commit
```

**Model selection:**
- Fast model for simple tasks (quality-driven selection)
- Powerful model if history shows failures

**Example tasks:**
- Fix typo
- Add logging statement
- Update dependency version

#### Pattern 2: Single Agent with Planning

**When to use:**
- Score 8.0-12.0
- Medium complexity
- Single domain but multiple steps

**Architecture:**
```
Agent
  ↓
Plan → Review Plan → Execute → Verify → Commit
```

**Model selection:**
- Powerful model for planning
- Fast model for execution (if plan is clear)

**Example tasks:**
- Add new endpoint to API
- Refactor function with multiple callers
- Implement feature with tests

#### Pattern 3: Generator + Reviewer

**When to use:**
- High quality requirements (score >= 2)
- Multiple domains (score >= 2)
- Critique improves quality

**Architecture:**
```
Generator Agent → Code
    ↓
Reviewer Agent → Feedback
    ↓
Generator Agent → Improved Code
    ↓
Commit
```

**Model selection:**
- Fast model for generation (may use smaller model)
- Powerful model for review (catch errors)

**Specializations:**
- Security reviewer (for security-critical code)
- Performance reviewer (for performance-critical code)
- Correctness reviewer (for logic verification)

**Example tasks:**
- Implement authentication logic
- Add payment processing
- Optimize database queries

#### Pattern 4: Parallel Multi-Agent

**When to use:**
- High parallelization potential (score >= 2)
- Independent sub-tasks
- Time-sensitive

**Architecture:**
```
Coordinator Agent → Plan + Decompose
    ↓
[Agent A] [Agent B] [Agent C] (parallel execution)
    ↓
Coordinator Agent → Aggregate + Verify → Commit
```

**Model selection:**
- Powerful model for coordinator (planning)
- Fast models for workers (execution)

**Example tasks:**
- Generate tests for multiple files
- Analyze multiple modules for issues
- Update multiple independent components

#### Pattern 5: Sequential Multi-Agent (Specialist Handoff)

**When to use:**
- Multiple distinct domains (score >= 2)
- Sequential dependencies
- Specialization benefits exceed overhead

**Architecture:**
```
Planner Agent → Execution plan
    ↓
Implementation Agent → Code
    ↓
Test Agent → Tests
    ↓
Review Agent → Verification → Commit
```

**Model selection:**
- Match model to agent expertise
- Can use specialized fine-tuned models

**Example tasks:**
- Large feature with design → implementation → testing
- Migration requiring planning → execution → validation
- Complex refactor with impact analysis → changes → verification

#### Pattern 6: Hierarchical Multi-Agent

**When to use:**
- Very complex tasks (score >= 14)
- Many domains (score 3)
- Requires coordination of specialists

**Architecture:**
```
Manager Agent → Decompose + Delegate
    ↓
[Specialist A] [Specialist B] [Specialist C]
    ↓
Manager Agent → Integrate + Verify → Commit
```

**Model selection:**
- Powerful model for manager (coordination)
- Specialized models for specialists

**Example tasks:**
- Architectural changes affecting many components
- Full feature with frontend + backend + tests + docs
- Complex refactor with security + performance + correctness concerns

### 2.5 Decision Framework Implementation

#### Component: Task Analyzer

**Location:** `.opencode/task_analyzer.py`

**Responsibilities:**
1. Parse task description
2. Analyze codebase context
3. Calculate scores for each dimension
4. Select agent pattern
5. Configure execution strategy
6. Estimate cost and time

**Inputs:**
- Task description (from task queue)
- Codebase metadata (file count, language, complexity)
- Historical data (previous similar tasks)
- User preferences (speed vs quality, cost constraints)

**Outputs:**
- Execution strategy (pattern selection)
- Agent configuration (models, tools, roles)
- Estimated metrics (time, cost, success probability)
- Reasoning (why this strategy was chosen)

**Example output:**
```yaml
task_id: "TASK-123"
strategy: "generator_plus_reviewers"
reasoning: "High quality requirements (security-critical) + multiple domains (code + security)"
agents:
  - role: "generator"
    model: "gpt-4o"
    tools: ["code_edit", "test_run"]
  - role: "security_reviewer"
    model: "claude-sonnet-4.5"
    tools: ["security_scan", "code_analysis"]
estimated_time_minutes: 15
estimated_cost_usd: 0.45
success_probability: 0.85
```

#### Integration with Routing Brain

**Routing brain decides:**
- Which model for each agent
- When to use fast vs powerful models
- Cost vs performance trade-offs

**Task analyzer decides:**
- Single vs multi-agent
- Which agent pattern
- Agent roles and responsibilities

**They work together:**
```
Task → Task Analyzer → Agent pattern
    ↓
Agent pattern → Routing Brain → Model selection per agent
    ↓
Execution plan (pattern + models)
```

### 2.6 Learning and Adaptation

#### Feedback Loop

After each task:
1. **Record actual metrics:**
   - Time taken
   - Cost incurred
   - Success/failure
   - Error types
   - Quality metrics

2. **Compare to predictions:**
   - Was strategy optimal?
   - Were estimates accurate?
   - Would different pattern work better?

3. **Update decision model:**
   - Adjust scoring weights
   - Update thresholds
   - Learn task patterns
   - Improve future decisions

#### Learning System Integration

**From LEARNING_SYSTEM.md (existing spec):**
- Pattern recognition
- Historical success tracking
- Continuous improvement

**Enhanced with multi-agent data:**
- Pattern → Success rate (single vs multi)
- Domain → Best specialist configuration
- Quality → Optimal review strategy
- Parallelism → Speedup measurements

**Database schema addition:**
```sql
CREATE TABLE task_executions (
    task_id TEXT,
    strategy TEXT,  -- 'single_agent', 'generator_plus_reviewers', etc.
    model_config JSON,
    actual_time_minutes INTEGER,
    actual_cost_usd DECIMAL,
    success BOOLEAN,
    quality_score DECIMAL,
    error_types JSON,
    created_at TIMESTAMP
);
```

---

## Part 3: Integration Planning

### 3.1 Integration with Existing Specs

#### RELAY_ORCHESTRATION_SPEC.md
- **Keep:** Git as state, task queue, ralph.sh concept
- **Modify:** ralph.sh to support multi-agent orchestration
- **Add:** Session state management layer

#### ROUTING_BRAIN_PLAN.md
- **Keep:** Model selection logic, quality-driven cost-aware routing
- **Modify:** Per-agent routing (not just per-task)
- **Add:** Multi-agent cost modeling

#### QUALITY_VERIFICATION.md
- **Keep:** Multi-stage verification, pre/post commit
- **Modify:** Integrate with generator + reviewer pattern
- **Add:** Agent-specific quality checks

#### HITL_STRATEGY.md
- **Keep:** Human checkpoints, escalation paths
- **Modify:** Multi-agent coordination approval
- **Add:** Agent disagreement resolution

### 3.2 OpenCode Integration Points

**To be determined after OpenHands SDK deep dive:**
- How does OpenHands SDK integrate with existing systems?
- Can we use OpenHands SDK as agent execution layer?
- What are the extension points?
- How does it handle language-specific tooling (.NET, Go, Vue)?

### 3.3 Hardware Infrastructure & Execution Locations

**Integration with EXECUTIVE_SUMMARY_ESPACE.md decisions:**

#### Hardware Architecture Options

The system supports 4 hardware architecture options for espace deployment:

1. **Option 1: Pure Edge AI (3-8× DGX Spark, $9-24K)**
   - 100% on-prem, runs models up to 236B locally
   - Minimal commercial API usage (emergency only)
   - Best for: Maximum IP protection, predictable costs

2. **Option 2: Hybrid Edge + Cloud Burst (2-3× DGX Spark + cloud GPU rental, $6-9K + $100-300/mo)** ⭐ **RECOMMENDED**
   - 80-90% work on local edge AI (up to 70B)
   - Cloud GPU burst for 236B-671B models during autonomous jobs
   - Commercial APIs for targeted use (10-20%)
   - Best for: Balanced cost, bursty workload (4 devs), vendor independence

3. **Option 3: Tiered (No 671B) (2-3× DGX Spark, $6-9K)**
   - Local edge up to 236B
   - Commercial APIs for critical tasks (10-20%)
   - No cloud GPU burst (simpler setup)
   - Best for: Simplified operations, no cloud GPU management

4. **Option 4: Smart Routing (3× DGX Spark + advanced logic, $9K + $50-200/mo)**
   - Sophisticated routing between local/cloud/commercial
   - Optimizes for quality, latency, cost based on task
   - Requires more complex orchestration
   - Best for: Advanced users, optimal resource utilization

#### Execution Location Architecture

The routing brain determines execution location based on model size and task requirements:

- **local_edge:** Models up to 70B (or 236B with sufficient hardware)
  - 0.5B-7B: Interactive tasks (60-70% of work)
  - 7B-32B: Moderate tasks (20-25% of work)
  - 32B-70B: Complex tasks (8-12% of work)
  - 70B-236B: Critical reasoning (with sufficient hardware)

- **cloud_gpu:** Large models 70B-671B (burst to cloud GPU rental)
  - RunPod, Lambda Labs, Vast.ai
  - Cost: $1.79-5.58/hour depending on GPU (A100, H100, H200)
  - For autonomous jobs with latency tolerance (minutes OK)

- **commercial_api:** Claude, GPT-4, etc.
  - Limited, targeted use (10-20% realistic estimate)
  - General preference for local models (IP protection, vendor independence, cost)
  - Not artificial avoidance - valid option for critical work

#### Cost Model (3-Year Projection)

- **Option 2 (Hybrid, Recommended):** ~$110K over 3 years
  - $9K hardware (one-time)
  - ~$100-300/month cloud GPU + commercial API
- **Commercial-Only Comparison:** ~$128K over 3 years (18% more expensive)

#### Integration with Multi-Agent System

- **Single-agent tasks:** Prefer local_edge models (fast iteration)
- **Multi-agent coordination:** May require larger models (cloud_gpu or commercial_api)
- **Autonomous jobs:** Can use cloud GPU burst (latency tolerance)
- **Interactive debugging:** Require local_edge (low latency)

**Architecture Implications:**
- Routing brain must consider execution location in agent selection
- Task queue needs priority/latency metadata for execution location decisions
- Cost tracking must distinguish between local_edge (free), cloud_gpu (per hour), and commercial_api (per token)
- Health monitoring must track availability across all execution locations

---

## Next Steps

### Immediate Actions

1. ✅ **Create this revision plan** (DONE)

2. 🔄 **Deep dive into OpenHands SDK** (NEXT)
   - Architecture analysis
   - API surface examination
   - Extension points identification
   - Integration feasibility assessment
   - Suitability for OpenCode integration

3. ⏳ **Create decision framework implementation spec**
   - Detailed algorithm specification
   - Task analyzer component design
   - Integration with routing brain
   - Learning system enhancements

4. ⏳ **Design revised architecture**
   - Merge Ralph loop + multi-agent patterns
   - Specify all components
   - Define interfaces
   - Create implementation roadmap

5. ⏳ **Validate against requirements**
   - espace (.NET) scenarios
   - edify-lm (Go/Vue) scenarios
   - Cost goals ($110K over 3 years vs $128K commercial-only)
   - Quality verification requirements
   - Hardware architecture options (4 options validated)

### Documents to Create

1. **OPENHANDS_SDK_ANALYSIS.md** (Next)
   - Deep dive into OpenHands SDK
   - Suitability assessment
   - Integration recommendations

2. **DECISION_FRAMEWORK_SPEC.md**
   - Detailed decision algorithm
   - Task analyzer implementation
   - Pattern templates
   - Learning system integration

3. **HYBRID_ARCHITECTURE_SPEC.md** (Replaces RELAY_ORCHESTRATION_SPEC.md)
   - Complete architecture combining Ralph loop + multi-agent
   - All components specified
   - Integration points defined
   - Implementation roadmap

4. **OPENCODE_INTEGRATION_PLAN.md**
   - How to integrate with OpenCode
   - Language-specific tooling (.NET, Go, Vue)
   - IDE integration points
   - CLI interface design

---

## Success Criteria

This revision plan is successful if:

1. ✅ **Combines best of both worlds:**
   - Ralph loop's safety (git as state)
   - Multi-agent's power (specialization, parallelism)

2. ✅ **Clear decision framework:**
   - Automatic strategy selection
   - Justified by data and evidence
   - Adaptable via learning

3. ✅ **Practical and implementable:**
   - Not over-engineered
   - Can start simple, scale up
   - Proven patterns (OpenHands, Ralph loop)

4. ✅ **Meets original goals:**
   - 80% cost reduction via routing brain
   - High quality via verification
   - Production-ready for enterprise
   - Works with .NET, Go, Vue

5. ✅ **Integrates with OpenCode:**
   - Natural fit with OpenCode workflows
   - Leverages OpenCode capabilities
   - Enhances OpenCode user experience

---

## Risk Assessment

### Risk 1: Complexity
**Risk:** Architecture becomes too complex to implement/maintain

**Mitigation:**
- Start with simplest patterns (single agent)
- Add multi-agent incrementally
- Measure overhead vs benefits empirically
- Be willing to simplify if needed

### Risk 2: Coordination Overhead
**Risk:** Multi-agent coordination costs exceed benefits

**Mitigation:**
- Decision framework minimizes unnecessary multi-agent
- Measure token usage and latency
- Optimize coordination protocols
- Fall back to single agent if overhead too high

### Risk 3: Integration Challenges
**Risk:** OpenHands SDK or OpenCode integration proves difficult

**Mitigation:**
- Deep dive before committing (next step)
- Have alternate implementation plan (custom implementation)
- Modular design (can swap components)
- Start with minimal integration, expand gradually

### Risk 4: Learning Curve
**Risk:** System is hard to understand/debug/maintain

**Mitigation:**
- Clear documentation (decision rationale)
- Observability (why was this strategy chosen?)
- Human override (can force single or multi-agent)
- Start simple (default to single agent initially)

---

## Timeline Estimate

### Week 1-2: Planning & Analysis
- ✅ Create revision plan (DONE)
- 🔄 OpenHands SDK deep dive (IN PROGRESS)
- ⏳ Decision framework spec
- ⏳ Revised architecture design

### Week 3-4: Prototype
- ⏳ Simple single agent (Ralph loop foundation)
- ⏳ Task analyzer (decision framework)
- ⏳ Add generator + reviewer pattern
- ⏳ Measure overhead vs benefits

### Week 5-6: Multi-Agent Expansion
- ⏳ Add parallel multi-agent
- ⏳ Add sequential multi-agent
- ⏳ Coordination protocols
- ⏳ Learning system integration

### Week 7-8: Integration & Testing
- ⏳ OpenCode integration
- ⏳ Language-specific tooling (.NET, Go, Vue)
- ⏳ End-to-end testing
- ⏳ Performance optimization

### Week 9-10: Validation & Refinement
- ⏳ espace (.NET) scenarios
- ⏳ edify-lm (Go/Vue) scenarios
- ⏳ Cost and quality validation
- ⏳ Documentation and guides

**Total:** ~10 weeks to production-ready system

---

## Conclusion

This revision plan provides a clear path to combining:
- **Ralph loop's commit-based safety**
- **Multi-agent's specialization power**
- **Decision framework's intelligent routing**
- **OpenCode's enterprise integration**

The next critical step is the **OpenHands SDK deep dive** to determine:
- Can we leverage OpenHands as agent execution layer?
- Does it fit our architecture vision?
- What are the integration points?
- Is it suitable for OpenCode integration?

Once we understand OpenHands SDK, we can finalize the architecture design and begin implementation.
