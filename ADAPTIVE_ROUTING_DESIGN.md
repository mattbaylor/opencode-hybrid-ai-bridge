# Adaptive Routing Brain: Universal Design

## Vision

A routing brain that **automatically discovers and adapts** to whatever hardware, local models, and cloud providers a developer has available. Works out of box with zero configuration — config only for preferences, not requirements.

## Design Philosophy

**Key Principles:**
- **Model-Agnostic:** All models treated as equal options (no hardcoded preferences)
- **Quality-Driven:** Select best model for task based on quality, latency, availability, then cost (in that order)
- **Hardware-Aware:** Automatically detect execution locations (local_edge, cloud_gpu, commercial_api)
- **Commercial APIs for Limited, Targeted Use:** General preference for local models (IP protection, vendor independence, cost), but commercial APIs are valid options for critical tasks (10-20% realistic estimate)
- **Execution Location Matters:** Route based on model size and available hardware
  - **local_edge:** Models up to 70B (or 236B with sufficient hardware)
  - **cloud_gpu:** Large models 70B-671B (burst to cloud GPU rental: RunPod, Lambda, VastAI)
  - **commercial_api:** Claude, GPT-4, etc. for targeted use
- **Investment Appreciation:** Hardware gets better as open models improve (vs. SaaS stays flat)

**What We DON'T Do:**
- NO "primary vs. fallback" hierarchy
- NO "local first, cloud as fallback" logic
- NO "minimize commercial API cost at all costs"
- NO artificial avoidance of commercial APIs

**Routing Decision Framework:**
1. **Quality (40%):** Best model for the task type
2. **Latency (30%):** Response time requirements
3. **Availability (20%):** Model/engine health and readiness
4. **Cost (10%):** Consider but don't optimize on cost alone

**Workload Tiers & Execution Locations:**
- **0.5B-7B (Interactive, 60-70% of work):** Fast responses, local_edge
- **7B-32B (Moderate, 20-25% of work):** Good quality, local_edge
- **32B-70B (Complex, 8-12% of work):** High quality, local_edge or cloud_gpu
- **70B-236B (Critical, 3-5% of work):** Top-tier reasoning, cloud_gpu or local_edge (if hardware)
- **236B-671B (Frontier, <2% of work):** Best open models, cloud_gpu
- **Commercial APIs (Claude, GPT-4, etc.):** Limited, targeted use (10-20%)

## Core Philosophy

```
Developer brings: "I have an RTX 4090 and an Anthropic API key"
Router responds:  "I see 24GB VRAM, can run 7B-13B models locally, will use Anthropic for complex tasks when quality matters (estimated 10-15% usage)"

Developer brings: "I have an M3 Max MacBook"
Router responds:  "I see unified memory, will prefer cloud for speed, can run small models locally"

Developer brings: "I only have OpenAI API key"
Router responds:  "I see no local compute, routing all tasks to OpenAI models"

Developer brings: "I have P40s + Ollama + vLLM + LM Studio + Anthropic + OpenRouter"
Router responds:  "I see 48GB VRAM across 3 inference engines, will use local for 80% of tasks, cloud GPUs for 236B+ models, commercial APIs for critical work (10-15%)"

Developer brings: "I have 3× DGX Spark (384GB total)"
Router responds:  "I see 384GB VRAM, can run up to 236B models locally, will use cloud GPU burst for 671B models during autonomous jobs, commercial APIs for targeted use (10-20%)"
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  Developer Environment                    │
│  • Hardware (GPU/CPU)                               │
│  • Local Engines (Ollama, vLLM, LM Studio, ...)     │
│  • Cloud GPU Providers (RunPod, Lambda, VastAI)        │
│  • Commercial APIs (Anthropic, OpenAI, OpenRouter)     │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│             CodeMap Index Layer                           │
│  • AST-based symbol indexing                         │
│  • Hash validation (skip unchanged files)            │
│  • Query interface (find relevant code by keywords)  │
│  • Token reduction: 41-77%                          │
│  • Shared index across multiple agents              │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│               Discovery Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Hardware     │  │   Engines    │  │   Context    │  │
│  │  Detector    │  │  Scanner     │  │  Optimizer   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│         │                    │              │          │
│         └─────────┬────────┬──────────────┘          │
│                   ▼        │                          │
│         ┌─────────────────┐│                          │
│         │  Capability    ││                          │
│         │  Profiler      ││                          │
│         │  + Execution   ││                          │
│         │  Location      ││                          │
│         │  Detector      ││                          │
│         └─────────────────┘│                          │
└───────────────┬─────────────┼─────────────────────────┘
                │             │
                ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│           Universal Model Registry                        │
│  • All discovered models (local + cloud GPU + API)     │
│  • Measured performance                               │
│  • Inferred capabilities                              │
│  • Execution location tagging                         │
│  • Context window constraints                         │
│  • Dynamic updates                                   │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│           Adaptive Router                                │
│  • Hardware-aware strategies                          │
│  • Quality-driven, cost-aware routing                 │
│  • Execution location selection                       │
│  • Context optimization (CodeMap integration)         │
│  • Alternate model ranking                           │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│         OpenCode / Application Layer                     │
└─────────────────────────────────────────────────────────────┘
```

## Component Design

### 1. Hardware Detection Layer

