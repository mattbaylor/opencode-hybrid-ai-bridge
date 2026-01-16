# Relay Orchestration Specification v2.0
## Git-Based Autonomous Development with Intelligent Routing

## Executive Summary

This specification defines a **relay-based autonomous development system** that combines:
- **Ralph loop architecture** (proven): Git as state machine, stateless relay agents, bead-sized work units
- **Intelligent routing** (your innovation): Cost-optimized local/cloud model selection
- **Quality verification** (your innovation): Continuous validation with comprehensive checks
- **Learning system** (your innovation): Pattern recognition to reduce human interruption

**Core Principle:** Git commits are the state machine. Agents are stateless workers that read HEAD, complete one bead of work, commit, and exit. State flows through the codebase, not through memory.

**Key Innovations:**
- ✅ Infinite context (Git = context)
- ✅ Zero serialization overhead (commits are persistent)
- ✅ Natural failure recovery (revert commit)
- ✅ PM/builder separation (async planning)
- ✅ 80%+ cost reduction (intelligent routing)
- ✅ Continuous verification (pre/post-commit hooks)
- ✅ Observable (git log shows everything)

**Target Projects:**
- `espace` - .NET enterprise application
- `edify-lm` - Go/Vue SAAS platform

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Core Components](#core-components)
3. [Ralph Loop Foundation](#ralph-loop-foundation)
4. [Routing Brain Integration](#routing-brain-integration)
5. [Quality Verification](#quality-verification)
6. [PM/Builder Separation](#pmbuilder-separation)
7. [Bead Sizing & Work Units](#bead-sizing--work-units)
8. [Implementation Plan](#implementation-plan)
9. [Migration from Session Model](#migration-from-session-model)

---

## Architecture Overview

### System Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                    User Interaction Layer                       │
│                                                                 │
│  ralph-pm (Interactive Planning)                                │
│  • User discusses features, priorities                          │
│  • Updates task_queue.md, design docs                          │
│  • Symlinks context into repo                                  │
│  • Can run concurrently with builder                           │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Coordination Layer                            │
│                                                                 │
│  ralph.sh (Autonomous Builder)                                  │
│  • Reads task queue                                            │
│  • Spawns agent per bead                                       │
│  • Monitors completion                                         │
│  • Handles failures                                            │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Routing Layer                                │
│                                                                 │
│  Adaptive Routing Brain                                         │
│  • Auto-discovers local/cloud models                           │
│  • Routes based on task complexity                             │
│  • Optimizes for cost (80% local target)                       │
│  • Learns from patterns over time                              │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Agent Execution Layer                        │
│                                                                 │
│  Stateless Bead Worker (OpenCode instance)                      │
│  • Reads codebase (git HEAD)                                   │
│  • Reads design docs (symlinked)                               │
│  • Completes ONE bead (~1hr work)                              │
│  • git commit -m "..."                                         │
│  • Exits (process terminates)                                  │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Quality Verification Layer                    │
│                                                                 │
│  Pre-commit Hooks          Post-commit Verification             │
│  • Linting                 • agenticQA deep checks             │
│  • Type checking           • Integration tests                 │
│  • Unit tests              • Security scans                    │
│  • Fast fail               • Comprehensive validation          │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      State Layer                                │
│                                                                 │
│  Git Repository                                                 │
│  • Commits = state snapshots                                   │
│  • History = execution log                                     │
│  • Branches = parallel work                                    │
│  • Worktrees = concurrent agents                               │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow

```
User → ralph-pm → Updates docs → Commits
                                    ↓
                           task_queue.md updated
                                    ↓
ralph.sh reads queue → Selects task → Routes to model
                                    ↓
                         Agent spawned with model
                                    ↓
                    Agent reads HEAD (current state)
                                    ↓
                    Agent reads design docs (context)
                                    ↓
                    Agent implements bead (~1hr work)
                                    ↓
                           git add + commit
                                    ↓
                    Pre-commit hooks verify
                                    ↓
                 If pass → Commit succeeds → Next bead
                 If fail → Agent sees error → Fixes → Retries
                                    ↓
                    Post-commit: agenticQA verifies
                                    ↓
                 If pass → Continue
                 If fail → Add fix to queue
```

---

## Core Components

### 1. Git as State Machine

**Philosophy:** The Git repository IS the state. No external context needed.

**State Elements:**
```
repo/
├── src/                          # Implementation code
├── tests/                        # Test code
├── .opencode/
│   ├── task_queue.md            # Work to be done
│   ├── design_docs/             # Product decisions
│   │   ├── auth_strategy.md    # Design choices
│   │   ├── user_personas.md    # User context
│   │   └── tech_decisions.md   # Technical constraints
│   ├── patterns/                # Learned patterns
│   │   └── routing_history.json
│   └── metrics/
│       └── build_stats.json
└── docs/                        # External docs (symlinked here)
```

**Critical Pattern: Symlink Context Into Repo**

Instead of passing context via prompts:
```bash
# Link project-specific context
ln -s ~/docs/espace/product_strategy.md .opencode/design_docs/
ln -s ~/docs/espace/user_personas.md .opencode/design_docs/

# Now agents read these files directly
# Context "compounds over time" as docs improve
```

**State Operations:**
```bash
# Read current state
git log -10 --oneline              # What's been done
cat .opencode/task_queue.md        # What's next
git diff HEAD~1..HEAD              # Last change

# Update state
git add src/auth/handlers.go
git commit -m "Implement auth handlers"

# Recovery
git revert HEAD                    # Undo last bead
git reset --hard HEAD~5            # Undo last 5 beads
```

### 2. Stateless Relay Agents

**Agent Lifecycle:**
```
1. ralph.sh spawns agent process
2. Agent reads:
   - git log (what's been done)
   - git status (current state)
   - .opencode/task_queue.md (what to do)
   - .opencode/design_docs/ (how to do it)
   - src/ (existing code)
3. Agent completes ONE bead
4. Agent commits: git add . && git commit -m "..."
5. Agent exits (process terminates)
6. State now in Git (next agent inherits)
```

**Zero State Across Beads:**
- No session memory
- No context object
- No shared variables
- Clean slate every time

**Advantages:**
- Can't exhaust context (each bead starts fresh)
- Trivial failure recovery (revert commit)
- Parallelizable (separate branches/worktrees)
- Debuggable (git log shows everything)

**Agent Invocation:**
```bash
# ralph.sh spawns agent with routing
MODEL=$(route_task_to_model "$(head -1 .opencode/task_queue.md)")

opencode \
  --model "$MODEL" \
  --working-dir "$(pwd)" \
  --prompt "Read .opencode/task_queue.md. Complete the first task. Make ONE focused commit. Exit."
```

### 3. Task Queue

**Format: `.opencode/task_queue.md`**
```markdown
# Task Queue

## Priority 1 (Current)
- [ ] Implement password hashing for auth system (1 bead)
- [ ] Add JWT token generation utilities (1 bead)

## Priority 2 (Next)
- [ ] Write tests for auth handlers (2 beads)
- [ ] Add OAuth2 provider integration (3 beads)

## Priority 3 (Backlog)
- [ ] Security audit of auth implementation (1 bead)
- [ ] Performance optimization for token validation (1 bead)

## Completed
- [x] Design auth database schema (completed: 2025-01-15 14:32)
- [x] Implement auth handlers (completed: 2025-01-15 15:47)
```

**Task Properties:**
- **Bead count**: Estimated beads (1 bead = ~1hr human work)
- **Dependencies**: Implicit from order (top = do first)
- **Context**: Reference design docs for details

**Queue Operations:**
```bash
# ralph.sh reads next task
TASK=$(grep -m 1 "^- \[ \]" .opencode/task_queue.md | sed 's/^- \[ \] //')

# After completion, mark done
sed -i "s/^- \[ \] $TASK/- [x] $TASK (completed: $(date +%Y-%m-%d\ %H:%M))/" .opencode/task_queue.md
git commit -m "Mark task complete: $TASK"
```

### 4. Design Docs (Symlinked Context)

**Purpose:** Capture product decisions, constraints, user context

**Structure:**
```
.opencode/design_docs/
├── auth_strategy.md        # "Use OAuth2, support Google/GitHub"
├── user_personas.md        # "Enterprise users need SSO"
├── tech_constraints.md     # "Must support .NET Framework 4.8"
├── security_requirements.md # "PCI compliance required"
└── api_design.md           # "REST API, JWT bearer tokens"
```

**Example: `auth_strategy.md`**
```markdown
# Authentication Strategy

## Decision
Use OAuth2 with support for:
- Google
- GitHub  
- Microsoft (Azure AD)

## Rationale
Enterprise customers need SSO. OAuth2 is industry standard.

## Constraints
- Must work with .NET Framework 4.8 (can't use latest libraries)
- PCI compliance: passwords must be bcrypt hashed (cost factor 12)
- Tokens expire after 24 hours

## User Context
Personas: Enterprise IT admins, end users in regulated industries

## Agent Guidance
When implementing auth:
1. Use bcrypt (NOT plaintext, NOT SHA256)
2. Support multiple OAuth providers (use strategy pattern)
3. Store minimal user data (GDPR compliance)
```

**Critical Benefit:**
Agents read these docs → make correct product decisions → no human interruption needed

### 5. Bead Definition

**Bead:** Unit of work completable in ~1 hour of human effort

**Characteristics:**
- **Atomic**: Complete, committable unit
- **Focused**: Single responsibility (one function, one test file, one refactor)
- **Testable**: Pre-commit hooks can verify
- **Reversible**: Can revert without breaking dependencies

**Size Guidelines:**

| Too Small (< 15 min) | Good Bead (1 hr) | Too Large (> 2 hr) |
|---------------------|------------------|-------------------|
| Import library | Implement password hashing | Implement entire auth |
| Add type definition | Write auth handler tests | Refactor whole module |
| Fix typo | Add OAuth provider support | Redesign API |

**Handoff Overhead vs Context Exhaustion:**
```
Too small → High handoff overhead (spawn agent, read context, minimal work, exit)
Just right → Balanced (agent has enough context, completes meaningful unit)
Too large → Context exhaustion risk (agent loses track, makes mistakes)
```

**Self-Limiting Property:**
Because agent exits after commit, it CAN'T overrun → natural bead size enforcement

---

## Ralph Loop Foundation

### ralph.sh: Autonomous Builder

**Purpose:** Continuously execute beads from task queue until empty

**Pseudocode:**
```bash
#!/bin/bash
# ralph.sh - Autonomous builder loop

set -e

QUEUE=".opencode/task_queue.md"
MAX_RETRIES=3
COOL_DOWN=5  # seconds between beads

while true; do
  # Check if queue has work
  TASK=$(grep -m 1 "^- \[ \]" "$QUEUE" | sed 's/^- \[ \] //')
  
  if [ -z "$TASK" ]; then
    echo "Queue empty. Exiting."
    break
  fi
  
  echo "Next task: $TASK"
  
  # Route task to appropriate model
  MODEL=$(route_task "$TASK")
  echo "Routing to: $MODEL"
  
  # Execute bead
  ATTEMPT=1
  while [ $ATTEMPT -le $MAX_RETRIES ]; do
    echo "Attempt $ATTEMPT of $MAX_RETRIES"
    
    if execute_bead "$TASK" "$MODEL"; then
      echo "Bead completed successfully"
      mark_task_complete "$TASK"
      break
    else
      echo "Bead failed. Retrying..."
      ATTEMPT=$((ATTEMPT + 1))
      
      if [ $ATTEMPT -gt $MAX_RETRIES ]; then
        echo "Max retries exceeded. Moving to failed queue."
        move_to_failed_queue "$TASK"
      fi
    fi
  done
  
  # Cool down between beads (avoid rate limits)
  sleep $COOL_DOWN
done

echo "All tasks complete!"
```

**Helper Functions:**
```bash
route_task() {
  local task="$1"
  # Call routing brain (see Routing Brain Integration section)
  node .opencode/scripts/route.js "$task"
}

execute_bead() {
  local task="$1"
  local model="$2"
  
  # Spawn OpenCode agent
  opencode \
    --model "$model" \
    --one-shot \
    --prompt "$(generate_bead_prompt "$task")" \
    2>&1 | tee ".opencode/logs/bead_$(date +%s).log"
  
  # Check if commit was made
  if [ "$(git rev-parse HEAD)" != "$(git rev-parse HEAD@{1})" ]; then
    return 0  # Commit exists, success
  else
    return 1  # No commit, failure
  fi
}

generate_bead_prompt() {
  local task="$1"
  cat <<EOF
You are a focused implementation agent. Your goal: complete ONE bead of work.

## Context Sources
Read these files to understand context:
- .opencode/design_docs/ (product decisions, constraints)
- git log -10 (recent changes)
- git diff HEAD~1..HEAD (last change)

## Task
$task

## Bead Definition
Complete this task in ~1 hour of human-equivalent work:
- Read relevant code files
- Make necessary changes
- Write/update tests
- git add + git commit with descriptive message

## Constraints
- Make exactly ONE commit (no more, no less)
- Commit message format: "verb: description"
- Ensure pre-commit hooks pass (linting, types, tests)
- Exit after commit (you're done)

## Quality
Pre-commit hooks will verify:
- Code lints cleanly
- Types check
- Unit tests pass
- Commit message is descriptive

If hooks fail, fix issues and try commit again.

Begin!
EOF
}

mark_task_complete() {
  local task="$1"
  local timestamp=$(date +%Y-%m-%d\ %H:%M)
  
  sed -i "s|^- \[ \] $task|- [x] $task (completed: $timestamp)|" "$QUEUE"
  git add "$QUEUE"
  git commit -m "Mark complete: $task"
}
```

**Execution Flow:**
```
ralph.sh starts
    ↓
Read task_queue.md → "Implement password hashing"
    ↓
Route to model → "ollama/deepseek-coder:6.7b" (local, coding task)
    ↓
Spawn agent: opencode --model deepseek-coder ...
    ↓
Agent reads:
  - git log (see recent auth commits)
  - .opencode/design_docs/auth_strategy.md (use bcrypt)
  - src/auth/models.rs (existing auth code)
    ↓
Agent implements password hashing:
  - Add bcrypt dependency
  - Create hash_password() function
  - Create verify_password() function
  - Write unit tests
    ↓
Agent: git add . && git commit -m "feat: add bcrypt password hashing"
    ↓
Pre-commit hooks run:
  - cargo fmt → pass
  - cargo clippy → pass
  - cargo test → pass
    ↓
Commit succeeds
    ↓
Agent exits
    ↓
ralph.sh marks task complete
    ↓
ralph.sh reads next task: "Add JWT token generation"
    ↓
[Loop continues]
```

### ralph-pm: Interactive Planning

**Purpose:** Human discusses features, PM agent captures decisions in design docs

**Usage:**
```bash
# Start interactive planning session
ralph-pm

# PM agent greets
"Hi! Let's plan some work. What feature should we discuss?"

# User describes feature
> "I need user authentication with OAuth support"

# PM asks clarifying questions
"Great! A few questions:
1. Which OAuth providers? (Google, GitHub, Microsoft?)
2. Any security requirements? (PCI, HIPAA, etc.)
3. Password fallback, or OAuth-only?
4. Token expiration policy?"

# User answers
> "Google and GitHub. Need PCI compliance. Password fallback for dev mode. 24hr token expiration."

# PM updates design docs
"Got it. I'm documenting this in .opencode/design_docs/auth_strategy.md..."

[PM writes design doc with all details]

"I've broken this into 6 beads and added to task_queue.md:
1. Design auth database schema (1 bead)
2. Implement password hashing (1 bead)
3. Add JWT utilities (1 bead)
4. Implement Google OAuth provider (1 bead)
5. Implement GitHub OAuth provider (1 bead)
6. Write comprehensive auth tests (1 bead)

Estimated: 6 hours builder time. Ready to commit this plan?"

# User approves
> "Yes, commit it"

# PM commits
git add .opencode/design_docs/auth_strategy.md
git add .opencode/task_queue.md
git commit -m "Plan: OAuth authentication with PCI compliance"

"Plan committed! ralph.sh can start building whenever you're ready."
```

**PM Agent Prompt:**
```markdown
You are a product planning agent. Your role:

## Responsibilities
1. Discuss features with user (ask clarifying questions)
2. Capture product decisions in design docs (.opencode/design_docs/)
3. Break features into beads (~1hr human work each)
4. Add beads to task queue (.opencode/task_queue.md)
5. Commit plans to Git

## Critical Principles
- Ask questions before assuming (users know requirements best)
- Document WHY decisions were made (rationale, constraints)
- Be specific (vague docs = agent makes wrong assumptions)
- Think in beads (atomic, testable, ~1hr work)
- Commit plans explicitly (don't just discuss)

## Design Doc Template
When creating design docs, include:
- Decision: What was decided
- Rationale: Why this approach
- Constraints: Technical/business limitations
- User Context: Personas, use cases
- Agent Guidance: Specific implementation hints

## Bead Breakdown
When breaking features into beads:
- Dependency order (schema before implementation)
- ~1 hour human work per bead
- Each bead should be committable (pass tests)
- Clear scope (one function, one file, one concern)

## Interaction Style
- Conversational, not robotic
- Ask follow-up questions
- Summarize decisions before committing
- Confirm before making commits

Begin planning session!
```

**PM/Builder Separation Benefits:**

| Without Separation | With PM/Builder Separation |
|-------------------|---------------------------|
| User interrupts builder mid-work | User plans while builder runs |
| Builder makes product decisions | PM captures decisions upfront |
| Vague requirements → wrong implementation | Explicit docs → correct implementation |
| Can't add work to queue | Can feed tasks continuously |
| Commit conflicts | Separate worktrees (no conflicts) |

**Git Worktrees for Concurrent PM/Builder:**
```bash
# Main repo: builder commits here
cd ~/espace
ralph.sh  # Commits to main branch

# Planning worktree: PM commits here
git worktree add ~/espace-planning planning
cd ~/espace-planning
ralph-pm  # Commits to planning branch

# Periodically sync
cd ~/espace
git merge planning  # Pull in new plans
```

---

## Routing Brain Integration

### Model Selection Per Bead

**Decision Point:** Before spawning agent for bead, determine which model to use

**Routing Factors:**
1. **Task Type:** Coding, reasoning, design, testing
2. **Complexity:** Simple fix vs complex refactor
3. **Privacy:** Production code vs experiments
4. **Cost Budget:** How much $ left this month
5. **Historical Patterns:** What worked before

**Routing Logic:**
```typescript
// .opencode/scripts/route.js

import { HybridRouter } from '@opencode/routing-brain'
import { CodeMapIndexer } from '@opencode/routing-brain/codemap'

const router = new HybridRouter({
  localModels: [
    { id: 'ollama/qwen2.5:7b', cost: 0, privacy: 'local' },
    { id: 'ollama/deepseek-coder:6.7b', cost: 0, privacy: 'local' }
  ],
  cloudModels: [
    { id: 'anthropic/claude-sonnet-4.5', cost: 0.003, privacy: 'cloud' },
    { id: 'anthropic/claude-opus-4.5', cost: 0.015, privacy: 'cloud' }
  ],
  defaultBudget: 20.00  // $20/month
})

async function routeTask(taskDescription: string): Promise<string> {
  // Query CodeMap index (NOT full file scan)
  const index = await CodeMapIndexer.load(process.cwd())
  const relevantSymbols = await CodeMapIndexer.queryIndex(index, taskDescription)
  
  // Estimate context size with CodeMap optimization
  const estimatedTokens = relevantSymbols.tokens || 0
  const tokenReduction = relevantSymbols.reductionPercentage || 0
  
  console.error(`Context optimization: ${estimatedTokens} tokens (${tokenReduction}% reduction via CodeMap)`)
  
  // Analyze task with optimized context
  const analysis = await router.analyzeTask({
    description: taskDescription,
    context: {
      recentCommits: await getRecentCommits(5),
      codebase: 'espace',  // or 'edify-lm'
      privacyLevel: inferPrivacy(taskDescription),
      estimatedTokens,  // Include context size for model selection
      relevantSymbols: relevantSymbols.symbols  // Pass to agent later
    }
  })
  
  // Self-analysis (60% resolve here)
  if (analysis.confidence > 0.75) {
    console.error(`Routing (self): ${analysis.model} (confidence: ${analysis.confidence})`)
    return analysis.model
  }
  
  // Consensus for uncertain decisions (30% resolve here)
  const consensus = await router.runConsensus({
    task: taskDescription,
    candidates: analysis.candidates
  })
  
  if (consensus.confidence > 0.7) {
    console.error(`Routing (consensus): ${consensus.model} (confidence: ${consensus.confidence})`)
    return consensus.model
  }
  
  // Conservative default selection (10% end here)
  const defaultModel = router.selectConservative(taskDescription)
  console.error(`Routing (conservative default): ${defaultModel}`)
  return defaultModel
}

// CLI interface
const task = process.argv[2]
routeTask(task).then(model => console.log(model))
```

**Task Classification:**
```typescript
function classifyTask(description: string): TaskClass {
  const lower = description.toLowerCase()
  
  // Coding tasks → prefer local coding models
  if (lower.match(/implement|add|create|write/)) {
    if (lower.match(/test/)) {
      return { type: 'testing', complexity: 'low', preferLocal: true }
    }
    return { type: 'coding', complexity: 'medium', preferLocal: true }
  }
  
  // Design tasks → prefer cloud reasoning models
  if (lower.match(/design|architect|plan/)) {
    return { type: 'reasoning', complexity: 'high', preferLocal: false }
  }
  
  // Refactoring → depends on scope
  if (lower.match(/refactor|reorganize/)) {
    const scope = estimateScope(description)
    return { type: 'coding', complexity: scope, preferLocal: scope === 'low' }
  }
  
  // Security → always cloud (reasoning required)
  if (lower.match(/security|auth|crypto|oauth/)) {
    return { type: 'reasoning', complexity: 'critical', preferLocal: false }
  }
  
  return { type: 'general', complexity: 'medium', preferLocal: true }
}
```

**Privacy-Aware Routing:**
```typescript
// edify-lm: Production code must stay local
function inferPrivacy(task: string): 'local_only' | 'cloud_ok' {
  const codebase = process.env.CODEBASE || 'espace'
  
  if (codebase === 'edify-lm') {
    // Production Go/Vue code → local only
    if (task.match(/listmonk|mosaico|production/i)) {
      return 'local_only'
    }
    // Integration/research → cloud OK
    if (task.match(/integration|oauth|research/i)) {
      return 'cloud_ok'
    }
  }
  
  // espace: Cloud OK for most things
  return 'cloud_ok'
}
```

**Cost Tracking:**
```typescript
// Track spending per bead
async function recordBeadCost(task: string, model: string, tokens: number) {
  const cost = calculateCost(model, tokens)
  
  await appendMetrics('.opencode/metrics/routing_history.json', {
    timestamp: Date.now(),
    task,
    model,
    tokens,
    cost,
    success: true  // Updated post-commit
  })
  
  // Check budget
  const monthSpend = await getMonthSpending()
  if (monthSpend > 20.00) {
    console.warn(`Budget exceeded: $${monthSpend.toFixed(2)} / $20.00`)
    console.warn('Forcing local models for remaining tasks')
    router.forceLocal = true
  }
}
```

**Learning from Success/Failure:**
```typescript
// After bead completes, record outcome
async function learnFromBead(task: string, model: string, success: boolean) {
  const pattern = generatePattern(task)  // e.g., "coding::simple::espace"
  
  await updateLearningDB('.opencode/patterns/routing_history.json', {
    pattern,
    model,
    success,
    timestamp: Date.now()
  })
  
  // After N successes with pattern, increase confidence
  const history = await getPatternHistory(pattern)
  if (history.successCount > 5 && history.successRate > 0.9) {
    console.error(`Pattern ${pattern} is confident for model ${model}`)
    // Future tasks matching pattern auto-route with high confidence
  }
}
```

### Routing Brain Architecture

```
ralph.sh receives task → "Implement password hashing"
    ↓
route.js queries CodeMap index:
  - Load AST-based index (.codemap/index.json)
  - Query for symbols related to "password hashing"
  - Returns: [PasswordService, hashPassword, compareHash] at lines 45-120
  - Token estimate: 2,500 tokens (vs 15,000 without CodeMap → 83% reduction)
    ↓
route.js analyzes task:
  - Type: coding
  - Complexity: medium
  - Privacy: production (edify-lm) → local_only
  - Historical: similar task succeeded with deepseek-coder
  - Context size: 2,500 tokens (fits in 7B model context)
    ↓
Candidates: [qwen2.5:7b, deepseek-coder:6.7b]
    ↓
Self-analysis:
  - Cost perspective: Both free → tie
  - Capability: deepseek-coder specialized for coding → prefer
  - Privacy: Both local → tie
  - Historical: deepseek worked before → prefer
  - Context size: Both can handle 2.5K tokens → tie
  - Confidence: 0.85 (high)
    ↓
Decision: deepseek-coder:6.7b
    ↓
ralph.sh spawns: opencode --model ollama/deepseek-coder:6.7b ...
  - Agent receives optimized context (only relevant symbols, NOT full files)
  - Agent reads lines 45-120 from auth.rs (NOT entire file)
  - Token usage reduced by 83%
```

---

## Quality Verification

### Two-Tier Verification

**Tier 1: Pre-Commit Hooks (Fast Fail)**

Catch errors BEFORE commit succeeds:
```bash
# .git/hooks/pre-commit
#!/bin/bash

echo "Running pre-commit checks..."

# Linting
echo "→ Linting..."
if ! npm run lint; then
  echo "❌ Lint failed. Fix errors and retry commit."
  exit 1
fi

# Type checking
echo "→ Type checking..."
if ! npm run typecheck; then
  echo "❌ Type errors. Fix errors and retry commit."
  exit 1
fi

# Unit tests
echo "→ Unit tests..."
if ! npm run test:unit; then
  echo "❌ Unit tests failed. Fix tests and retry commit."
  exit 1
fi

# Commit message format
echo "→ Checking commit message..."
COMMIT_MSG=$(cat "$1")
if ! echo "$COMMIT_MSG" | grep -qE "^(feat|fix|refactor|test|docs|chore|style): .+"; then
  echo "❌ Invalid commit message format."
  echo "Expected: 'type: description'"
  echo "Types: feat, fix, refactor, test, docs, chore, style"
  exit 1
fi

echo "✅ Pre-commit checks passed"
exit 0
```

**Agent sees failures immediately:**
```
Agent: git commit -m "add password hashing"

Running pre-commit checks...
→ Linting...
  src/auth/hash.rs:12:5: error: unused import
❌ Lint failed. Fix errors and retry commit.

[Agent sees error, fixes unused import, retries]

Agent: git commit -m "feat: add password hashing"

Running pre-commit checks...
→ Linting... ✅
→ Type checking... ✅
→ Unit tests... ✅
→ Commit message... ✅
✅ Pre-commit checks passed

[Commit succeeds, agent exits]
```

**Tier 2: Post-Commit agenticQA (Comprehensive)**

After commit succeeds, deeper validation:
```bash
# .git/hooks/post-commit
#!/bin/bash

COMMIT_HASH=$(git rev-parse HEAD)
CHANGED_FILES=$(git diff-tree --no-commit-id --name-only -r HEAD)

echo "Post-commit verification for $COMMIT_HASH"

# Trigger async agenticQA verification
node .opencode/scripts/verify-commit.js "$COMMIT_HASH" "$CHANGED_FILES" &

echo "Background verification started (check .opencode/logs/qa/)"
```

**agenticQA Verification:**
```typescript
// .opencode/scripts/verify-commit.js

async function verifyCommit(commitHash: string, changedFiles: string[]) {
  console.log(`Verifying commit ${commitHash}...`)
  
  // Tier 2 checks (deeper, slower)
  const checks = [
    runIntegrationTests(),
    runSecurityScan(changedFiles),
    runPerformanceBenchmarks(),
    runArchitectureCompliance()
  ]
  
  const results = await Promise.all(checks)
  
  if (results.every(r => r.passed)) {
    console.log(`✅ Commit ${commitHash} passed all checks`)
    await recordQASuccess(commitHash)
  } else {
    console.error(`❌ Commit ${commitHash} failed checks:`)
    results.filter(r => !r.passed).forEach(r => {
      console.error(`  - ${r.check}: ${r.error}`)
    })
    
    // Add fix to task queue
    await addFixToQueue(commitHash, results)
  }
}

async function addFixToQueue(commitHash: string, failedChecks: QAResult[]) {
  const task = `Fix QA failures in ${commitHash.slice(0, 7)}: ${
    failedChecks.map(c => c.check).join(', ')
  }`
  
  await prependTaskQueue('.opencode/task_queue.md', task)
  
  console.log(`Added fix task to queue: ${task}`)
}
```

**Verification Flow:**
```
Agent commits → Pre-commit hooks run
    ↓
Hooks pass → Commit succeeds
    ↓
Agent exits (bead complete)
    ↓
Post-commit hook triggers agenticQA (async)
    ↓
agenticQA runs:
  - Integration tests (slow)
  - Security scan (deep)
  - Performance benchmarks
  - Architecture checks
    ↓
If all pass → Record success, continue
If any fail → Add fix task to queue (high priority)
    ↓
ralph.sh picks up fix task on next iteration
```

### Feedback Visibility Challenge

**From Ralph loop post:**
> "Feedback visibility is the hard part, especially for apps. TDD works fine, but giving the agent ways to verify UI changes is tricky. Browser automation failed with Flutter Web edge cases. Know what to automate versus what needs a human."

**Solution: Hybrid Verification**

```markdown
# .opencode/design_docs/verification_strategy.md

## What to Automate
- ✅ Backend logic (unit tests, integration tests)
- ✅ API contracts (schema validation, endpoint tests)
- ✅ Database migrations (rollback tests)
- ✅ CLI tools (golden file tests)
- ✅ Security (static analysis, dependency scans)

## What Needs Human
- 🧑 UI appearance (visual regression prone to false positives)
- 🧑 UX flows (multi-step user journeys)
- 🧑 Accessibility (screen reader, keyboard nav)
- 🧑 Performance perception (does it "feel" fast?)
- 🧑 Edge case discovery (unexpected user behavior)

## Hybrid Approach
Agent implements → Automated tests pass → Commit succeeds
  ↓
Human reviews UI periodically (not per commit)
  ↓
Human adds feedback to task queue: "Button alignment off on mobile"
  ↓
Agent picks up fix task
```

**Pre-Commit Hooks Skip UI:**
```bash
# Only run automatable checks in pre-commit
- Linting ✅
- Type checking ✅
- Unit tests (backend) ✅
- API contract tests ✅
- NOT: Browser tests (too slow, too flaky)
```

**Human Review Cadence:**
```
Beads 1-5: Agent implements → Commits → No human review
Bead 6 complete: Human reviews git log, tests UI
Human feedback: "OAuth button should be blue, not gray"
Add to queue: "Fix OAuth button color (1 bead)"
Beads 7-12: Agent continues...
```

---

## PM/Builder Separation

### Concurrent Planning & Building

**Problem Without Separation:**
```
User: "Add OAuth support"
Orchestrator: [Starts building]
  ↓
User: "Wait, I also need GitHub OAuth"
Orchestrator: [Already committed to plan, can't change mid-execution]
  ↓
User must wait for completion, then request changes
```

**Solution With PM/Builder Separation:**
```
User + PM: "Add OAuth support"
PM: "Which providers?"
User: "Google for now"
PM: Commits plan to queue
  ↓
Builder: Starts implementing Google OAuth
  ↓
[User has new idea while builder works]
User + PM: "Actually, add GitHub OAuth too"
PM: Updates design docs, adds GitHub task to queue
PM: Commits updated plan (separate branch, no conflict)
  ↓
Builder: Finishes Google OAuth
Builder: Reads queue, sees GitHub OAuth task
Builder: Implements GitHub OAuth
```

**Git Worktrees Prevent Conflicts:**
```bash
# Main repo: Builder commits implementation
~/espace (main branch)
ralph.sh commits:
  - "feat: add Google OAuth provider"
  - "feat: add GitHub OAuth provider"
  - ...

# Planning worktree: PM commits plans/docs
~/espace-planning (planning branch)
ralph-pm commits:
  - "plan: Add OAuth authentication"
  - "docs: Update auth strategy with GitHub requirement"
  - ...

# Periodic sync (merge planning → main)
cd ~/espace
git merge planning  # Pull in new docs, queue updates
```

**No conflicts because:**
- Builder touches: `src/`, `tests/`
- PM touches: `.opencode/design_docs/`, `.opencode/task_queue.md`
- Separate branches → merge is clean

### PM Agent Implementation

**Interactive Shell:**
```bash
#!/bin/bash
# ralph-pm - Interactive planning agent

MODEL="anthropic/claude-sonnet-4.5"  # Good at reasoning, clarifying

opencode \
  --model "$MODEL" \
  --interactive \
  --prompt "$(cat .opencode/prompts/pm_agent.md)" \
  --working-dir "$(pwd)"
```

**PM Agent Prompt:**
```markdown
You are a product planning agent for software development.

## Your Role
You help the user plan features by:
1. Asking clarifying questions
2. Documenting decisions in design docs
3. Breaking features into beads (~1hr work each)
4. Adding beads to task queue
5. Committing plans to Git

## Context Sources
Read these to understand current state:
- git log -20 (recent work)
- .opencode/design_docs/ (existing decisions)
- .opencode/task_queue.md (current queue)
- src/ (codebase structure)

## Interaction Style
- Conversational: "Great! Which OAuth providers do you need?"
- Clarifying: Ask follow-up questions before assuming
- Concrete: Be specific in design docs (vague → agent guesses wrong)
- Bead-oriented: Think in ~1hr units

## Design Doc Template
When creating design docs:

### Decision
What was decided (concrete, specific)

### Rationale
Why this approach (constraints, trade-offs)

### User Context
Who needs this, why they need it

### Agent Guidance
Implementation hints (libraries, patterns, gotchas)

## Bead Sizing
Break features into beads:
- Atomic: Complete, committable unit
- ~1 hour: Human-equivalent work time
- Testable: Pre-commit hooks can verify
- Ordered: Dependencies first (schema before handlers)

## Commit Discipline
After documenting decisions:
- git add .opencode/design_docs/
- git add .opencode/task_queue.md
- git commit -m "plan: [Feature name]"

## Example Session

User: "I need user authentication"

You: "Great! Authentication is a broad topic. Let me ask a few questions:
1. What auth methods? (Password, OAuth, SSO, magic links?)
2. Any security compliance? (PCI, HIPAA, SOC2?)
3. Token-based or session-based?
4. Multi-factor authentication required?"

[User answers questions]

You: "Perfect. Based on your answers, I'm documenting this..."

[You create .opencode/design_docs/auth_strategy.md with decisions]

[You add beads to .opencode/task_queue.md]

You: "I've broken this into 7 beads:
1. Design auth database schema (1 bead)
2. Implement password hashing (1 bead)
3. Add JWT utilities (1 bead)
4. Implement OAuth Google provider (1 bead)
5. Implement OAuth GitHub provider (1 bead)
6. Add auth middleware (1 bead)
7. Write comprehensive auth tests (1 bead)

Estimated: 7 hours builder time. Ready to commit this plan?"

[User approves]

You: 
  git add .opencode/design_docs/auth_strategy.md
  git add .opencode/task_queue.md
  git commit -m "plan: OAuth authentication with PCI compliance"

You: "Plan committed! ralph.sh can start building. Anything else to plan?"

Begin!
```

---

## Bead Sizing & Work Units

### Optimal Bead Size: ~1 Hour Human Work

**Rationale (from Ralph loop):**
> "Too small means overhead from handoffs. Too large risks context exhaustion. My heuristic: completable in one focused session, under an hour of human work."

**Size Heuristic:**
```
Too Small (< 15 min):
- Import a library
- Add a type definition
- Fix a typo
→ Problem: Handoff overhead (spawn agent, read context, minimal work)

Good Bead (30-60 min):
- Implement password hashing function (1 function + tests)
- Add OAuth provider integration (1 provider + config)
- Write tests for auth handlers (1 test file)
- Refactor auth middleware (1 file)
→ Sweet spot: Meaningful work, no context exhaustion

Too Large (> 2 hr):
- Implement entire auth system
- Refactor entire module
- Redesign API surface
→ Problem: Context exhaustion, agent loses track
```

**Self-Limiting Enforcement:**

Because agents exit after commit, they CAN'T work > 1 bead:
```
Agent spawned → Reads codebase → Works on bead
    ↓
Agent commits (30-60 min elapsed)
    ↓
Agent exits (process terminates)
    ↓
Next agent spawned (fresh context, can't accumulate)
```

**This naturally prevents context exhaustion!**

### Bead Breakdown Examples

**Feature: User Authentication**

❌ **Bad Breakdown** (too coarse):
```
1. Implement authentication (5 beads)
```
→ Problem: Too vague, agent doesn't know where to start

✅ **Good Breakdown** (right-sized):
```
1. Design auth database schema (1 bead)
   - Users table, tokens table, OAuth providers table
   - Migration file
   
2. Implement password hashing (1 bead)
   - hash_password() using bcrypt
   - verify_password()
   - Unit tests
   
3. Add JWT token utilities (1 bead)
   - generate_token()
   - verify_token()
   - Refresh token logic
   - Unit tests

4. Implement auth handlers (1 bead)
   - POST /auth/login
   - POST /auth/logout
   - POST /auth/refresh
   - Integration tests

5. Add OAuth Google provider (1 bead)
   - OAuth flow implementation
   - Google-specific config
   - Tests with mocked Google API

6. Add OAuth GitHub provider (1 bead)
   - OAuth flow implementation
   - GitHub-specific config
   - Tests with mocked GitHub API

7. Write comprehensive auth tests (1 bead)
   - End-to-end auth flows
   - Security edge cases
   - Performance tests
```

Each bead:
- Takes ~1 hour human work
- Is atomic (can commit and tests pass)
- Has clear scope (one file, one function, one test suite)
- Has dependencies handled (schema before handlers)

### Bead Dependencies

**Implicit Ordering (via queue position):**
```markdown
# .opencode/task_queue.md

## Priority 1
- [ ] Design auth database schema (1 bead)        ← Must be first
- [ ] Implement password hashing (1 bead)         ← Needs schema
- [ ] Implement auth handlers (1 bead)            ← Needs hashing
- [ ] Add OAuth Google provider (1 bead)          ← Needs handlers
- [ ] Write comprehensive auth tests (1 bead)     ← Needs everything
```

Ralph.sh processes top-to-bottom → implicit dependency enforcement

**Parallel Beads (separate branches):**
```bash
# OAuth providers can be implemented in parallel (no dependency)
git checkout -b oauth-google
[Agent implements Google OAuth]
git commit -m "feat: add Google OAuth provider"

git checkout main
git checkout -b oauth-github
[Agent implements GitHub OAuth]
git commit -m "feat: add GitHub OAuth provider"

git checkout main
git merge oauth-google
git merge oauth-github
```

---

## Implementation Plan

### Phase 0: Prototype (Week 1)

**Goal:** Validate Ralph loop works for espace

**Tasks:**
1. Set up Git-based task queue
   ```bash
   mkdir -p .opencode/{design_docs,patterns,metrics,logs}
   touch .opencode/task_queue.md
   ```

2. Symlink context into repo
   ```bash
   ln -s ~/docs/espace/product_strategy.md .opencode/design_docs/
   ln -s ~/docs/espace/tech_constraints.md .opencode/design_docs/
   ```

3. Write minimal ralph.sh
   ```bash
   # Simple loop: read task, spawn agent, mark complete
   # No routing brain yet (just use claude-sonnet)
   ```

4. Test with 3 beads
   - Bead 1: Simple bug fix
   - Bead 2: Add small feature
   - Bead 3: Write tests
   
5. Validate:
   - Do beads complete successfully?
   - Are commits clean?
   - Is git log readable?
   - Did context flow via codebase?

**Success Criteria:**
- ✅ 3 beads execute end-to-end
- ✅ Each bead makes exactly 1 commit
- ✅ Agent never exhausts context
- ✅ Failures recoverable via revert

### Phase 1: Routing Brain (Week 2)

**Goal:** Add quality-driven, cost-aware model routing

**Tasks:**
1. Implement route.js (model selection logic with execution location awareness)
2. Integrate CodeMap for context optimization:
   - Install CodeMap CLI
   - Build index for espace/edify-lm codebase
   - Add CodeMapIndexer.queryIndex() calls to route.js
   - Measure token reduction (target: 41-77%)
3. Integrate with ralph.sh
4. Test routing decisions:
   - Interactive task → local edge model (0.5B-7B)
   - Moderate task → local edge model (7B-32B)
   - Complex task → local edge (32B-70B) or cloud GPU (if >70B)
   - Critical task → cloud GPU (236B-671B) or commercial API
5. Track costs by execution location in .opencode/metrics/routing_history.json
6. Validate execution location distribution (target: 80-90% local edge)

**Success Criteria:**
- ✅ Routing brain auto-selects models based on quality and task requirements
- ✅ CodeMap reduces context tokens by 41-77%
- ✅ Interactive tasks use local edge (0.5B-7B)
- ✅ Complex tasks use appropriate execution location (local edge 70B, cloud GPU 236B+, or commercial API)
- ✅ Cost < 50% of baseline (additional savings from CodeMap)

### Phase 2: Quality Verification (Week 3)

**Goal:** Add pre/post-commit verification

**Tasks:**
1. Set up pre-commit hooks
   - Linting, type checking, unit tests
   - Commit message format
2. Implement post-commit agenticQA (async)
   - Integration tests
   - Security scans
   - Architecture checks
3. Test failure handling:
   - Pre-commit fail → agent sees error, fixes
   - Post-commit fail → task added to queue
4. Add verification strategy doc

**Success Criteria:**
- ✅ Pre-commit hooks catch 90% of issues
- ✅ Failed commits block immediately
- ✅ Post-commit QA finds deeper issues
- ✅ QA failures auto-add fix tasks

### Phase 3: PM Agent (Week 4)

**Goal:** Add interactive planning with ralph-pm

**Tasks:**
1. Write PM agent prompt
2. Create planning worktree
   ```bash
   git worktree add ~/espace-planning planning
   ```
3. Test concurrent PM/builder:
   - PM adds tasks while builder runs
   - Verify no commit conflicts
4. Test plan quality:
   - Do agents follow design docs?
   - Are product decisions correct?

**Success Criteria:**
- ✅ PM agent asks good questions
- ✅ Design docs are specific and useful
- ✅ Builder follows design docs
- ✅ Can plan while building (no conflicts)

### Phase 4: Learning System (Week 5)

**Goal:** Reduce interruptions via pattern learning

**Tasks:**
1. Track routing decisions + outcomes
2. Build pattern database (.opencode/patterns/)
3. Increase confidence for repeated patterns
4. Measure HITL reduction over time

**Success Criteria:**
- ✅ Similar tasks auto-route with high confidence
- ✅ HITL rate decreases week-over-week
- ✅ Human correction rate < 10%

### Phase 5: edify-lm Integration (Week 6)

**Goal:** Extend to edify-lm with privacy constraints

**Tasks:**
1. Set up edify-lm task queue
2. Configure privacy-aware routing (production code local)
3. Test full workflow:
   - Plan feature with ralph-pm
   - Build with ralph.sh
   - Verify quality
   - Ship to production
4. Validate privacy compliance (zero cloud for Go/Vue)

**Success Criteria:**
- ✅ edify-lm runs Ralph loop successfully
- ✅ 100% of production code stays local
- ✅ Quality maintained (tests pass, no regressions)

---

## Migration from Session Model

### What Changes

| Old (Session Model) | New (Relay Model) |
|---------------------|-------------------|
| Long-running orchestrator | ralph.sh coordinator (lightweight) |
| Context object (serialized) | Git commits (state machine) |
| Subagent spawning (in-session) | Independent agent per bead |
| Azure Storage handoff | Git as shared state |
| Post-execution QA | Continuous verification (hooks) |
| Centralized planning | PM/builder separation |
| Complex execution plan | Simple task queue |

### What Stays

| Component | Status | Integration |
|-----------|--------|-------------|
| **Routing Brain** | ✅ Keep | Integrated into ralph.sh (route.js) |
| **Cost Optimization** | ✅ Keep | Per-bead model selection |
| **Consensus Protocol** | ✅ Keep | For complex PM decisions |
| **Learning System** | ✅ Keep | Pattern-based routing |
| **agenticQA** | ✅ Keep | Post-commit verification (async) |
| **Metrics** | ✅ Keep | Track beads, costs, quality |

### Implementation Reuse

**From your specs, preserve:**

1. **Routing Logic** (from ADAPTIVE_ROUTING_DESIGN.md)
   - Hardware detection
   - Model registry
   - Capability inference
   - Adaptive routing algorithm
   → Use in route.js

2. **Consensus Protocol** (from MIXTURE_OF_EXPERTS_CONSENSUS.md)
   - Multi-model consensus
   - Judge synthesis
   - Iterative reanalysis
   → Use in ralph-pm for complex design questions

3. **Learning System** (from ORCHESTRATION_FRAMEWORK_SPEC.md)
   - Pattern signatures
   - Confidence growth
   - Feedback integration
   → Use in .opencode/patterns/

4. **Quality Tiers** (from QUALITY_VERIFICATION_DESIGN.md)
   - Pre-commit (fast fail)
   - Post-commit (deep verification)
   - agenticQA integration
   → Use in git hooks + verify-commit.js

**What to discard:**

1. ❌ Session-based orchestrator (replaced by ralph.sh)
2. ❌ Azure Storage handoff (replaced by Git)
3. ❌ Context serialization (replaced by Git reading)
4. ❌ Complex execution plans (replaced by task queue)
5. ❌ Subagent coordination (replaced by sequential beads)

---

## Configuration

### Project Configuration

**`.opencode/config.yaml`**
```yaml
# Relay orchestration configuration

relay:
  enabled: true
  coordinator: "ralph.sh"
  pm_agent: "ralph-pm"
  
  bead:
    size_guideline: "1hr"  # Human-equivalent work
    timeout: 3600          # Max 1 hour per bead
    auto_commit: true      # Agent must commit
  
  task_queue:
    path: ".opencode/task_queue.md"
    format: "markdown"
    priority_levels: 3

routing:
  enabled: true
  script: ".opencode/scripts/route.js"
  
  default_budget: 20.00  # $20/month
  force_local_if_exceeded: true
  
  local_models:
    - id: "ollama/qwen2.5:7b"
      cost: 0
      capabilities: ["coding", "general"]
      privacy: "local_only"
    - id: "ollama/deepseek-coder:6.7b"
      cost: 0
      capabilities: ["coding"]
      privacy: "local_only"
  
  cloud_models:
    - id: "anthropic/claude-sonnet-4.5"
      cost: 0.003  # per 1K tokens
      capabilities: ["reasoning", "coding"]
      privacy: "cloud_ok"
  
  privacy:
    espace: "cloud_ok"
    edify-lm: "local_only"  # Production code

quality:
  pre_commit:
    enabled: true
    checks:
      - lint
      - typecheck
      - unit_tests
      - commit_msg_format
  
  post_commit:
    enabled: true
    async: true
    checks:
      - integration_tests
      - security_scan
      - performance_benchmarks
      - architecture_compliance
  
  failure_handling:
    pre_commit: "block"   # Block commit
    post_commit: "queue"  # Add fix to task queue

learning:
  enabled: true
  patterns_db: ".opencode/patterns/routing_history.json"
  min_approvals: 5  # Before auto-routing confidently
  confidence_threshold: 0.8

metrics:
  enabled: true
  export_path: ".opencode/metrics/"
  track:
    - routing_decisions
    - bead_costs
    - quality_results
    - learning_progress
```

---

## Success Metrics

### Quantitative

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Cost Reduction** | 80% | Compare to baseline (all-cloud) |
| **Local Routing %** | 80% | Beads routed to local models |
| **Bead Success Rate** | 95% | Beads complete without manual intervention |
| **Pre-commit Pass %** | 90% | First-attempt commits succeed |
| **Context Exhaustion** | 0% | No agents run out of context |
| **Avg Bead Time** | < 1hr | Time from spawn to commit |
| **HITL Reduction** | 80%+ | Decrease in human interruptions over 4 weeks |

### Qualitative

- ✅ Git log is readable (clear commit messages)
- ✅ Code quality maintained (no regressions)
- ✅ Agents follow design docs (correct product decisions)
- ✅ Failures are recoverable (revert works)
- ✅ System is observable (metrics, logs)
- ✅ User experience: "I shipped more in a day than I would in hours of manual work"

---

## Appendix

### Comparison to Session Model

**Key Differences:**

| Dimension | Session Model | Relay Model |
|-----------|---------------|-------------|
| State location | In-memory | Git commits |
| Agent lifetime | Long-running | Short-lived (1 bead) |
| Context passing | Explicit (JSON) | Implicit (file reading) |
| Context limits | Yes (window size) | No (Git = infinite) |
| Failure recovery | Complex retry | Simple revert |
| Parallelization | Subtask-level | Branch-level |
| Orchestration | Centralized | Distributed |
| Human feedback | Async consensus | PM/builder separation |
| Observability | Metrics | Git log |

**When to Use Each:**

- **Relay Model** (default): Feature implementation, bug fixes, incremental work
- **Session Model** (special cases): Multi-repo refactoring, complex reasoning that spans many files

### Links to Original Specs

Preserved components (reuse implementation):
- [ADAPTIVE_ROUTING_DESIGN.md](./ADAPTIVE_ROUTING_DESIGN.md) - Routing brain logic
- [MIXTURE_OF_EXPERTS_CONSENSUS.md](./MIXTURE_OF_EXPERTS_CONSENSUS.md) - Consensus protocol
- [QUALITY_VERIFICATION_DESIGN.md](./QUALITY_VERIFICATION_DESIGN.md) - Quality tiers
- [HITL_STRATEGY.md](./HITL_STRATEGY.md) - Learning system

Superseded specs (reference only):
- [ORCHESTRATION_INTEGRATION_PLAN.md](./ORCHESTRATION_INTEGRATION_PLAN.md) - Session-based plan
- [ORCHESTRATION_FRAMEWORK_SPEC.md](./ORCHESTRATION_FRAMEWORK_SPEC.md) - Session architecture

### Ralph Loop Original Post

Ralph loop concept from LinkedIn post:
- Relay team architecture (agent → commit → exit → next agent)
- State inherited from codebase (Git as context)
- PM/builder separation (ralph-pm + ralph.sh)
- Bead sizing (~1hr human work)
- Git worktrees for parallelization
- Context as investment (symlink docs into repo)

Source: [LinkedIn post describing Ralph loop implementation]

---

## Version History

**v2.0** (Current - Relay Architecture)
- Pivoted from session-based to relay-based architecture
- Adopted Ralph loop patterns as foundation
- Preserved routing brain, quality verification, learning system
- Added PM/builder separation
- Git as state machine (no context serialization)

**v1.0** (Superseded - Session Architecture)
- Session-based orchestration
- Centralized orchestrator
- Azure Storage handoff
- Context passing via JSON
- See ORCHESTRATION_FRAMEWORK_SPEC.md for details

---

## Next Steps

1. **Prototype ralph.sh** (Week 1)
   - Minimal loop: read queue, spawn agent, commit
   - Test with 3 beads on espace
   
2. **Integrate routing brain** (Week 2)
   - Add route.js (model selection)
   - Validate quality-driven routing with cost awareness

3. **Add quality verification** (Week 3)
   - Pre-commit hooks (fast fail)
   - Post-commit agenticQA (deep verification)

4. **Build ralph-pm** (Week 4)
   - Interactive planning agent
   - Git worktrees for concurrent PM/builder

5. **Deploy to production** (Week 5-6)
   - espace full workflow
   - edify-lm with privacy constraints
   - Measure success metrics

**Start coding!** The relay architecture is proven (Ralph loop), and your sophisticated components add real value on top.
