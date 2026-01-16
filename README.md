# OpenCode Hybrid AI Bridge Research

**Research and planning documents for a hybrid edge AI + cloud orchestration system for the espace development team.**

---

## Overview

This repository contains comprehensive research, architecture specifications, and implementation planning for integrating **OpenCode** with a hybrid AI infrastructure combining:

- **Local Edge AI** (DGX Spark edge AI units running open models)
- **Cloud GPU Burst** (RunPod, Lambda Labs, Vast.ai for large models)
- **Commercial APIs** (Claude, GPT-4 for targeted use)

The goal is to provide an AI-powered coding assistant for a 4-developer team working on a .NET facility management application (517K LOC), with priorities on:
- **IP Protection & Vendor Independence**
- **Quality-Driven Routing** (not cost minimization)
- **Realistic Hybrid Architecture** (80-90% local edge, 10-20% commercial APIs)
- **Cost-Effective 3-Year TCO** (~$110K hybrid vs ~$128K commercial-only)

---

## 📋 Key Documents

### Executive Summary
- **[EXECUTIVE_SUMMARY_ESPACE.md](EXECUTIVE_SUMMARY_ESPACE.md)** ⭐ **START HERE**
  - Comprehensive business case and technical analysis
  - 4 hardware architecture options with cost breakdowns
  - DeepSeek-R1 671B analysis and emerging models strategy
  - Investment appreciation vs. SaaS comparison
  - 3-year cost projections

### Core Architecture & Routing
- **[ROUTING_BRAIN_PLAN.md](ROUTING_BRAIN_PLAN.md)**
  - Model selection and routing logic
  - Quality-driven, cost-aware decision framework
  - Execution location determination (local_edge, cloud_gpu, commercial_api)
  - Example configurations for all 4 hardware options
  
- **[ADAPTIVE_ROUTING_DESIGN.md](ADAPTIVE_ROUTING_DESIGN.md)**
  - Auto-discovery and adaptation system
  - Hardware detection and capability profiling
  - Universal model registry design
  - Cloud GPU provider integration (RunPod, Lambda, VastAI)
  - Graceful degradation strategies

### Orchestration & Agent Systems
- **[RELAY_ORCHESTRATION_SPEC.md](RELAY_ORCHESTRATION_SPEC.md)**
  - Ralph loop foundation (commit-based relay pattern)
  - Git as state boundary system
  - Stateless agent execution model
  
- **[ORCHESTRATION_FRAMEWORK_SPEC.md](ORCHESTRATION_FRAMEWORK_SPEC.md)**
  - Multi-stage routing pipeline
  - Human-in-the-loop (HITL) async-first design
  - Learning system integration
  - Metrics and observability
  - Execution location tracking

- **[ARCHITECTURE_REVISION_PLAN.md](ARCHITECTURE_REVISION_PLAN.md)**
  - Hybrid Ralph loop + multi-agent system design
  - Single vs multi-agent decision framework
  - Hardware infrastructure integration (4 options)

### Implementation & Strategy
- **[IMPLEMENTATION_STRATEGY.md](IMPLEMENTATION_STRATEGY.md)**
  - Phased hybrid approach (human + AI assistant)
  - 4-6 week timeline, $50-150 AI cost estimate
  - Specific tasks and success criteria per phase
  - DGX Spark hardware setup guidance
  
### Quality & Human Interaction
- **[QUALITY_VERIFICATION.md](QUALITY_VERIFICATION.md)** - Multi-stage quality checks
- **[HITL_STRATEGY.md](HITL_STRATEGY.md)** - Human-in-the-loop patterns
- **[RALPH_WIGGUM_LOOP.md](RALPH_WIGGUM_LOOP.md)** - Avoiding inappropriate HITL
- **[MIXTURE_OF_EXPERTS_CONSENSUS.md](MIXTURE_OF_EXPERTS_CONSENSUS.md)** - Multi-model consensus

### Research & Analysis
- **[autonomous-coding-agents-research.md](autonomous-coding-agents-research.md)**
  - Analysis of 15+ autonomous coding systems
  - OpenHands, Devin, Cursor, Claude Code, etc.
  
- **[multi_agent_analysis.md](multi_agent_analysis.md)**
  - Multi-agent vs single-agent trade-offs
  - OpenHands 77.6% SWE-bench performance analysis
  - Task-dependent architecture recommendations

- **[ARCHITECTURE_COMPARISON_RALPH_VS_SESSION.md](ARCHITECTURE_COMPARISON_RALPH_VS_SESSION.md)**
  - Deep comparison of architectural patterns
  - Led to Ralph loop pivot decision