```typescript
// src/hardware/detector.ts
export namespace HardwareDetector {
  interface Hardware {
    platform: "linux" | "darwin" | "windows"
    gpu: GPU | null
    cpu: CPU
    memory: Memory
    capabilities: Capability[]
  }

  interface GPU {
    vendor: "nvidia" | "amd" | "apple" | "intel" | null
    model: string
    vramGB: number
    vramAvailableGB: number
    computeCapability?: string // NVIDIA only
    multiprocessorCount?: number
    unifiedMemory?: boolean // Apple Silicon
  }

  interface CPU {
    cores: number
    model: string
    frequencyMHz: number
  }

  interface Memory {
    totalGB: number
    availableGB: number
  }

  interface Capability {
    type: "cuda" | "metal" | "rocm" | "opencl" | "vulkan"
    available: boolean
    version?: string
  }

  export async function detect(): Promise<Hardware> {
    const platform = detectPlatform()

    const gpu = await detectGPU(platform)
    const cpu = detectCPU()
    const memory = detectMemory()
    const capabilities = detectCapabilities(platform, gpu)

    return { platform, gpu, cpu, memory, capabilities }
  }
}
```

#### GPU Detection

```typescript
async function detectGPU(platform: string): Promise<HardwareDetector.GPU | null> {
  switch (platform) {
    case "linux":
      return await detectLinuxGPU()
    case "darwin":
      return await detectMacGPU()
    case "windows":
      return await detectWindowsGPU()
    default:
      return null
  }
}

async function detectLinuxGPU(): Promise<HardwareDetector.GPU | null> {
  // Try nvidia-smi
  try {
    const output = await bash("nvidia-smi --query-gpu=name,memory.total,memory.free --format=csv,noheader")
    const [name, total, free] = output.split(",")

    return {
      vendor: "nvidia",
      model: name.trim(),
      vramGB: parseVRAM(total),
      vramAvailableGB: parseVRAM(free),
      computeCapability: await getComputeCapability(),
      multiprocessorCount: await getMultiprocessorCount(),
    }
  } catch (err) {
    // Try AMD
    try {
      const output = await bash("rocm-smi --showmeminfo vram --csv")
      // Parse AMD GPU info
    } catch (err) {
      return null
    }
  }
}

async function detectMacGPU(): Promise<HardwareDetector.GPU | null> {
  try {
    const output = await bash("system_profiler SPDisplaysDataType | grep Chip")
    const match = output.match(/Chip:\s*(Apple M\d+ (Max|Pro|Ultra)?)/)

    if (match) {
      return {
        vendor: "apple",
        model: match[1],
        vramGB: getUnifiedMemory(), // Shared memory
        vramAvailableGB: getAvailableMemory(),
        unifiedMemory: true,
      }
    }
  } catch (err) {
    return null
  }
}
```

#### Performance Benchmarking

```typescript
// src/hardware/benchmark.ts
export namespace Benchmark {
  interface ModelBenchmark {
    modelId: string
    engine: string
    prefillTokensPerSec: number
    decodeTokensPerSec: number
    timeToFirstToken: number
    totalVRAMGB: number
    peakVRAMGB: number
    timestamp: number
  }

  export async function benchmarkModel(
    modelId: string,
    engine: InferenceEngine
  ): Promise<ModelBenchmark> {
    const testPrompt = "Hello, world. This is a benchmark test."

    const startTime = Date.now()
    let firstTokenTime = 0
    let tokenCount = 0
    let totalTime = 0

    const stream = await engine.stream(modelId, testPrompt)

    for await (const chunk of stream) {
      const now = Date.now()
      if (firstTokenTime === 0) {
        firstTokenTime = now - startTime
      }
      tokenCount += chunk.tokens
    }

    totalTime = Date.now() - startTime

    const vramUsage = await engine.getVRAMUsage(modelId)

    return {
      modelId,
      engine: engine.id,
      prefillTokensPerSec: tokenCount / (firstTokenTime / 1000),
      decodeTokensPerSec: tokenCount / ((totalTime - firstTokenTime) / 1000),
      timeToFirstToken: firstTokenTime,
      totalVRAMGB: vramUsage.peakGB,
      peakVRAMGB: vramUsage.peakGB,
      timestamp: Date.now(),
    }
  }

  export async function warmBenchmark(modelId: string): Promise<ModelBenchmark> {
    // Run benchmark 3 times, return median
    const results = []
    for (let i = 0; i < 3; i++) {
      results.push(await benchmarkModel(modelId))
    }
    return results.sort((a, b) => a.decodeTokensPerSec - b.decodeTokensPerSec)[1]
  }
}
```

### 2. Inference Engine Scanner

```typescript
// src/engine/scanner.ts
export namespace EngineScanner {
  interface Engine {
    id: string
    name: string
    type: "ollama" | "vllm" | "lm-studio" | "textgen" | "custom"
    endpoint: string
    status: "running" | "stopped" | "error"
    models: Promise<EngineModel[]>
    capabilities: EngineCapabilities
  }

  interface EngineCapabilities {
    streaming: boolean
    functionCalling: boolean
    vision: boolean
    maxContext: number | "unknown"
    supportsWarmModels: boolean
    providesVRAMMetrics: boolean
  }

  export async function scanEngines(): Promise<Engine[]> {
    const engines: Engine[] = []

    // Try common ports and endpoints
    engines.push(await detectOllama())
    engines.push(await detectVLLM())
    engines.push(await detectLMStudio())
    engines.push(await detectTextGenWebUI())
    engines.push(await detectCustomEngines())

    return engines.filter(e => e.status === "running")
  }
}
```

#### Engine Detection

