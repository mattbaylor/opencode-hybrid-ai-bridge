# Quality Verification Layer for Orchestration

## Problem Statement

The orchestration framework optimizes for cost, speed, and autonomy, but must **guarantee high-quality outputs** that minimize QA burden. QA teams are precious resources - we need to:

1. **Prove quality automatically** where possible (zero QA time)
2. **Flag uncertain quality** for QA review (minimal QA time)
3. **Never ship low quality** regardless of routing decisions (zero escapes)

**Key insight:** Quality verification is a **progressive filter**, not a binary gate. The orchestration layer should do as much quality work as possible before engaging QA.

---

## Three-Tier Quality Strategy

### Tier 1: Automated Verification (No QA Needed)

**Goal:** Prove correctness automatically for 70-80% of outputs.

**Verification methods:**
- Static analysis (lint, type check, security scan)
- Unit/integration tests (must pass)
- Formal verification (for critical paths)
- Snapshot testing (UI/API outputs)
- Property-based testing (invariants hold)
- Performance benchmarks (no regressions)

**Decision rule:** If ALL automated checks pass → **Ship without QA review**

```typescript
interface AutomatedVerification {
  // Static checks
  lintErrors: LintResult[]
  typeErrors: TypeCheckResult[]
  securityVulnerabilities: SecurityScanResult[]
  
  // Test execution
  unitTestsPassed: boolean
  integrationTestsPassed: boolean
  coveragePercentage: number
  
  // Performance
  performanceRegression: boolean
  benchmarkResults: BenchmarkResult[]
  
  // Contract verification
  apiContractValid: boolean
  snapshotsMatch: boolean
  
  // Overall verdict
  canShipWithoutQA: boolean
  confidence: number  // 0-1
}

async function verifyAutomatically(
  task: string,
  output: CodeArtifact,
  context: TaskContext
): Promise<AutomatedVerification> {
  const results = await Promise.all([
    runLinter(output),
    runTypeChecker(output),
    runSecurityScanner(output),
    runUnitTests(output),
    runIntegrationTests(output),
    checkPerformance(output),
    verifyContracts(output)
  ])
  
  const allPassed = results.every(r => r.passed)
  const criticalIssues = results.filter(r => r.severity === "critical")
  
  return {
    ...combineResults(results),
    canShipWithoutQA: allPassed && criticalIssues.length === 0,
    confidence: calculateConfidence(results)
  }
}
```

**Example: Automated verification passes**
```typescript
// Task: Add /health endpoint to API

// Orchestration executes:
const output = await model.generate(task)

// Automated verification:
{
  lintErrors: [],  // Clean
  typeErrors: [],  // Type-safe
  securityVulnerabilities: [],  // No CVEs
  unitTestsPassed: true,  // New test passes
  integrationTestsPassed: true,  // API responds correctly
  coveragePercentage: 94,  // Above threshold
  performanceRegression: false,  // Response time <100ms
  apiContractValid: true,  // OpenAPI spec matches
  snapshotsMatch: true,  // Response format unchanged
  
  canShipWithoutQA: true,  // ✅ SHIP IT
  confidence: 0.96
}
```

**Result:** Simple, well-tested code ships immediately. No QA time needed.

---

### Tier 2: Flagged for QA Review (Minimal QA Time)

**Goal:** QA reviews only uncertain/risky changes, with AI-provided context.

**When to flag:**
- Automated verification partially fails (warnings, not errors)
- Complex logic changes (high cyclomatic complexity)
- Security-sensitive code paths
- Performance regressions detected
- Test coverage below threshold
- Novel patterns (not seen before)