### Additional Documents
- **[ORCHESTRATION_ANALYSIS.md](ORCHESTRATION_ANALYSIS.md)** - Production systems analysis
- **[ORCHESTRATION_INTEGRATION_PLAN.md](ORCHESTRATION_INTEGRATION_PLAN.md)** - Integration roadmap
- **[PROVIDER_INTERFACE_COMPARISON.md](PROVIDER_INTERFACE_COMPARISON.md)** - API patterns analysis
- **[ROUTING_USER_GUIDE.md](ROUTING_USER_GUIDE.md)** - End-user guide
- **[ROUTING_QUICK_REFERENCE.md](ROUTING_QUICK_REFERENCE.md)** - Developer reference
- **[IMPLEMENTATION_VS_RUNTIME_MODELS.md](IMPLEMENTATION_VS_RUNTIME_MODELS.md)** - Model selection guide

---

## 🎯 Key Decisions & Philosophy

### Design Philosophy
- **Model-Agnostic:** All models treated as equal options (no hardcoded preferences)
- **Quality-Driven:** Select best model based on quality → latency → availability → cost (in that order)
- **Commercial APIs for Limited, Targeted Use:** General preference for local models (IP protection, vendor independence, cost management), but commercial APIs are valid for critical tasks (10-20% realistic estimate)
- **Execution Location Matters:** Route based on model size and hardware capacity
- **Investment Appreciation:** Hardware gets better as open models improve (vs. SaaS stays flat)

### What We DON'T Do
- ❌ NO "primary vs. fallback" hierarchy
- ❌ NO "local first, cloud as fallback" logic
- ❌ NO "minimize commercial API cost at all costs"
- ❌ NO artificial avoidance of commercial APIs

### Hardware Architecture Options

**Option 1: Pure Edge AI** (3-8× DGX Spark, $9-24K)
- 100% on-prem, up to 236B models locally
- Minimal commercial API usage

**Option 2: Hybrid Edge + Cloud Burst** ⭐ **RECOMMENDED** (2-3× DGX Spark + cloud GPU rental, $6-9K + $100-300/mo)
- 80-90% work on local edge (up to 70B)
- Cloud GPU burst for 236B-671B models
- Commercial APIs for targeted use (10-20%)

**Option 3: Tiered (No 671B)** (2-3× DGX Spark, $6-9K)
- Local edge up to 236B
- Commercial APIs for critical tasks
- No cloud GPU burst

**Option 4: Smart Routing** (3× DGX Spark + advanced logic, $9K + $50-200/mo)
- Sophisticated routing across all locations
- Optimizes for quality, latency, cost per task

### Workload Tiers & Model Selection
- **0.5B-7B** (Interactive, 60-70%): Fast responses, local edge
- **7B-32B** (Moderate, 20-25%): Good quality, local edge
- **32B-70B** (Complex, 8-12%): High quality, local edge or cloud GPU
- **70B-236B** (Critical, 3-5%): Top-tier reasoning, cloud GPU or local (if hardware)
- **236B-671B** (Frontier, <2%): Best open models, cloud GPU
- **Commercial APIs** (Limited, 10-20%): Claude, GPT-4 for targeted use

### Cost Model (3-Year Projection)
- **Hybrid (Option 2):** ~$110K
- **Commercial-Only:** ~$128K (18% more expensive)
- **Key Insight:** Open models catching up (gap closing from 47 points → 2-7 points)
- **Investment Appreciation:** $5.7K+ savings as models improve

---

## 🚀 Quick Start

### 1. Read the Executive Summary
Start with **[EXECUTIVE_SUMMARY_ESPACE.md](EXECUTIVE_SUMMARY_ESPACE.md)** for complete context and business case.