```typescript
async function detectOllama(): Promise<Engine> {
  const ENDPOINT = "http://localhost:11434"

  try {
    const response = await fetch(`${ENDPOINT}/api/tags`, {
      signal: AbortSignal.timeout(1000)
    })

    if (response.ok) {
      const data = await response.json()

      return {
        id: "ollama",
        name: "Ollama",
        type: "ollama",
        endpoint: ENDPOINT,
        status: "running",
        models: loadOllamaModels(data),
        capabilities: {
          streaming: true,
          functionCalling: true,
          vision: false,
          maxContext: "unknown",
          supportsWarmModels: true,
          providesVRAMMetrics: false,
        }
      }
    }
  } catch (err) {
    return createStoppedEngine("ollama")
  }
}

async function detectVLLM(): Promise<Engine> {
  const ENDPOINT = "http://localhost:8000"

  try {
    const response = await fetch(`${ENDPOINT}/v1/models`, {
      signal: AbortSignal.timeout(1000)
    })

    if (response.ok) {
      const data = await response.json()

      return {
        id: "vllm",
        name: "vLLM",
        type: "vllm",
        endpoint: ENDPOINT,
        status: "running",
        models: loadVLLMModels(data),
        capabilities: {
          streaming: true,
          functionCalling: true,
          vision: false,
          maxContext: "unknown",
          supportsWarmModels: true,
          providesVRAMMetrics: true,
        }
      }
    }
  } catch (err) {
    return createStoppedEngine("vllm")
  }
}
```

#### Engine Abstraction

```typescript
// src/engine/base.ts
export interface InferenceEngine {
  id: string
  name: string

  // Model discovery
  listModels(): Promise<Model[]>

  // Model state
  isModelLoaded(modelId: string): Promise<boolean>
  getLoadedModels(): Promise<string[]>

  // Inference
  stream(modelId: string, prompt: string): AsyncGenerator<StreamChunk>
  complete(modelId: string, prompt: string): Promise<string>

  // Model management
  loadModel(modelId: string): Promise<void>
  unloadModel(modelId: string): Promise<void>

  // Metrics
  getVRAMUsage(modelId: string): Promise<{currentGB: number, peakGB: number}>

  // Capabilities
  supportsCapability(capability: string): boolean
}

// Ollama implementation
export class OllamaEngine implements InferenceEngine {
  id = "ollama"
  name = "Ollama"

  async listModels(): Promise<Model[]> {
    const response = await fetch(`${this.endpoint}/api/tags`)
    const data = await response.json()
    return data.models.map(m => ({
      id: m.name,
      engine: this.id,
      sizeGB: m.details?.parameter_size,
      quantization: m.details?.quantization_level,
      contextWindow: m.details?.context_length,
      families: m.details?.families,
    }))
  }

  async stream(modelId: string, prompt: string): AsyncGenerator<StreamChunk> {
    const response = await fetch(`${this.endpoint}/api/generate`, {
      method: "POST",
      body: JSON.stringify({
        model: modelId,
        prompt,
        stream: true,
      })
    })

    const reader = response.body!.getReader()
    const decoder = new TextDecoder()

    while (true) {
      const { done, value } = await reader.read()
      if (done) break

      const chunk = JSON.parse(decoder.decode(value))
      if (chunk.done) break

      yield {
        tokens: chunk.response?.length || 0,
        text: chunk.response,
        done: false
      }
    }
  }

  async isModelLoaded(modelId: string): Promise<boolean> {
    const response = await fetch(`${this.endpoint}/api/ps`)
    const data = await response.json()
    return data.models.some((m: any) => m.name === modelId)
  }
}

// vLLM implementation
export class VLLMEngine implements InferenceEngine {
  id = "vllm"
  name = "vLLM"

  async listModels(): Promise<Model[]> {
    const response = await fetch(`${this.endpoint}/v1/models`)
    const data = await response.json()
    return data.data.map((m: any) => ({
      id: m.id,
      engine: this.id,
      contextWindow: m.max_model_len,
    }))
  }

  async stream(modelId: string, prompt: string): AsyncGenerator<StreamChunk> {
    const response = await fetch(`${this.endpoint}/v1/chat/completions`, {
      method: "POST",
      body: JSON.stringify({
        model: modelId,
        messages: [{ role: "user", content: prompt }],
        stream: true,
      })
    })

    for await (const line of response.body!.pipeThrough(new TextDecoderStream())) {
      const data = JSON.parse(line)
      if (data.choices?.[0]?.delta?.content) {
        yield {
          tokens: 1,
          text: data.choices[0].delta.content,
          done: false
        }
      }
    }
  }
}
```

### 3. Cloud Provider Scanner

```typescript
// src/cloud/scanner.ts
export namespace CloudScanner {
  interface Provider {
    id: string
    name: string
    type: "anthropic" | "openai" | "openrouter" | "together" | "runpod" | "lambda" | "vastai" | "custom"
    category: "cloud_gpu" | "commercial_api"
    status: "available" | "unavailable"
    models: Promise<CloudModel[]>
    capabilities: ProviderCapabilities
    costModel?: "per_token" | "per_hour"
  }

  export async function scanProviders(): Promise<Provider[]> {
    const providers: Provider[] = []

    // Scan for commercial API providers
    providers.push(await detectAnthropic())
    providers.push(await detectOpenAI())
    providers.push(await detectOpenRouter())
    providers.push(await detectTogetherAI())
    
    // Scan for cloud GPU providers
    providers.push(await detectRunPod())
    providers.push(await detectLambdaLabs())
    providers.push(await detectVastAI())
    
    providers.push(await detectCustomProviders())

    return providers.filter(p => p.status === "available")
  }
}
```

#### Provider Detection

