# Mixture of Experts: Multi-Model Consensus Architecture

## Concept

When a routing decision is critical and multiple models have relevant expertise, use **collaborative analysis** where:
1. Multiple specialized models analyze the task from their perspectives
2. A premium "judge" model synthesizes analyses and makes final decision
3. Judge can reframe/refine the question and request re-analysis if needed

**Key insight:** For high-stakes decisions, the routing brain orchestrates a **deliberative process** rather than a single-shot decision.

---

## When to Use Multi-Model Consensus

### Trigger Conditions

```typescript
function shouldUseMultiModelConsensus(
  decision: RouterDecision,
  context: Context
): boolean {
  return (
    // High stakes
    (context.riskLevel === "critical" || context.riskLevel === "high")
    
    // Multiple viable models with different strengths
    && decision.viableCandidates.length >= 3
    
    // Uncertain single-model decision
    && decision.confidence < 0.7
    
    // Budget allows (premium model will be used as judge)
    && context.budget.remaining > CONSENSUS_COST_THRESHOLD
    
    // Not time-critical (consensus takes time)
    && context.latencyConstraint !== "fast"
  )
}
```

**Use cases:**
- Security-critical code review
- Architecture decisions
- Complex bug diagnosis  
- High-value production code generation
- Novel problem types (no historical patterns)

**Don't use for:**
- Routine CRUD operations
- Simple test generation
- Documentation tasks
- Time-sensitive builds
- Budget-constrained scenarios

---

## Three-Phase Consensus Protocol

### Phase 1: Parallel Expert Analysis

```typescript
interface ExpertAnalysis {
  model: Model
  perspective: string  // What this model is good at
  recommendation: string
  reasoning: string
  confidence: number
  concerns: string[]
  alternatives: string[]
}

async function gatherExpertAnalyses(
  task: string,
  context: Context,
  candidates: Model[]
): Promise<ExpertAnalysis[]> {
  // Identify what each model is expert in
  const expertPerspectives = candidates.map(model => ({
    model,
    perspective: identifyExpertise(model),
    prompt: framePromptForExpertise(task, model)
  }))
  
  // Gather analyses in parallel
  const analyses = await Promise.all(
    expertPerspectives.map(async ({ model, perspective, prompt }) => {
      const response = await model.analyze(prompt)
      
      return {
        model,
        perspective,
        recommendation: extractRecommendation(response),
        reasoning: extractReasoning(response),
        confidence: estimateConfidence(response),
        concerns: extractConcerns(response),
        alternatives: extractAlternatives(response)
      }
    })
  )
  
  return analyses
}

function identifyExpertise(model: Model): string {
  // What is this model particularly good at?
  const strengths = model.capabilities
  
  if (strengths.includes("security")) return "security-analysis"
  if (strengths.includes("performance")) return "performance-optimization"
  if (strengths.includes("reasoning")) return "architectural-reasoning"
  if (strengths.includes("coding")) return "implementation-quality"
  
  return "general-analysis"
}

function framePromptForExpertise(task: string, model: Model): string {
  const expertise = identifyExpertise(model)
  
  return `You are an expert in ${expertise}. 
  
Task: ${task}

Analyze this task from your area of expertise. Focus on:
- What makes this task ${expertise}-relevant?
- What are the key considerations from your perspective?
- What approach would you recommend?
- What concerns or risks do you see?
- What's your confidence level (0-1)?

Provide structured analysis.`
}
```

**Example - Security-Critical Auth Task:**

```typescript
// Three expert models analyze in parallel

// Expert 1: qwen2.5:7b (coding specialist)
{
  model: "ollama/qwen2.5:7b",
  perspective: "implementation-quality",
  recommendation: "I can implement the JWT token generation and password hashing",
  reasoning: "Standard crypto libraries (bcrypt, jsonwebtoken) have well-known patterns",
  confidence: 0.75,
  concerns: [
    "I'm not as strong on security edge cases",
    "May miss subtle timing attack vulnerabilities"
  ],
  alternatives: ["Use established auth library like Passport.js"]
}

// Expert 2: deepseek-coder:6.7b (code generation specialist)
{
  model: "ollama/deepseek-coder:6.7b", 
  perspective: "code-generation",
  recommendation: "Generate boilerplate with comprehensive error handling",
  reasoning: "Auth code follows predictable patterns, I excel at pattern replication",
  confidence: 0.8,
  concerns: [
    "Security reasoning isn't my strength",
    "Need clear requirements for token expiry strategy"
  ],
  alternatives: ["Start with library wrapper, custom logic only where needed"]
}

// Expert 3: claude-sonnet (reasoning specialist)
{
  model: "github-copilot/claude-sonnet-4.5",
  perspective: "security-analysis",
  recommendation: "Use established library, add custom session management layer",
  reasoning: "Auth is security-critical. Custom crypto is dangerous. Libraries are audited.",
  confidence: 0.9,
  concerns: [
    "Rolling your own crypto is security anti-pattern",
    "Need to consider: session hijacking, CSRF, timing attacks, rainbow tables",
    "Token storage (localStorage vs httpOnly cookies) is critical decision"
  ],
  alternatives: [
    "Full OAuth 2.0 with external provider",
    "Passwordless magic links"
  ]
}
```