**QA Review Package:**
```typescript
interface QAReviewPackage {
  // What changed
  task: string
  codeChanges: Diff
  affectedFiles: string[]
  
  // Why flagged
  flagReasons: FlagReason[]
  riskLevel: "medium" | "high"
  
  // AI analysis
  aiAnalysis: {
    whatChanged: string  // Human-readable summary
    whyFlagged: string
    potentialIssues: Issue[]
    suggestedReviews: ReviewFocus[]
  }
  
  // Automated verification results
  automatedChecks: AutomatedVerification
  
  // How confident AI is
  aiConfidence: number
  modelUsed: string
  
  // QA efficiency aids
  testCoverageGaps: string[]  // What tests are missing?
  similarPastIssues: PastIssue[]  // Has this caused bugs before?
  estimatedReviewTime: number  // How long should QA spend?
}

async function flagForQA(
  task: string,
  output: CodeArtifact,
  verification: AutomatedVerification,
  context: TaskContext
): Promise<QAReviewPackage> {
  // AI generates review context
  const analysis = await analyzeForQA(task, output, verification)
  
  return {
    task,
    codeChanges: generateDiff(output),
    affectedFiles: getAffectedFiles(output),
    
    flagReasons: identifyFlagReasons(verification),
    riskLevel: assessRisk(task, output, verification),
    
    aiAnalysis: {
      whatChanged: analysis.summary,
      whyFlagged: analysis.concerns.join(", "),
      potentialIssues: analysis.issues,
      suggestedReviews: [
        "Check password hashing algorithm (line 47)",
        "Verify JWT token expiry logic (line 89)",
        "Review error handling in auth middleware (line 120)"
      ]
    },
    
    automatedChecks: verification,
    
    aiConfidence: 0.72,
    modelUsed: "claude-sonnet-4.5",
    
    testCoverageGaps: [
      "Missing test: token expiry edge case",
      "Missing test: concurrent login attempts"
    ],
    similarPastIssues: await findSimilarPastIssues(task),
    
    estimatedReviewTime: 15  // minutes
  }
}
```

**Example: Flagged for QA**
```typescript
// Task: Implement JWT token refresh

// Automated verification:
{
  lintErrors: [],
  typeErrors: [],
  securityVulnerabilities: [
    { severity: "medium", issue: "JWT secret from env not validated" }
  ],
  unitTestsPassed: true,
  coveragePercentage: 78,  // Below 85% threshold
  
  canShipWithoutQA: false,  // ❌ Flag for QA
  confidence: 0.72
}

// QA Review Package:
{
  task: "Implement JWT token refresh",
  
  flagReasons: [
    "Security vulnerability detected (medium)",
    "Test coverage below threshold (78% < 85%)",
    "Security-sensitive code path"
  ],
  
  riskLevel: "high",
  
  aiAnalysis: {
    whatChanged: "Added JWT refresh endpoint with token rotation",
    whyFlagged: "Security scan found unvalidated JWT secret, coverage gaps",
    potentialIssues: [
      {
        severity: "medium",
        description: "JWT secret loaded from env without validation",
        location: "auth/jwt.ts:23",
        recommendation: "Add startup validation: throw if JWT_SECRET missing"
      }
    ],
    suggestedReviews: [
      "Verify JWT_SECRET is validated on startup",
      "Check refresh token rotation logic",
      "Review edge case: expired refresh token"
    ]
  },
  
  testCoverageGaps: [
    "Missing test: JWT_SECRET missing should throw",
    "Missing test: refresh token already used"
  ],
  
  estimatedReviewTime: 15  // minutes - QA knows exactly what to check
}
```

**Result:** QA spends 15 focused minutes reviewing security concerns, not hunting for issues. AI did the hunting.

---

### Tier 3: Block Execution (Zero Escapes)

**Goal:** Never execute code that will definitely fail.

**Block conditions:**
- Critical security vulnerabilities
- Compilation/type errors
- Test failures (blocking tests)
- API contract violations
- Performance regressions >50%
- Privacy violations (local_only constraint violated)