```typescript
async function detectAnthropic(): Promise<Provider> {
  const apiKey = process.env.ANTHROPIC_API_KEY || await getAuth("anthropic")

  if (!apiKey) {
    return createUnavailableProvider("anthropic", "Anthropic", "No API key found")
  }

  try {
    // Test API with minimal request
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: {
        "x-api-key": apiKey,
        "anthropic-version": "2023-06-01"
      },
      body: JSON.stringify({
        model: "claude-3-haiku-20240307",
        max_tokens: 1,
        messages: [{ role: "user", content: "hi" }]
      }),
      signal: AbortSignal.timeout(5000)
    })

    if (response.ok) {
      return {
        id: "anthropic",
        name: "Anthropic",
        type: "anthropic",
        category: "commercial_api",
        status: "available",
        models: loadAnthropicModels(),
        capabilities: {
          streaming: true,
          functionCalling: true,
          vision: true,
          maxContext: 200000,
        },
        costModel: "per_token",
      }
    }
  } catch (err) {
    return createUnavailableProvider("anthropic", "Anthropic", "API test failed")
  }
}

async function detectOpenRouter(): Promise<Provider> {
  const apiKey = process.env.OPENROUTER_API_KEY || await getAuth("openrouter")

  if (!apiKey) {
    return createUnavailableProvider("openrouter", "OpenRouter", "No API key found")
  }

  try {
    const response = await fetch("https://openrouter.ai/api/v1/models", {
      headers: { "Authorization": `Bearer ${apiKey}` }
    })

    if (response.ok) {
      const data = await response.json()

      return {
        id: "openrouter",
        name: "OpenRouter",
        type: "openrouter",
        category: "commercial_api",
        status: "available",
        models: Promise.resolve(data.data.map((m: any) => ({
          id: m.id,
          provider: m.id.split("/")[0],
          contextWindow: m.context_length,
          pricing: m.pricing,
        }))),
        capabilities: {
          streaming: true,
          functionCalling: true,
          vision: m.architecture?.some((a: string) => a.includes("vision")),
          maxContext: "unknown"
        },
        costModel: "per_token",
      }
    }
  } catch (err) {
    return createUnavailableProvider("openrouter", "OpenRouter", "API test failed")
  }
}

async function detectRunPod(): Promise<Provider> {
  const apiKey = process.env.RUNPOD_API_KEY || await getAuth("runpod")

  if (!apiKey) {
    return createUnavailableProvider("runpod", "RunPod", "No API key found")
  }

  try {
    const response = await fetch("https://api.runpod.io/v2/endpoints", {
      headers: { "Authorization": `Bearer ${apiKey}` }
    })

    if (response.ok) {
      return {
        id: "runpod",
        name: "RunPod",
        type: "runpod",
        category: "cloud_gpu",
        status: "available",
        models: loadRunPodModels(),  // Load available model templates
        capabilities: {
          streaming: true,
          functionCalling: false,
          vision: false,
          maxContext: "model_dependent"
        },
        costModel: "per_hour",
      }
    }
  } catch (err) {
    return createUnavailableProvider("runpod", "RunPod", "API test failed")
  }
}

async function detectLambdaLabs(): Promise<Provider> {
  const apiKey = process.env.LAMBDA_API_KEY || await getAuth("lambda")

  if (!apiKey) {
    return createUnavailableProvider("lambda", "Lambda Labs", "No API key found")
  }

  try {
    const response = await fetch("https://cloud.lambdalabs.com/api/v1/instances", {
      headers: { "Authorization": `Bearer ${apiKey}` }
    })

    if (response.ok) {
      return {
        id: "lambda",
        name: "Lambda Labs",
        type: "lambda",
        category: "cloud_gpu",
        status: "available",
        models: loadLambdaModels(),
        capabilities: {
          streaming: true,
          functionCalling: false,
          vision: false,
          maxContext: "model_dependent"
        },
        costModel: "per_hour",
      }
    }
  } catch (err) {
    return createUnavailableProvider("lambda", "Lambda Labs", "API test failed")
  }
}

async function detectVastAI(): Promise<Provider> {
  const apiKey = process.env.VASTAI_API_KEY || await getAuth("vastai")

  if (!apiKey) {
    return createUnavailableProvider("vastai", "Vast.ai", "No API key found")
  }

  try {
    // Vast.ai uses a different auth model, check if we can list offers
    const response = await fetch("https://console.vast.ai/api/v0/bundles/", {
      headers: { "Authorization": `Bearer ${apiKey}` }
    })

    if (response.ok) {
      return {
        id: "vastai",
        name: "Vast.ai",
        type: "vastai",
        category: "cloud_gpu",
        status: "available",
        models: loadVastAIModels(),
        capabilities: {
          streaming: true,
          functionCalling: false,
          vision: false,
          maxContext: "model_dependent"
        },
        costModel: "per_hour",
      }
    }
  } catch (err) {
    return createUnavailableProvider("vastai", "Vast.ai", "API test failed")
  }
}
```

### 4. Universal Model Registry