### 2. Review Hardware Options
Understand the [4 hardware architecture options](EXECUTIVE_SUMMARY_ESPACE.md#hardware-architecture-options-detailed-analysis) and select the best fit for your team.

### 3. Understand Routing Brain
Read **[ROUTING_BRAIN_PLAN.md](ROUTING_BRAIN_PLAN.md)** to understand model selection logic and execution location determination.

### 4. Follow Implementation Strategy
Use **[IMPLEMENTATION_STRATEGY.md](IMPLEMENTATION_STRATEGY.md)** for phased implementation approach.

### 5. Make Hardware Decision
Select hardware architecture option based on:
- Budget constraints
- IP sensitivity requirements
- Workload characteristics (bursty vs. sustained)
- Vendor independence priorities

---

## 📊 Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                  Developer Environment                    │
│  • Hardware (DGX Spark edge AI units)                    │
│  • Local Engines (Ollama, vLLM, LM Studio)               │
│  • Cloud GPU (RunPod, Lambda, VastAI)                    │
│  • Commercial APIs (Anthropic, OpenAI)                   │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│               Discovery Layer                            │
│  ┌──────────────┐  ┌──────────────┐                 │
│  │  Hardware     │  │   Engines    │                 │
│  │  Detector    │  │  Scanner     │                 │
│  └──────────────┘  └──────────────┘                 │
│         │                    │                            │
│         └─────────┬────────┘                            │
│                   ▼                                     │
│         ┌─────────────────┐                              │
│         │  Capability    │                              │
│         │  Profiler      │                              │
│         │  + Execution   │                              │
│         │  Location      │                              │
│         │  Detector      │                              │
│         └─────────────────┘                              │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│           Universal Model Registry                        │
│  • All discovered models (local + cloud GPU + API)     │
│  • Measured performance                               │
│  • Inferred capabilities                              │
│  • Execution location tagging                         │
│  • Dynamic updates                                   │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│           Adaptive Router                                │
│  • Hardware-aware strategies                          │
│  • Quality-driven, cost-aware routing                 │
│  • Execution location selection                       │
│  • Alternate model ranking                           │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────┐
│         OpenCode / Application Layer                     │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```
opencode-hybrid-ai-bridge/
├── README.md                                   # This file
├── EXECUTIVE_SUMMARY_ESPACE.md                 # ⭐ Start here
│
├── Architecture & Routing/
│   ├── ROUTING_BRAIN_PLAN.md
│   ├── ADAPTIVE_ROUTING_DESIGN.md
│   ├── ARCHITECTURE_REVISION_PLAN.md
│   └── ARCHITECTURE_COMPARISON_RALPH_VS_SESSION.md
│
├── Orchestration & Agents/
│   ├── RELAY_ORCHESTRATION_SPEC.md
│   ├── ORCHESTRATION_FRAMEWORK_SPEC.md
│   ├── ORCHESTRATION_ANALYSIS.md
│   └── ORCHESTRATION_INTEGRATION_PLAN.md
│
├── Quality & Human Interaction/
│   ├── QUALITY_VERIFICATION.md
│   ├── HITL_STRATEGY.md
│   ├── RALPH_WIGGUM_LOOP.md
│   └── MIXTURE_OF_EXPERTS_CONSENSUS.md
│
├── Implementation/
│   ├── IMPLEMENTATION_STRATEGY.md
│   └── IMPLEMENTATION_VS_RUNTIME_MODELS.md
│
├── User Documentation/
│   ├── ROUTING_USER_GUIDE.md
│   └── ROUTING_QUICK_REFERENCE.md
│
└── Research & Analysis/
    ├── autonomous-coding-agents-research.md
    ├── multi_agent_analysis.md
    ├── PROVIDER_INTERFACE_COMPARISON.md
    └── musings.txt
```

---

## 🔑 Key Terminology

| Term | Definition |
|------|------------|
| **local_edge** | Models running on DGX Spark edge AI units (0.5B-236B depending on hardware) |
| **cloud_gpu** | Large models on cloud GPU rental (RunPod, Lambda, VastAI) for burst capacity |
| **commercial_api** | Claude, GPT-4, etc. from commercial providers (per-token pricing) |
| **execution location** | Where a model runs (local_edge, cloud_gpu, or commercial_api) |
| **alternate models** | Other viable options ranked by quality/cost/latency tradeoffs (not "fallbacks") |
| **quality-driven routing** | Select best model for task based on quality first, then latency, availability, cost |
| **workload tier** | Task classification by model size requirement (0.5B-7B, 7B-32B, etc.) |
| **DGX Spark** | NVIDIA edge AI unit with 128GB VRAM for running large models locally |

---

## 📈 Project Context

**Team:** 4 developers (3 senior + 1 junior), espace development  
**Codebase:** .NET facility management app, 517K LOC, <0.3% test coverage  
**Critical Need:** Vendor independence after Anthropic cut off OpenCode access  
**Timeline:** January 2026 (DeepSeek-R1 671B just released)  
**Workload:** Bursty (not sustained 24/7)  
**Autonomous Agents:** Latency tolerance (minutes OK for background jobs)

---

## ⏱️ Timeline & Status

- **Phase 0:** Planning & Research ✅ **COMPLETED** (Jan 16, 2026)
  - Executive summary finalized
  - All technical specs updated and aligned
  - 4 hardware architecture options evaluated
  - DeepSeek-R1 671B analysis completed
  - Inverse loop complete (specs aligned with exec summary)

- **Phase 1:** Hardware Decision & Setup ⏳ **NEXT**
  - Select hardware architecture option (recommend Option 2: Hybrid)
  - Procure DGX Spark units
  - Set up cloud GPU provider accounts (if applicable)
  - Benchmark model performance

- **Phase 2:** Core Implementation (4-6 weeks estimated)
  - Routing brain implementation
  - Hardware detection and model registry
  - OpenCode integration
  - Quality verification system

- **Phase 3:** Production Deployment
  - Team onboarding
  - Metrics collection and optimization
  - Learning system training
  - Continuous improvement

---

## 📖 Reading Order

### For Decision Makers
1. **[EXECUTIVE_SUMMARY_ESPACE.md](EXECUTIVE_SUMMARY_ESPACE.md)** - Business case and options
2. Hardware Architecture Options (lines 604-891 in exec summary)
3. Cost projections (lines 1196-1247 in exec summary)

### For Architects
1. **[EXECUTIVE_SUMMARY_ESPACE.md](EXECUTIVE_SUMMARY_ESPACE.md)** - Context
2. **[ROUTING_BRAIN_PLAN.md](ROUTING_BRAIN_PLAN.md)** - Routing design
3. **[ADAPTIVE_ROUTING_DESIGN.md](ADAPTIVE_ROUTING_DESIGN.md)** - Auto-discovery
4. **[ARCHITECTURE_REVISION_PLAN.md](ARCHITECTURE_REVISION_PLAN.md)** - Overall architecture

### For Implementers
1. **[IMPLEMENTATION_STRATEGY.md](IMPLEMENTATION_STRATEGY.md)** - Approach
2. **[ORCHESTRATION_INTEGRATION_PLAN.md](ORCHESTRATION_INTEGRATION_PLAN.md)** - Step-by-step
3. **[ROUTING_BRAIN_PLAN.md](ROUTING_BRAIN_PLAN.md)** - Technical details
4. **[ROUTING_QUICK_REFERENCE.md](ROUTING_QUICK_REFERENCE.md)** - During development

### For End Users
1. **[ROUTING_USER_GUIDE.md](ROUTING_USER_GUIDE.md)** - Agent configuration
2. **[ORCHESTRATION_ANALYSIS.md](ORCHESTRATION_ANALYSIS.md)** - Workflow examples

---

## 🎓 Key Learnings

1. **Quality-driven beats cost-minimization** - Select models based on task requirements, not just cost
2. **Commercial APIs aren't the enemy** - 10-20% usage is realistic and pragmatic
3. **Open models are rapidly improving** - Gap from 47 points → 2-7 points over 12-18 months
4. **Hardware appreciates, SaaS doesn't** - $5.7K+ additional savings as models improve
5. **Execution location matters** - local_edge, cloud_gpu, commercial_api have different characteristics
6. **DeepSeek-R1 is a game-changer** - 671B model competitive with Claude at fraction of cost (when self-hosted)
7. **Bursty workload enables cloud GPU** - Don't need 24/7 capacity, can rent for autonomous jobs
8. **IP protection drives hybrid** - Keep most work local, use cloud/commercial for critical tasks
9. **Vendor independence is valuable** - After Anthropic cutoff, can't rely on single provider
10. **HITL is critical but async-first** - 99.5% autonomous resolution possible with proper design

---

## 🚦 Current Status

**Status:** Planning Phase Complete ✅ (Jan 16, 2026)  
**Next Step:** Hardware decision and procurement  
**Recommendation:** Option 2 (Hybrid Edge + Cloud Burst)

---

## 📞 Support & Contributing

This is a research repository for the espace team. Updates should maintain consistency with:
- Executive summary decisions
- Architectural principles (quality-driven, model-agnostic)
- Terminology standards (execution location, alternates vs fallbacks)

---

## 📄 License

Proprietary - espace team internal research

---

## 🔗 Quick Links

- **Business Case:** [Executive Summary](EXECUTIVE_SUMMARY_ESPACE.md)
- **Hardware Options:** [Lines 604-891](EXECUTIVE_SUMMARY_ESPACE.md#hardware-architecture-options-detailed-analysis)
- **Cost Analysis:** [Lines 1196-1247](EXECUTIVE_SUMMARY_ESPACE.md#cost-calculations-3-year-projection)
- **Routing Design:** [Routing Brain Plan](ROUTING_BRAIN_PLAN.md)
- **Implementation:** [Implementation Strategy](IMPLEMENTATION_STRATEGY.md)

---

*Last Updated: January 16, 2026*  
*Repository: mattbaylor/opencode-hybrid-ai-bridge*