### Phase 2: Judge Synthesis

```typescript
interface ConsensusSynthesis {
  finalDecision: string
  synthesisReasoning: string
  confidence: number
  expertAgreements: string[]
  expertDisagreements: string[]
  needsReanalysis: boolean
  reanalysisQuestions?: string[]
}

async function synthesizeConsensus(
  task: string,
  context: Context,
  expertAnalyses: ExpertAnalysis[]
): Promise<ConsensusSynthesis> {
  const judgeModel = selectJudgeModel(context)
  
  const synthesisPrompt = `You are a senior technical architect synthesizing expert analyses.

Original Task: ${task}

Expert Analyses:
${expertAnalyses.map((a, i) => `
Expert ${i+1} (${a.model.id} - ${a.perspective}):
  Recommendation: ${a.recommendation}
  Reasoning: ${a.reasoning}
  Confidence: ${a.confidence}
  Concerns: ${a.concerns.join(", ")}
`).join("\n")}

Your role:
1. Identify where experts agree and disagree
2. Weigh each expert's input by their domain relevance
3. Make a final recommendation that considers all perspectives
4. Identify if any expert's concerns are critical
5. Determine if we need to ask experts for more analysis

Provide:
- Final decision
- Synthesis reasoning (why this decision considering all inputs)
- Overall confidence
- Key agreements among experts
- Key disagreements and how you resolved them
- Whether re-analysis is needed (and what questions to ask)
`

  const synthesis = await judgeModel.analyze(synthesisPrompt)
  
  return parseSynthesis(synthesis)
}

function selectJudgeModel(context: Context): Model {
  // Judge should be the highest-reasoning model available
  return findModel({
    capabilities: ["reasoning"],
    sortBy: "reasoning_capability",
    order: "desc",
    allowCloud: context.constraints.privacy !== "local_only"
  })
  
  // Typically: claude-opus, claude-sonnet, or gpt-4
  // NOT a coding specialist - need broad reasoning
}
```

**Example Synthesis:**

```typescript
{
  finalDecision: "Use Passport.js library with custom session management",
  
  synthesisReasoning: `
    All three experts agree that authentication is security-critical.
    
    The security expert (claude-sonnet) strongly warns against custom crypto,
    citing timing attacks and security audit concerns. This is their domain
    of expertise, and their high confidence (0.9) carries significant weight.
    
    The coding experts (qwen, deepseek) are confident they CAN implement it,
    but both acknowledge security reasoning isn't their strength.
    
    Synthesis: Defer to security expert on security-critical decisions.
    Use Passport.js (established, audited library) as recommended by multiple
    experts' "alternatives" suggestions. Custom code only for session management
    layer, which is lower risk.
    
    This balances:
    - Security (use audited library)
    - Local capability (custom session layer can be done by qwen/deepseek)
    - Cost (library integration is simpler, less cloud time needed)
  `,
  
  confidence: 0.88,
  
  expertAgreements: [
    "Authentication is security-critical",
    "Standard patterns exist for this",
    "Libraries are safer than custom crypto"
  ],
  
  expertDisagreements: [
    "Confidence levels varied (0.75, 0.8, 0.9)",
    "Coding experts think they can do it, security expert says don't"
  ],
  
  needsReanalysis: false
}
```

### Phase 3: Iterative Reanalysis (If Needed)