```typescript
interface BlockingIssue {
  severity: "critical"
  category: "security" | "correctness" | "performance" | "privacy"
  description: string
  location: string
  mustFixBefore: "execution" | "deployment"
}

async function shouldBlockExecution(
  output: CodeArtifact,
  verification: AutomatedVerification
): Promise<{ blocked: boolean, issues: BlockingIssue[] }> {
  const blockingIssues: BlockingIssue[] = []
  
  // Critical security
  if (verification.securityVulnerabilities.some(v => v.severity === "critical")) {
    blockingIssues.push({
      severity: "critical",
      category: "security",
      description: "Critical security vulnerability detected",
      location: verification.securityVulnerabilities[0].location,
      mustFixBefore: "execution"
    })
  }
  
  // Compilation failures
  if (verification.typeErrors.length > 0) {
    blockingIssues.push({
      severity: "critical",
      category: "correctness",
      description: "Type errors prevent compilation",
      location: verification.typeErrors[0].location,
      mustFixBefore: "execution"
    })
  }
  
  // Test failures
  if (!verification.unitTestsPassed) {
    blockingIssues.push({
      severity: "critical",
      category: "correctness",
      description: "Unit tests failing",
      location: "See test output",
      mustFixBefore: "execution"
    })
  }
  
  return {
    blocked: blockingIssues.length > 0,
    issues: blockingIssues
  }
}
```

**Example: Execution blocked**
```typescript
// Task: Add SQL query for user search

// Output generated by model
const output = `
SELECT * FROM users WHERE name = '${userInput}'
`

// Automated verification:
{
  securityVulnerabilities: [
    {
      severity: "critical",
      issue: "SQL injection vulnerability",
      location: "queries/users.ts:45",
      recommendation: "Use parameterized queries"
    }
  ],
  
  // BLOCKED
  canExecute: false,
  mustFixBefore: "execution"
}

// Orchestration response:
{
  status: "blocked",
  reason: "Critical security vulnerability prevents execution",
  
  // AUTOMATIC REMEDIATION ATTEMPT
  remediationStrategy: "regenate_with_constraints",
  
  // Regenerate with explicit security constraint
  retryPrompt: `
    Original task: Add SQL query for user search
    
    CRITICAL: Previous attempt had SQL injection vulnerability.
    
    Requirements:
    - Use parameterized queries (NEVER string interpolation)
    - Use ORM query builder or prepared statements
    - Validate input before query
    
    Generate secure implementation.
  `
}

// Retry with stricter model + explicit security focus
const retryOutput = await model.generate(retryPrompt, {
  model: "claude-sonnet-4.5",  // Use security-strong model
  temperature: 0.1  // More deterministic for security
})

// Verification passes on retry
```

**Result:** Critical issues caught before execution. Auto-retry with constraints. Never ship vulnerable code.

---

## Model Capability Pre-Screening

**Problem:** Routing to local models saves cost, but what if local model can't do the task well?

**Solution:** Pre-screen model capability before execution.

```typescript
interface CapabilityAssessment {
  model: Model
  task: string
  
  // Can this model do this task?
  capable: boolean
  confidence: number
  
  // Why/why not?
  reasoning: string
  
  // Historical evidence
  similarTasksSucceeded: number
  similarTasksFailed: number
  
  // Predicted quality
  expectedQuality: number  // 0-1
  qualityUncertainty: number  // How sure are we?
}

async function assessCapability(
  model: Model,
  task: string,
  context: TaskContext
): Promise<CapabilityAssessment> {
  // Check historical performance
  const history = await learningDB.getModelPerformance(
    model.id,
    classifyTask(task)
  )
  
  // Check model metadata
  const capabilities = model.capabilities
  const taskRequirements = analyzeTaskRequirements(task)
  
  // Capability match score
  const matchScore = calculateMatch(capabilities, taskRequirements)
  
  // Historical success rate
  const successRate = history.succeeded / (history.succeeded + history.failed)
  
  // Combine signals
  const expectedQuality = (matchScore * 0.4) + (successRate * 0.6)
  const uncertainty = calculateUncertainty(history.totalSamples)
  
  return {
    model,
    task,
    capable: expectedQuality > 0.7 && uncertainty < 0.3,
    confidence: 1 - uncertainty,
    reasoning: generateReasoning(matchScore, successRate, history),
    similarTasksSucceeded: history.succeeded,
    similarTasksFailed: history.failed,
    expectedQuality,
    qualityUncertainty: uncertainty
  }
}

// Use in routing decision
async function routeWithQualityGate(
  task: string,
  context: TaskContext
): Promise<Model> {
  const candidateModel = await router.route(task, context)
  
  // Pre-screen: Can this model actually do this well?
  const assessment = await assessCapability(candidateModel, task, context)
  
  if (!assessment.capable) {
    // Model likely to produce poor quality
    // Escalate to higher-quality model
    return await router.route(task, {
      ...context,
      minQuality: 0.85,  // Force higher quality model
      allowCostIncrease: true
    })
  }
  
  return candidateModel
}
```