```typescript
// src/registry/index.ts
export namespace Registry {
  interface Model {
    id: string
    engine: string // "ollama", "vllm", "anthropic", "runpod", etc.
    provider?: string // For cloud models
    type: "local" | "cloud" | "cloud_gpu" | "commercial_api"
    executionLocation: "local_edge" | "cloud_gpu" | "commercial_api"

    // Capabilities
    capabilities: Capability[]
    contextWindow: number | "unknown"

    // Performance (measured)
    benchmark?: Benchmark.ModelBenchmark

    // Metadata (inferred)
    sizeGB?: number
    quantization?: string
    families?: string[]
    costClass?: CostClass

    // Cost & Latency
    costPerMToken?: number  // For commercial APIs
    costPerHour?: number    // For cloud GPU
    avgLatencyMs?: number

    // State
    isLoaded?: boolean
    isWarm?: boolean
  }

  let state: RegistryState | null = null

  export async function initialize(): Promise<RegistryState> {
    if (state) return state

    const hardware = await HardwareDetector.detect()
    const engines = await EngineScanner.scanEngines()
    const providers = await CloudScanner.scanProviders()

    const models: Model[] = []

    // Load local models
    for (const engine of engines) {
      const engineModels = await engine.models
      models.push(...engineModels.map(m => ({
        ...m,
        type: "local" as const,
        executionLocation: determineExecutionLocation(m, hardware, "local_edge"),
        isLoaded: await engine.isModelLoaded(m.id),
      })))
    }

    // Load cloud GPU providers (RunPod, Lambda, VastAI)
    for (const provider of providers.filter(p => p.type === "cloud_gpu")) {
      const providerModels = await provider.models
      models.push(...providerModels.map(m => ({
        ...m,
        type: "cloud_gpu" as const,
        executionLocation: "cloud_gpu" as const,
      })))
    }

    // Load commercial API providers (Anthropic, OpenAI, etc.)
    for (const provider of providers.filter(p => p.type === "commercial_api")) {
      const providerModels = await provider.models
      models.push(...providerModels.map(m => ({
        ...m,
        type: "commercial_api" as const,
        executionLocation: "commercial_api" as const,
      })))
    }

    // Infer capabilities for all models
    for (const model of models) {
      model.capabilities = inferCapabilities(model)
      model.costClass = inferCostClass(model, hardware)
    }

    // Benchmark warm models
    const warmModels = models.filter(m => m.isLoaded && m.type === "local")
    for (const model of warmModels) {
      if (!model.benchmark) {
        model.benchmark = await Benchmark.warmBenchmark(model.id)
      }
    }

    state = {
      hardware,
      engines,
      providers,
      models,
      initializedAt: Date.now(),
    }

    return state
  }

  function determineExecutionLocation(
    model: any, 
    hardware: HardwareDetector.Hardware,
    defaultLocation: "local_edge" | "cloud_gpu" | "commercial_api"
  ): "local_edge" | "cloud_gpu" | "commercial_api" {
    // Determine based on model size and hardware capacity
    const modelSizeGB = model.sizeGB ?? 0
    const availableVRAM = hardware.gpu?.vramAvailableGB ?? 0

    if (modelSizeGB === 0) return defaultLocation

    // Rule of thumb: Need 1.2x model size for inference
    const requiredVRAM = modelSizeGB * 1.2

    if (requiredVRAM <= availableVRAM) {
      return "local_edge"
    } else if (modelSizeGB > 70) {
      return "cloud_gpu"  // Large models go to cloud GPU
    } else {
      return defaultLocation
    }
  }

  export async function get(): Promise<RegistryState> {
    if (!state) await initialize()
    return state
  }

  export async function listModels(filter?: Partial<Model>): Promise<Model[]> {
    const state = await get()
    let models = [...state.models]

    if (filter) {
      models = models.filter(m => {
        for (const [key, value] of Object.entries(filter)) {
          if ((m as any)[key] !== value) return false
        }
        return true
      })
    }

    return models
  }

  export async function getModel(id: string): Promise<Model | undefined> {
    const models = await listModels()
    return models.find(m => m.id === id)
  }
}
```

### 5. Adaptive Routing