```typescript
interface ReanalysisRequest {
  targetExperts: Model[]
  refinedQuestions: string[]
  context: string  // What we learned from first round
}

async function conductReanalysis(
  task: string,
  initialAnalyses: ExpertAnalysis[],
  synthesis: ConsensusSynthesis,
  reanalysisRequest: ReanalysisRequest
): Promise<ExpertAnalysis[]> {
  const refinedAnalyses = await Promise.all(
    reanalysisRequest.targetExperts.map(async (model) => {
      const originalAnalysis = initialAnalyses.find(a => a.model.id === model.id)
      
      const refinedPrompt = `You previously analyzed this task from the ${originalAnalysis.perspective} perspective.

Original Task: ${task}

Your Previous Analysis:
${JSON.stringify(originalAnalysis, null, 2)}

Other Experts' Concerns:
${synthesis.expertDisagreements.join("\n")}

Synthesis Judge's Questions for You:
${reanalysisRequest.refinedQuestions.join("\n")}

Given this additional context, please refine your analysis:
1. Address the specific questions above
2. Reconsider your recommendation if needed
3. Update your confidence level
4. Identify any concerns you missed initially
`

      const refinedResponse = await model.analyze(refinedPrompt)
      
      return {
        ...originalAnalysis,
        recommendation: extractRecommendation(refinedResponse),
        reasoning: extractReasoning(refinedResponse),
        confidence: estimateConfidence(refinedResponse),
        concerns: extractConcerns(refinedResponse),
        isRefinedAnalysis: true
      }
    })
  )
  
  return refinedAnalyses
}
```

**Example Reanalysis Scenario:**

```typescript
// Initial synthesis reveals uncertainty about session storage approach

synthesisResult = {
  finalDecision: "Inconclusive - need more analysis on session storage",
  needsReanalysis: true,
  reanalysisQuestions: [
    "What are the security implications of localStorage vs httpOnly cookies?",
    "What's the performance impact of server-side session storage?",
    "How does choice affect mobile app integration?"
  ]
}

// Judge requests reanalysis from security expert
reanalysisRequest = {
  targetExperts: [claude-sonnet],
  refinedQuestions: [
    "Given the mobile app requirement mentioned, would JWT in localStorage be acceptable?",
    "What specific mitigations would make localStorage-based sessions safer?",
    "Is there a hybrid approach (httpOnly cookies for web, JWT for mobile)?"
  ],
  context: "Other experts can implement any approach, but security choice is critical"
}

// Security expert provides refined analysis
refinedAnalysis = {
  model: "claude-sonnet-4.5",
  recommendation: "Hybrid approach: httpOnly cookies for web, short-lived JWT for mobile",
  reasoning: `With mobile requirement clarified, pure httpOnly cookies won't work.
  
  Recommendation:
  - Web: httpOnly cookies (XSS protection)
  - Mobile: JWT with short expiry (15 min) + refresh tokens
  - Refresh tokens in secure storage only
  - Both approaches use same server-side session validation
  
  This gives XSS protection for web while supporting mobile.`,
  confidence: 0.92,  // Higher confidence with refined context
  concerns: [
    "Requires more complex server logic to support both",
    "Mobile team must use secure storage (not just localStorage)"
  ]
}

// Judge re-synthesizes with refined analysis
finalSynthesis = {
  finalDecision: "Hybrid auth: httpOnly cookies (web) + short-lived JWT (mobile)",
  confidence: 0.90,
  synthesisReasoning: "Refined analysis resolved the uncertainty..."
}
```

---

## Cost-Benefit Analysis

### When Consensus is Worth It

```typescript
function calculateConsensusValue(
  decision: RouterDecision,
  context: Context
): { worthIt: boolean, reasoning: string } {
  // Estimate consensus cost
  const numExperts = 3
  const expertCost = estimateModelCost(context.task, "local")  // ~$0 for local
  const judgeCost = estimateModelCost(context.task, "claude-sonnet")  // ~$0.05
  const totalCost = (numExperts * expertCost) + judgeCost  // ~$0.05
  
  // Estimate time cost
  const parallelTime = Math.max(...experts.map(e => estimateLatency(e)))  // ~30s
  const judgeTime = estimateLatency(judgeModel)  // ~20s
  const totalTime = parallelTime + judgeTime  // ~50s
  
  // Estimate value
  const taskValue = estimateTaskValue(context)
  const errorCost = estimateErrorCost(context)
  
  // Is consensus worth it?
  const worthIt = (
    // High-value task
    (taskValue > 10 * totalCost)
    
    // High error cost
    || (errorCost > 100 * totalCost)
    
    // Security/safety critical
    || context.riskLevel === "critical"
  ) && (
    // Time is acceptable
    totalTime < context.maxAcceptableLatency
  )
  
  return {
    worthIt,
    reasoning: worthIt 
      ? `Consensus cost ($${totalCost}, ${totalTime}s) is justified for ` +
        `${context.riskLevel} risk task with $${errorCost} error cost`
      : `Consensus cost ($${totalCost}, ${totalTime}s) exceeds value for ` +
        `this ${context.riskLevel} risk task`
  }
}
```