**Example: Capability pre-screening**
```typescript
// Task: Implement OAuth 2.0 flow

// Router suggests: qwen2.5:7b (local, free)

// Capability assessment:
{
  model: "ollama/qwen2.5:7b",
  task: "Implement OAuth 2.0 flow",
  
  capable: false,  // ❌ Not confident
  confidence: 0.82,
  
  reasoning: `
    qwen2.5:7b is strong at simple CRUD and standard patterns.
    OAuth 2.0 is complex security protocol with many edge cases.
    
    Historical performance on "complex security" tasks:
    - 3 succeeded (60%)
    - 2 failed (40%)
    
    Capability match: 0.61 (borderline)
    
    Recommendation: Use higher-capability model for this task.
  `,
  
  similarTasksSucceeded: 3,
  similarTasksFailed: 2,
  expectedQuality: 0.64,  // Below 0.7 threshold
  qualityUncertainty: 0.28
}

// Orchestration response: Escalate to premium model
{
  decision: "Escalate to claude-sonnet-4.5",
  reasoning: "Local model likely to produce poor quality on complex security task",
  costImpact: "$0.15",
  qualityImprovement: "0.64 → 0.92 expected quality"
}
```

**Result:** Catch quality issues BEFORE execution, not after. Route to appropriate model based on proven capability.

---

## Progressive QA Engagement

**Strategy:** Minimize QA time by doing progressively more AI work before engaging QA.

```
┌─────────────────────────────────────────────────────────────┐
│ Level 1: AI Generates Code (100% AI time)                  │
│   - Model executes task                                     │
│   - Automated verification runs                             │
│   - If all pass → SHIP                                      │
│   - If issues → Level 2                                     │
└────────────────────────┬────────────────────────────────────┘
                         │ (70-80% tasks stop here)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ Level 2: AI Analyzes Issues (90% AI, 10% QA)               │
│   - AI identifies what's wrong                              │
│   - AI suggests fixes                                       │
│   - AI generates review package for QA                      │
│   - QA reviews ONLY flagged concerns (15-30 min)           │
│   - If QA approves → SHIP                                   │
│   - If QA rejects → Level 3                                 │
└────────────────────────┬────────────────────────────────────┘
                         │ (15-20% tasks stop here)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ Level 3: AI Fixes Issues (70% AI, 30% QA)                  │
│   - AI attempts automated remediation                       │
│   - Regenerate with stricter constraints                    │
│   - Re-verify automatically                                 │
│   - QA reviews fixes (30-60 min)                            │
│   - If passes → SHIP                                        │
│   - If still fails → Level 4                                │
└────────────────────────┬────────────────────────────────────┘
                         │ (4-5% tasks stop here)
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ Level 4: Deep QA Review (30% AI, 70% QA)                   │
│   - Novel/complex issue requiring human expertise           │
│   - QA does full review and provides feedback               │
│   - AI learns from feedback for future tasks                │
│   - QA makes final ship/no-ship decision (60-120 min)      │
└─────────────────────────────────────────────────────────────┘
                         │ (<1% tasks)
```

**QA Time Savings:**
- **Traditional:** 100% of tasks need QA review (60 min avg) = 60 min/task
- **With Progressive Engagement:**
  - 75% ship automatically (0 min)
  - 20% light review (15 min)
  - 4% medium review (45 min)
  - 1% deep review (90 min)
  - **Average: 6.6 min/task** (89% reduction)

---

## Automated Remediation

**Strategy:** When verification fails, try to fix automatically before engaging human.