```typescript
// src/router/adaptive.ts
export namespace AdaptiveRouter {
  export interface RoutingStrategy {
    name: string
    description: string
    canUse: (hardware: HardwareDetector.Hardware) => boolean
    defaultPreferences: RoutingConstraints
  }

  const STRATEGIES: RoutingStrategy[] = [
    {
      name: "high-end-gpu",
      description: "For developers with 24GB+ VRAM GPUs",
      canUse: (hw) => hw.gpu?.vramGB! >= 24 && hw.gpu?.vendor === "nvidia",
      defaultPreferences: {
        mode: "auto",
        preferLocal: true,
        useCloudForComplexTasks: true,
      }
    },
    {
      name: "mid-tier-gpu",
      description: "For developers with 8-16GB VRAM GPUs",
      canUse: (hw) => hw.gpu?.vramGB! >= 8 && hw.gpu?.vramGB! < 24,
      defaultPreferences: {
        mode: "auto",
        preferLocal: true,
        maxLocalSizeGB: 7,
        useCloudForLargeContext: true,
      }
    },
    {
      name: "consumer-gpu",
      description: "For developers with 4-8GB VRAM GPUs",
      canUse: (hw) => hw.gpu?.vramGB! >= 4 && hw.gpu?.vramGB! < 8,
      defaultPreferences: {
        mode: "auto",
        preferLocal: true,
        maxLocalSizeGB: 3,
        useCloudForCoding: true,
      }
    },
    {
      name: "apple-silicon",
      description: "For Apple Silicon Macs",
      canUse: (hw) => hw.gpu?.vendor === "apple",
      defaultPreferences: {
        mode: "auto",
        preferLocal: false, // Cloud is usually faster on M-series
        maxLocalSizeGB: 4,
      }
    },
    {
      name: "no-gpu",
      description: "For CPU-only systems",
      canUse: (hw) => hw.gpu === null,
      defaultPreferences: {
        mode: "cloud",
        preferLocal: false,
      }
    },
  ]

  export async function route(options: {
    task: string
    constraints?: Partial<RoutingConstraints>
    context?: TaskContext
  }): Promise<RoutingResult> {
    const registry = await Registry.get()
    const strategy = selectStrategy(registry.hardware)
    const constraints = mergeConstraints(
      strategy.defaultPreferences,
      options.constraints
    )

    const candidates = await filterCandidates(registry.models, constraints, options)
    const selected = rankCandidates(candidates, constraints, options.context)

    return {
      model: selected.model,
      engine: selected.engine,
      explanation: selected.explanation,
      executionLocation: selected.executionLocation,
      alternates: selected.alternates,
      estimatedCost: selected.estimatedCost,
      estimatedLatency: selected.estimatedLatency,
    }
  }

  function selectStrategy(hardware: HardwareDetector.Hardware): RoutingStrategy {
    for (const strategy of STRATEGIES) {
      if (strategy.canUse(hardware)) {
        return strategy
      }
    }
    return STRATEGIES[STRATEGIES.length - 1] // Default to no-gpu
  }

  async function filterCandidates(
    models: Model[],
    constraints: RoutingConstraints,
    options: any
  ): Promise<Model[]> {
    let candidates = [...models]

    // Filter by type (local/cloud)
    if (constraints.preferLocal) {
      candidates = candidates.filter(m => m.type === "local")
    }

    // Filter by size
    if (constraints.maxLocalSizeGB) {
      candidates = candidates.filter(m =>
        !m.sizeGB || m.sizeGB <= constraints.maxLocalSizeGB!
      )
    }

    // Filter by warm status
    if (constraints.preferWarm) {
      const warm = candidates.filter(m => m.isWarm)
      if (warm.length > 0) candidates = warm
    }

    // Filter by context window
    if (options.context?.estimatedTokens) {
      candidates = candidates.filter(m =>
        m.contextWindow === "unknown" ||
        (typeof m.contextWindow === "number" &&
         m.contextWindow >= options.context.estimatedTokens)
      )
    }

    // Filter by capabilities
    if (constraints.requiredCapabilities) {
      candidates = candidates.filter(m =>
        constraints.requiredCapabilities!.every(cap =>
          m.capabilities.includes(cap)
        )
      )
    }

    return candidates
  }

  function rankCandidates(
    candidates: Model[],
    constraints: RoutingConstraints,
    context?: TaskContext
  ): RankedCandidate {
    // Score each candidate
    const scored = candidates.map(model => {
      let score = 0

      // Warm model bonus
      if (model.isWarm) score += 50
      if (model.isLoaded) score += 30

      // Performance bonus (if benchmarked)
      if (model.benchmark) {
        score += model.benchmark.decodeTokensPerSec * 10
      }

      // Capability match bonus
      const inferredCaps = inferCapabilitiesFromTask(context?.task || "")
      const capabilityScore = model.capabilities.filter(c =>
        inferredCaps.includes(c)
      ).length
      score += capabilityScore * 20

      // Cost penalty
      if (model.costClass === "high") score -= 20
      if (model.costClass === "medium") score -= 10

      return { model, score }
    })

    // Sort by score
    scored.sort((a, b) => b.score - a.score)

    if (scored.length === 0) {
      throw new NoModelsMatchError(constraints)
    }

    return {
      model: scored[0].model,
      engine: scored[0].model.engine,
      explanation: generateExplanation(scored[0], constraints, context),
      executionLocation: scored[0].executionLocation,
      alternates: scored.slice(1, 4).map(s => ({
        model: s.model,
        tradeoff: generateTradeoffExplanation(scored[0], s),
        executionLocation: s.executionLocation,
      })),
      estimatedCost: scored[0].estimatedCost,
      estimatedLatency: scored[0].estimatedLatency,
    }
  }
}
```

### 6. Zero-Config Initialization

```typescript
// src/init/autoconfig.ts
export namespace AutoConfig {
  export async function initialize(): Promise<Config> {
    console.log("🔍 Detecting hardware...")
    const hardware = await HardwareDetector.detect()
    console.log(`   ${formatHardware(hardware)}`)

    console.log("🔍 Scanning for local inference engines...")
    const engines = await EngineScanner.scanEngines()
    console.log(`   Found ${engines.length} engines: ${engines.map(e => e.name).join(", ")}`)

    console.log("🔍 Scanning for cloud providers...")
    const providers = await CloudScanner.scanProviders()
    console.log(`   Found ${providers.length} providers: ${providers.map(p => p.name).join(", ")}`)

    console.log("📊 Building model registry...")
    await Registry.initialize()
    const models = await Registry.listModels()
    console.log(`   Discovered ${models.length} total models`)

    // Auto-generate optimal config
    const config = generateAutoConfig(hardware, engines, providers, models)

    console.log("✅ Auto-configuration complete!")
    console.log("\n" + formatConfigSummary(config))

    // Write config file
    await writeConfig(config)

    return config
  }

  function generateAutoConfig(
    hardware: HardwareDetector.Hardware,
    engines: Engine[],
    providers: CloudProvider[],
    models: Model[]
  ): Config {
    // Select optimal routing strategy
    const strategy = AdaptiveRouter.selectStrategy(hardware)

    // Determine warm model pool
    const warmModels = models
      .filter(m => m.isLoaded && m.type === "local")
      .sort((a, b) => (b.benchmark?.decodeTokensPerSec || 0) -
                       (a.benchmark?.decodeTokensPerSec || 0))
      .slice(0, 3) // Keep top 3 warm

    // Set budget
    const budget = providers.some(p => p.type === "anthropic" || p.type === "openai")
      ? 20  // $20/month if paid API available
      : 0   // Free tier only

    return {
      router: {
        enabled: true,
        mode: strategy.name,
        ...strategy.defaultPreferences,
        warmModels: {
          keepLoaded: warmModels.map(m => m.id),
        },
        maxMonthlyBudget: budget,
      },
      // Auto-generate agents based on available capabilities
      agent: generateAgents(models),
    }
  }
}
```

## Usage Examples

### Example 1: Developer with RTX 4090 (24GB VRAM)