**Example calculations:**

| Task | Expert Cost | Judge Cost | Total Cost | Error Cost | Worth It? |
|------|-------------|------------|------------|------------|-----------|
| Simple CRUD | $0 | $0.02 | $0.02 | $5 | ❌ No (error cost low) |
| Auth system | $0 | $0.05 | $0.05 | $5,000 | ✅ Yes (error cost high) |
| Payment processing | $0 | $0.05 | $0.05 | $50,000 | ✅ Yes (critical) |
| Documentation | $0 | $0.02 | $0.02 | $0 | ❌ No (no error cost) |
| Architecture design | $0 | $0.08 | $0.08 | $10,000 | ✅ Yes (high-value) |

---

## Integration with Ralph Wiggum Loop Prevention

The consensus protocol **prevents Ralph Wiggum Loop** by:

### 1. Exhausting Expert Analysis Before Human

```typescript
async function route(task: string, context: Context): Promise<Model> {
  // Single-model analysis (fast path)
  const quickDecision = await attemptQuickRouting(task, context)
  if (quickDecision.confidence > 0.8) {
    return quickDecision.model
  }
  
  // Multi-perspective analysis (self-analysis)
  const multiPerspective = await attemptMultiPerspective(task, context)
  if (multiPerspective.confidence > 0.7) {
    return multiPerspective.model
  }
  
  // Multi-model consensus (expert deliberation)
  if (shouldUseConsensus(context)) {
    const consensus = await conductConsensus(task, context)
    if (consensus.confidence > 0.7) {
      return consensus.model
    }
  }
  
  // ONLY NOW ask human (all AI analysis exhausted)
  return await askHuman(task, context, {
    triedQuickRouting: true,
    triedMultiPerspective: true,
    triedConsensus: true,
    stillUncertain: true
  })
}
```

### 2. Providing Rich Context to Human

If consensus still fails and human input is needed:

```typescript
const humanPrompt = {
  task,
  message: "We've exhausted autonomous analysis and need your judgment.",
  
  whatWeTried: [
    "Single-model routing (confidence: 0.52)",
    "Multi-perspective analysis (5 perspectives, no convergence)",
    "Expert consensus (3 models analyzed, judge synthesis uncertain)"
  ],
  
  expertOpinions: [
    "qwen2.5: Can implement but not confident on security (0.75)",
    "deepseek: Can generate code but defer to security expert (0.8)",  
    "claude-sonnet: Strong security concerns, recommends library (0.9)"
  ],
  
  judgeAnalysis: "Security expert's concerns outweigh coding experts' confidence",
  
  recommendation: "Use Passport.js library + custom session layer",
  
  question: "Do you agree with library approach, or prefer custom implementation?",
  
  alternatives: [
    "Approve: Use Passport.js (judge recommendation)",
    "Custom: Let coding experts implement crypto (higher risk)",
    "Discuss: I have different context you don't have"
  ]
}
```

**Human can now make informed decision** because:
- Knows what AI tried
- Sees all expert opinions
- Understands the disagreement
- Has clear recommendation with reasoning

---

## Orchestration Layer Impact

### Router as Orchestration Intelligence

The consensus protocol reveals that **routing IS orchestration**:

```typescript
// Traditional view: Router picks model
router.route("Implement auth") 
  → returns Model

// Consensus view: Router orchestrates analysis
router.orchestrate("Implement auth")
  → returns {
      phase1: { models: [qwen, deepseek, claude], parallel: true },
      phase2: { model: claude, inputs: [phase1.analyses] },
      phase3: { 
        conditional: phase2.needsReanalysis,
        models: phase2.reanalysisTargets,
        inputs: [phase2.refinedQuestions]
      },
      finalOutput: phase2.synthesis
    }
```

**The router understands:**
- Which experts to consult
- How to frame questions for each expert
- How to synthesize diverse opinions
- When more analysis is needed
- When to escalate to human

**This IS orchestration.**

### Emergent Capabilities