```typescript
interface RemediationStrategy {
  issue: string
  strategy: "regenerate" | "patch" | "escalate_model" | "human_review"
  confidence: number
}

async function attemptRemediation(
  task: string,
  output: CodeArtifact,
  verification: AutomatedVerification
): Promise<RemediationResult> {
  const issues = verification.issues
  
  for (const issue of issues) {
    const strategy = selectRemediationStrategy(issue)
    
    switch (strategy.strategy) {
      case "regenerate":
        // Regenerate with explicit constraint
        return await regenerateWithConstraint(task, output, issue)
      
      case "patch":
        // Apply automated fix (e.g., lint auto-fix)
        return await applyAutomatedPatch(output, issue)
      
      case "escalate_model":
        // Use higher-quality model
        return await regenerateWithBetterModel(task, issue)
      
      case "human_review":
        // Can't fix automatically, need human
        return await requestHumanReview(task, output, issue)
    }
  }
}

async function regenerateWithConstraint(
  task: string,
  failedOutput: CodeArtifact,
  issue: Issue
): Promise<RemediationResult> {
  const constrainedPrompt = `
    ${task}
    
    CRITICAL: Previous attempt had the following issue:
    ${issue.description}
    
    Requirements to fix:
    ${issue.recommendation}
    
    Generate corrected implementation.
  `
  
  const newOutput = await model.generate(constrainedPrompt, {
    temperature: 0.1,  // More deterministic
    model: selectModelGoodAt(issue.category)  // Use specialist model
  })
  
  // Verify fix
  const newVerification = await verifyAutomatically(task, newOutput, context)
  
  return {
    fixed: newVerification.canShipWithoutQA,
    output: newOutput,
    verification: newVerification,
    attempts: 1
  }
}
```

**Example: Automated remediation**
```typescript
// Attempt 1: Local model generates code with lint errors
{
  lintErrors: ["Missing semicolons", "Unused variable"],
  canShip: false
}

// Remediation: Apply automated lint fix
const fixed = await applyAutomatedPatch(output, lintErrors)

// Verification after fix:
{
  lintErrors: [],
  canShip: true  // ✅ Fixed automatically
}

// Attempt 2: Security vulnerability detected
{
  securityVulnerabilities: [{ issue: "SQL injection" }],
  canShip: false
}

// Remediation: Regenerate with security constraint
const fixed = await regenerateWithConstraint(task, output, {
  constraint: "Use parameterized queries, never string interpolation"
})

// Verification after regeneration:
{
  securityVulnerabilities: [],
  canShip: true  // ✅ Fixed by regeneration
}

// Attempt 3: Complex logic error
{
  issues: [{ category: "logic", description: "Race condition in async code" }],
  canShip: false
}

// Remediation: Escalate to better model
const fixed = await regenerateWithBetterModel(task, {
  model: "claude-sonnet-4.5",  // Better at async reasoning
  context: "Previous attempt had race condition"
})

// Verification after escalation:
{
  issues: [],
  canShip: true  // ✅ Fixed by better model
}
```

---

## Quality Metrics & Learning

**Track quality metrics to improve over time:**

```typescript
interface QualityMetrics {
  // Automated verification success
  automatedVerificationPassRate: number  // Target: >75%
  
  // QA efficiency
  avgQATimePerTask: number  // Target: <10 min (down from 60 min)
  tasksShippedWithoutQA: number  // Target: >70%
  
  // Quality escapes
  bugsFoundInProduction: number  // Target: <1%
  securityVulnerabilitiesShipped: number  // Target: 0
  
  // Model performance
  qualityByModel: Map<string, QualityStats>
  qualityByTaskType: Map<string, QualityStats>
  
  // Remediation effectiveness
  remediationSuccessRate: number  // Target: >80%
  avgRemediationAttempts: number  // Target: <2
}

// Learn from quality outcomes
async function recordQualityOutcome(
  task: string,
  model: Model,
  output: CodeArtifact,
  verification: AutomatedVerification,
  qaFeedback?: QAFeedback
) {
  await learningDB.record({
    task: classifyTask(task),
    model: model.id,
    automatedChecksPassed: verification.canShipWithoutQA,
    qaNeeded: !!qaFeedback,
    qaApproved: qaFeedback?.approved,
    issuesFound: verification.issues.length,
    productionBugs: 0  // Updated if bugs found later
  })
  
  // Adjust model confidence for this task type
  if (verification.issues.length > 0) {
    await learningDB.decreaseModelConfidence(model.id, classifyTask(task))
  } else {
    await learningDB.increaseModelConfidence(model.id, classifyTask(task))
  }
}
```