```bash
$ opencode --auto-configure
🔍 Detecting hardware...
   NVIDIA GeForce RTX 4090 (24GB VRAM)
   24 CPU cores, 64GB RAM
🔍 Scanning for local inference engines...
   Found 1 engines: Ollama
📊 Building model registry...
   Discovered 12 total models
      • 8 local (Ollama)
      • 4 cloud (Anthropic, OpenRouter)
✅ Auto-configuration complete!

Routing Configuration:
  Strategy: high-end-gpu
  • Prefer local models: ✓
  • Use cloud for complex tasks: ✓
  • Max local model size: unlimited

Warm Models (keep loaded):
  • ollama/qwen2.5:7b (benchmarked: 45 tokens/sec)
  • ollama/deepseek-coder:6.7b (benchmarked: 52 tokens/sec)
  • ollama/llama3.1:8b (benchmarked: 38 tokens/sec)

Budget: $20/month

Wrote config to ~/.opencode/config.json
```

**Routing behavior:**
```
"Fix this bug" → ollama/qwen2.5:7b (warm, fast, free) ✅
"Plan architecture" → anthropic/claude-3.5-sonnet (complex reasoning) ✅ $0.01
"Write tests" → ollama/deepseek-coder:6.7b (coding-focused, free) ✅
"Review PR" → anthropic/claude-3-haiku (cheap, fast enough) ✅ $0.0005
"Large context task" → ollama/llama3.1:8b (128k context) ✅
```

### Example 2: Developer with M3 Max MacBook

```bash
$ opencode --auto-configure
🔍 Detecting hardware...
   Apple M3 Max (36GB unified memory)
   12 CPU cores, 36GB RAM
🔍 Scanning for local inference engines...
   Found 0 engines
🔍 Scanning for cloud providers...
   Found 2 providers: Anthropic, OpenAI
📊 Building model registry...
   Discovered 8 cloud models
✅ Auto-configuration complete!

Routing Configuration:
  Strategy: apple-silicon
  • Prefer local models: ✗ (cloud faster on M-series)
  • Max local model size: 4GB
  • Use cloud for: coding, reasoning

Budget: $20/month

Wrote config to ~/.opencode/config.json
```

**Routing behavior:**
```
"Write code" → anthropic/claude-3.5-sonnet (faster than local) ✅ $0.01
"Debug issue" → anthropic/claude-3-haiku (fast, cheap) ✅ $0.0005
"Summarize doc" → anthropic/claude-3-haiku (fast) ✅ $0.001
```

### Example 3: Developer with no GPU

```bash
$ opencode --auto-configure
🔍 Detecting hardware...
   No GPU detected
   8 CPU cores, 16GB RAM
🔍 Scanning for local inference engines...
   Found 0 engines
🔍 Scanning for cloud providers...
   Found 1 provider: OpenRouter
📊 Building model registry...
   Discovered 20 cloud models
✅ Auto-configuration complete!

Routing Configuration:
  Strategy: no-gpu
  • Prefer local models: ✗ (no local compute available)
  • All tasks routed to cloud

Budget: $10/month (OpenRouter free tier credits)

Wrote config to ~/.opencode/config.json
```

**Routing behavior:**
```
All tasks → OpenRouter models (auto-selects best price/performance)
```

### Example 4: Developer with P40s + Multiple Engines

```bash
$ opencode --auto-configure
🔍 Detecting hardware...
   2x NVIDIA Tesla P40 (48GB total VRAM)
   24 CPU cores, 128GB RAM
🔍 Scanning for local inference engines...
   Found 3 engines: Ollama, vLLM, LM Studio
📊 Building model registry...
   Discovered 25 total models
      • 18 local (Ollama: 8, vLLM: 6, LM Studio: 4)
      • 7 cloud (Anthropic, OpenRouter, OpenAI)
✅ Auto-configuration complete!

Routing Configuration:
  Strategy: high-end-gpu
  • Prefer local models: ✓
  • Use cloud for complex tasks: ✓
  • Warm model pool: 5 models

Warm Models (keep loaded):
  • ollama/qwen2.5:7b (60 tokens/sec, warm)
  • vllm/deepseek-coder:6.7b (58 tokens/sec, warm)
  • lm-studio/codestral:22b (35 tokens/sec, warm)
  • ollama/llama3.1:70b (28 tokens/sec, warm)
  • vllm/yi:34b (32 tokens/sec, warm)

Budget: $10/month (minimal cloud usage)

Agents configured:
  • local-coder (routing: local, prefer warm)
  • architect (routing: cloud for complex tasks)
  • reviewer (routing: auto)
  • debugger (routing: auto, execution location based on task complexity)

Wrote config to ~/.opencode/config.json
```

## Graceful Degradation

### Scenario: Ollama Crashes

```typescript
// Health monitoring
export namespace HealthMonitor {
  let engineHealth: Map<string, "healthy" | "degraded" | "down"> = new Map()

  export async function checkEngineHealth(engine: Engine): Promise<EngineHealth> {
    try {
      const start = Date.now()
      await engine.ping()
      const latency = Date.now() - start

      if (latency > 5000) {
        engineHealth.set(engine.id, "degraded")
        return { status: "degraded", latency }
      }

      engineHealth.set(engine.id, "healthy")
      return { status: "healthy", latency }
    } catch (err) {
      engineHealth.set(engine.id, "down")
      return { status: "down", error: err }
    }
  }

  export async function routeWithFallback(
    modelId: string,
    task: string
  ): Promise<RoutingResult> {
    const registry = await Registry.get()
    const model = await Registry.getModel(modelId)

    // Check engine health
    const engine = registry.engines.find(e => e.id === model!.engine)!
    const health = await checkEngineHealth(engine)

    if (health.status !== "healthy") {
      log.warn(`Engine ${engine.id} is ${health.status}, selecting alternate model`)

      // Find similar model on different engine
      const alternate = await findAlternateModel(model!, registry)

      if (alternate) {
        return {
          model: alternate,
          explanation: `Original engine ${engine.id} is ${health.status}, using alternate model ${alternate.id}`,
        }
      }
    }

    // Use original model
    return {
      model: model!,
      explanation: `Using ${model.id} on ${engine.id}`,
    }
  }
}
```