```typescript
// Router can now handle complex multi-step tasks
router.orchestrate("Design and implement payment processing")
  → {
      step1: {
        task: "Design payment architecture",
        method: "consensus",
        experts: [claude-opus, claude-sonnet, gpt-4],
        reasoning: "Architecture is critical, worth premium models"
      },
      
      step2: {
        task: "Implement Stripe integration",
        method: "single-model",
        model: "qwen2.5:7b",
        reasoning: "Standard API integration, local can handle",
        dependsOn: [step1]
      },
      
      step3: {
        task: "Security audit payment flow",
        method: "consensus", 
        experts: [claude-sonnet, claude-opus],
        reasoning: "Security critical, worth expert review",
        dependsOn: [step1, step2]
      },
      
      step4: {
        task: "Generate tests",
        method: "single-model",
        model: "deepseek-coder:6.7b",
        reasoning: "Test generation is coding specialist strength",
        dependsOn: [step2]
      }
    }
```

---

## Implementation

### Phase 1: Basic Consensus (Week 3)

- [ ] Implement expert analysis gathering (parallel)
- [ ] Implement judge synthesis
- [ ] Integrate with routing decision flow
- [ ] Add consensus cost/benefit calculation

### Phase 2: Iterative Reanalysis (Week 4)

- [ ] Implement reanalysis request generation
- [ ] Implement refined question framing
- [ ] Implement multi-round consensus loop
- [ ] Add convergence detection (stop after 3 rounds)

### Phase 3: Orchestration Integration (Week 5)

- [ ] Extend router to return orchestration plans
- [ ] Implement task decomposition based on model capabilities
- [ ] Integrate consensus with multi-step orchestration
- [ ] Add execution plan generation

### Phase 4: Learning & Optimization (Week 6)

- [ ] Record consensus outcomes
- [ ] Learn which expert combinations work best
- [ ] Optimize when to use consensus vs single-model
- [ ] Tune confidence thresholds based on consensus success rate

---

## Configuration

```jsonc
{
  "router": {
    "consensus": {
      "enabled": true,
      
      // When to trigger consensus
      "triggers": {
        "minRiskLevel": "high",
        "maxSingleModelConfidence": 0.7,
        "minViableCandidates": 3
      },
      
      // Cost controls
      "maxConsensusCallsPerDay": 20,
      "maxCostPerConsensus": 0.10,
      
      // Judge selection
      "judgeModel": "github-copilot/claude-sonnet-4.5",
      "fallbackJudgeModel": "github-copilot/gpt-4o",
      
      // Reanalysis settings
      "maxReanalysisRounds": 3,
      "reanalysisConfidenceThreshold": 0.7,
      
      // Expert selection
      "maxExpertsPerConsensus": 5,
      "preferLocalExperts": true,  // Use local models when possible
      
      // Orchestration
      "enableOrchestration": true,
      "maxOrchestrationDepth": 4  // Max task decomposition depth
    }
  }
}
```

---

## Metrics

```typescript
interface ConsensusMetrics {
  // Usage
  consensusCallsTotal: number
  consensusCallsPerDay: number
  consensusCostTotal: number
  
  // Effectiveness
  consensusConfidenceAvg: number
  consensusVsSingleModelAccuracy: number  // How often consensus was right
  reanalysisRequired: number  // How often needed round 2
  convergenceRate: number  // How often experts agreed initially
  
  // Expert performance
  expertAccuracyByModel: Map<string, number>
  judgeAgreementWithExperts: Map<string, number>
  
  // Orchestration
  orchestrationPlansGenerated: number
  avgTaskDecompositionDepth: number
  orchestrationSuccessRate: number
}
```

---

## Key Takeaways

1. **Consensus prevents premature human interruption** - Exhaust expert analysis first
2. **Judge model synthesizes, doesn't just vote** - Can reframe questions for re-analysis  
3. **Iterative reanalysis converges on complex problems** - Stop after 3 rounds if no convergence
4. **Consensus cost is justified for high-stakes tasks** - $0.05-0.10 vs $5,000+ error cost
5. **Router understanding model capabilities IS orchestration intelligence** - Task decomposition emerges from routing knowledge
6. **Experts provide domain-specific perspectives** - Not just "which model is better" but "what does each expert see"
7. **Human involvement is last resort** - Only after single-model, multi-perspective, AND consensus all fail

**The routing brain becomes a deliberative system, not just a model picker.**