---

## Configuration

```yaml
quality:
  verification:
    enabled: true
    
    # Tier 1: Automated verification
    automated:
      linting:
        enabled: true
        failOn: "error"  # or "warning"
      
      typeChecking:
        enabled: true
        strict: true
      
      securityScanning:
        enabled: true
        tools: ["snyk", "semgrep"]
        blockOn: "critical"
      
      testing:
        unit:
          required: true
          minCoverage: 85
        integration:
          required: true
        e2e:
          required: false
      
      performance:
        enabled: true
        maxRegressionPercent: 20
    
    # Tier 2: QA review
    qa:
      enabled: true
      
      flagConditions:
        - "securityVulnerability.severity >= medium"
        - "testCoverage < 85"
        - "riskLevel >= high"
        - "complexityScore > 10"
      
      reviewPackage:
        includeAIAnalysis: true
        includeSuggestedReviews: true
        includeTestGaps: true
        includeSimilarIssues: true
    
    # Tier 3: Blocking
    blocking:
      enabled: true
      
      blockConditions:
        - "securityVulnerability.severity == critical"
        - "typeErrors.length > 0"
        - "unitTests.passed == false"
  
  remediation:
    enabled: true
    maxAttempts: 3
    
    strategies:
      regenerate:
        enabled: true
        useStricterModel: true
        lowerTemperature: true
      
      patch:
        enabled: true
        autoFixLint: true
        autoFixImports: true
      
      escalateModel:
        enabled: true
        costThreshold: 0.50  # Max cost increase for escalation
  
  learning:
    enabled: true
    trackQualityByModel: true
    trackQualityByTaskType: true
    adjustConfidenceBasedOnQuality: true
```

---

## Integration with Orchestration

```typescript
async function orchestrateWithQualityGates(
  task: string,
  context: TaskContext
): Promise<ExecutionResult> {
  // 1. Route to model (with capability pre-screening)
  const model = await routeWithQualityGate(task, context)
  
  // 2. Execute task
  const output = await model.execute(task)
  
  // 3. Automated verification (Tier 1)
  const verification = await verifyAutomatically(task, output, context)
  
  if (verification.canShipWithoutQA) {
    // ✅ Quality proven automatically
    return { status: "shipped", output, verification }
  }
  
  // 4. Block if critical issues (Tier 3)
  const blockResult = await shouldBlockExecution(output, verification)
  
  if (blockResult.blocked) {
    // 🔴 Critical issues - attempt remediation
    const remediated = await attemptRemediation(task, output, verification)
    
    if (remediated.fixed) {
      return { status: "shipped", output: remediated.output }
    } else {
      return { status: "blocked", issues: blockResult.issues }
    }
  }
  
  // 5. Flag for QA review (Tier 2)
  const reviewPackage = await flagForQA(task, output, verification, context)
  
  return {
    status: "pending_qa",
    output,
    verification,
    reviewPackage,
    estimatedQATime: reviewPackage.estimatedReviewTime
  }
}
```

---

## Key Takeaways

1. **Progressive quality filter:** AI does more work before engaging QA
2. **Automated verification:** 70-80% of outputs ship without QA review
3. **Capability pre-screening:** Route to models proven to do task well
4. **Automated remediation:** Fix common issues automatically
5. **Rich QA context:** When QA needed, AI provides focused review package
6. **Zero escapes:** Critical issues blocked before execution
7. **Learning system:** Quality improves over time as models learn

**Result:** QA time reduced 89% (60 min → 6.6 min avg) while maintaining high quality.