### Scenario: VRAM Exhaustion

```typescript
// Runtime VRAM monitoring
export namespace VRAMMonitor {
  export async function monitorInference(
    modelId: string,
    engine: InferenceEngine
  ): Promise<InferenceResult> {
    const vramStart = await engine.getVRAMUsage(modelId)

    const result = await engine.stream(modelId, prompt)
    const vramEnd = await engine.getVRAMUsage(modelId)

    // Check if VRAM exceeded
    if (vramEnd.peakGB > vramStart.availableGB) {
      log.error(`VRAM exceeded: ${vramEnd.peakGB}GB > ${vramStart.availableGB}GB`)

      // Auto-suggest smaller model
      const smallerModel = await findSmallerModel(modelId)

      if (smallerModel) {
        return {
          status: "retry_with_smaller",
          suggestion: smallerModel.id,
        }
      }
    }

    return {
      status: "success",
      result,
    }
  }
}
```

## Config as Preferences, Not Requirements

### Default (Zero Config)

```bash
$ opencode task "Fix this bug"
> No config found, auto-configuring...
> Detected: NVIDIA RTX 4090, Ollama running, Anthropic API key present
> Using optimal defaults for high-end GPU
> Selected: ollama/qwen2.5:7b (warm, fast, free)
> ...
```

### With Preferences

```jsonc
{
  "router": {
    "enabled": true,
    // Override auto-detected strategy
    "mode": "quality",

    // Override warm model selection
    "warmModels": {
      "keepLoaded": [
        "ollama/qwen2.5:14b"  // User prefers larger model
      ]
    },

    // Override budget
    "maxMonthlyBudget": 50
  }
}
```

### Minimal Config

```jsonc
{
  "router": {
    "enabled": true
    // Everything else auto-detected
  }
}
```

## Testing Across Configurations

```bash
# Simulate different hardware for testing
$ opencode --test-routing --simulate-gpu="24GB,nvidia"
> Strategy: high-end-gpu
> Would route: local models for 80%, cloud for 20%

$ opencode --test-routing --simulate-gpu="8GB,nvidia"
> Strategy: mid-tier-gpu
> Would route: local small models + cloud for complex

$ opencode --test-routing --simulate-gpu="none"
> Strategy: no-gpu
> Would route: 100% cloud

$ opencode --test-routing --simulate-platform="darwin"
> Strategy: apple-silicon
> Would route: cloud preferred (faster than local)
```

## Documentation Auto-Generation

```bash
# Generate personalized documentation
$ opencode --generate-docs
> Creating user guide for your setup...
>
> Your Configuration:
>   • Hardware: 2x NVIDIA P40 (48GB VRAM)
>   • Engines: Ollama, vLLM
>   • Models: 18 local, 7 cloud
>
> Routing Behavior:
>   • Simple tasks: Local warm models (qwen2.5:7b, deepseek:6.7b)
>   • Complex tasks: Local large models (codestral:22b, llama3.1:70b)
>   • Architecture: Cloud (claude-3.5-sonnet)
>
> Cost Expectations:
>   • Daily: ~$0.50-1.00 (cloud only)
>   • Monthly: ~$15-30
>
> Saved to: ~/.opencode/MY_SETUP.md
```

## Success Metrics

✅ **Works with zero config** - Auto-detects everything
✅ **Adapts to any hardware** - From M3 Max to P40s to nothing
✅ **Adapts to any engines** - Ollama, vLLM, LM Studio, etc.
✅ **Adapts to any providers** - Anthropic, OpenRouter, custom
✅ **Graceful degradation** - Engine failures handled automatically
✅ **Performance aware** - Uses benchmarks to route intelligently
✅ **Budget aware** - Respects spending limits
✅ **Privacy aware** - Respects local-only constraints
✅ **Config as preferences** - Never required, only for customization

## File Structure

```
packages/router-adaptive/
├── src/
│   ├── hardware/
│   │   ├── detector.ts
│   │   ├── benchmark.ts
│   │   └── platforms/
│   │       ├── linux.ts
│   │       ├── darwin.ts
│   │       └── windows.ts
│   ├── engine/
│   │   ├── scanner.ts
│   │   ├── base.ts
│   │   ├── ollama.ts
│   │   ├── vllm.ts
│   │   ├── lm-studio.ts
│   │   └── textgen.ts
│   ├── cloud/
│   │   ├── scanner.ts
│   │   ├── anthropic.ts
│   │   ├── openai.ts
│   │   ├── openrouter.ts
│   │   ├── runpod.ts
│   │   ├── lambda.ts
│   │   └── vastai.ts
│   ├── registry/
│   │   ├── index.ts
│   │   ├── model.ts
│   │   ├── execution-location.ts
│   │   └── capabilities.ts
│   ├── router/
│   │   ├── adaptive.ts
│   │   ├── codemap.ts            # NEW: CodeMap index query interface
│   │   ├── context-optimizer.ts  # NEW: Token reduction logic
│   │   ├── strategies/
│   │   ├── scoring.ts
│   │   └── alternates.ts
│   ├── monitor/
│   │   ├── health.ts
│   │   ├── vram.ts
│   │   └── metrics.ts
│   └── init/
│       ├── autoconfig.ts
│       └── docs.ts
└── package.json
```

This is a router that **morphs to whatever the developer has available**.
