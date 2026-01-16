# OpenCode Router Plugin: Large Project Orchestration Guide

## Quick Setup

```jsonc
// opencode.jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "auto",
    "defaultPrivacy": "allow_cloud"
  }
}
```

## Project Structure Best Practices

### Agent Configuration for Large Projects

```jsonc
{
  "agent": {
    "architect": {
      "description": "High-level planning, architecture design, system thinking",
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning", "planning"],
        "cost": "high_quality"
      },
      "permission": {
        "edit": "deny",
        "bash": {
          "git *": "allow",
          "ls *": "allow",
          "*": "ask"
        }
      }
    },

    "code-scout": {
      "description": "Fast exploration, finding files, understanding codebase",
      "routing": {
        "mode": "speed",
        "latency": "fast"
      },
      "permission": {
        "edit": "deny",
        "bash": {
          "ls *": "allow",
          "rg *": "allow",
          "find *": "allow",
          "*": "ask"
        }
      }
    },

    "implementer": {
      "description": "Write production code, implement features, handle refactors",
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"],
        "privacy": "allow_cloud"
      },
      "permission": {
        "edit": "allow",
        "bash": {
          "*": "allow"
        }
      }
    },

    "local-coder": {
      "description": "Fast local coding for simple changes and debugging",
      "routing": {
        "mode": "local",
        "privacy": "local_only",
        "capabilities": ["coding"]
      },
      "permission": {
        "edit": "allow",
        "bash": {
          "*": "allow"
        }
      }
    },

    "code-reviewer": {
      "description": "Review changes, catch bugs, suggest improvements",
      "routing": {
        "mode": "quality",
        "capabilities": ["reasoning", "coding"],
        "cost": "medium"
      }
    },

    "test-writer": {
      "description": "Write comprehensive tests, coverage analysis",
      "routing": {
        "mode": "auto",
        "capabilities": ["coding"],
        "privacy": "local_only" // Keep test data private
      }
    },

    "debugger": {
      "description": "Investigate issues, analyze errors, fix bugs",
      "routing": {
        "mode": "auto",
        "capabilities": ["coding", "reasoning"]
      }
    },

    "documenter": {
      "description": "Generate documentation, README files, API docs",
      "routing": {
        "mode": "speed",
        "capabilities": ["general"],
        "cost": "low"
      }
    }
  }
}
```

## Workflow Patterns

### Pattern 1: Feature Development Pipeline

```
1. architect → Plan the feature
   - Uses quality models (Claude 3.5 Sonnet / GPT-4)
   - High-level thinking, considers edge cases
   - Creates task breakdown

2. code-scout → Explore codebase
   - Uses fast models (Haiku / local Qwen)
   - Finds relevant files
   - Understands existing patterns

3. implementer → Write the code
   - Auto-routes to best coding model
   - Cloud for complex logic, local for simple changes
   - Writes production code

4. test-writer → Write tests
   - Routes to local models (privacy)
   - Generates comprehensive tests

5. code-reviewer → Review
   - Uses quality models for thorough review
   - Catches bugs, suggests improvements
```

**Example Prompt:**
```
I want to add a user authentication system. Use architect to plan it,
then code-scout to find related code, implementer to build it,
test-writer for tests, and code-reviewer for the final review.
```

### Pattern 2: Bug Investigation & Fix

```
1. code-scout → Find related code
   - Fast exploration of error location
   - Understand context

2. debugger → Investigate
   - Auto-routes based on task complexity
   - Local for simple bugs, cloud for complex ones
   - Analyzes error, proposes fix

3. local-coder → Apply fix
   - Routes to local model
   - Privacy-focused (no code leaves machine)

4. test-writer → Regression tests
   - Local model writes tests
   - Ensures bug doesn't recur
```

**Example Prompt:**
```
I'm getting this error: [paste error]. Use code-scout to find where it's happening,
debugger to understand why it's failing, local-coder to fix it, and test-writer to prevent regression.
```

### Pattern 3: Large Refactor

```
1. architect → Plan refactor
   - Quality model for complex planning
   - Considers system-wide impact

2. code-scout → Map dependencies
   - Fast model to traverse codebase
   - Builds dependency graph

3. implementer → Execute refactor
   - Auto-routes between local/cloud
   - Local for simple renames, cloud for logic changes

4. test-writer → Update tests
   - Local model for privacy

5. code-reviewer → Validate
   - Quality model reviews entire refactor
```

**Example Prompt:**
```
We need to refactor the payment system from monolith to microservices.
architect: plan the migration
code-scout: map all payment-related code
implementer: execute the refactor
test-writer: update all tests
code-reviewer: review the changes
```

### Pattern 4: Code Review PR

```
1. code-reviewer → Initial review
   - Quality model for thorough analysis
   - Checks correctness, security, performance

2. documenter → Suggest documentation updates
   - Fast model for doc generation

3. architect → Validate architecture
   - Ensures changes align with system design
```

**Example Prompt:**
```
Review this PR for a new API endpoint. code-reviewer: check for bugs and issues,
documenter: suggest docs updates, architect: ensure it fits system design.
```

## Task-Specific Routing Examples

### Simple Code Change

```
Use local-coder for:
- Small bug fixes
- Variable renames
- Adding logging
- Simple utility functions
```

### Complex Feature Implementation

```
Use implementer with auto routing:
- Multi-file changes
- New business logic
- Database schema changes
- API development
```

### Architecture Decisions

```
Use architect:
- System design
- Tech stack decisions
- Migration planning
- Performance optimization strategy
```

### Code Exploration

```
Use code-scout:
- "Find where X is used"
- "What files touch the database?"
- "Show me all API endpoints"
- "How does authentication work?"
```

## Commands for Orchestrated Workflows

### Feature Development Command

```markdown
<!-- command/feature.md -->
---
description: Develop a new feature with full workflow
subtask: true
---

Use this command to develop a new feature from start to finish.

1. architect: Create a detailed plan for {{ feature_name }}
   - Break down into subtasks
   - Consider edge cases
   - Estimate complexity

2. code-scout: Explore the codebase
   - Find related files
   - Understand existing patterns
   - Identify integration points

3. implementer: Build the feature
   - Write production code
   - Follow existing patterns
   - Add error handling

4. test-writer: Write comprehensive tests
   - Unit tests
   - Integration tests
   - Edge case tests

5. code-reviewer: Review the implementation
   - Check for bugs
   - Suggest improvements
   - Validate architecture

Feature: {{ feature_name }}
```

### Bug Fix Command

```markdown
<!-- command/fix.md -->
---
description: Debug and fix a bug systematically
subtask: true
---

Use this command to investigate and fix bugs.

1. code-scout: Find the bug
   - Locate the error in code
   - Understand the context
   - Find related code

2. debugger: Investigate the bug
   - Analyze the error
   - Identify root cause
   - Propose fix

3. local-coder: Fix the bug
   - Apply the fix
   - Keep changes minimal

4. test-writer: Add regression tests
   - Write tests for the fix
   - Ensure it doesn't recur

Error: {{ error_message }}
```

### Refactor Command

```markdown
<!-- command/refactor.md -->
---
description: Refactor code with validation
subtask: true
---

Use this command to safely refactor code.

1. architect: Plan the refactor
   - Analyze impact
   - Design new structure
   - Identify risks

2. code-scout: Map dependencies
   - Find all affected files
   - Build dependency graph
   - Identify consumers

3. implementer: Execute refactor
   - Apply changes
   - Maintain behavior
   - Update imports

4. test-writer: Update tests
   - Adapt existing tests
   - Add new tests if needed

5. code-reviewer: Validate
   - Check for regressions
   - Verify architecture

Refactor: {{ refactor_description }}
```

## Privacy & Cost Management

### Privacy-First Configuration

```jsonc
{
  "router": {
    "defaultPrivacy": "local_only"
  },
  "agent": {
    "implementer": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    }
  }
}
```

**Use when:**
- Working on proprietary code
- Under NDA
- Security-sensitive projects
- Compliance requirements

### Cost-Optimized Configuration

```jsonc
{
  "router": {
    "defaultMode": "auto",
    "defaultCost": "low"
  },
  "agent": {
    "implementer": {
      "routing": {
        "mode": "auto",
        "cost": "medium" // Balance quality and cost
      }
    },
    "code-reviewer": {
      "routing": {
        "mode": "quality",
        "cost": "low" // Still use quality routing but prefer cheaper models
      }
    }
  }
}
```

**Use when:**
- Large team usage
- Daily development
- Frequent iterations

### Quality-First Configuration

```jsonc
{
  "router": {
    "defaultMode": "quality"
  },
  "agent": {
    "architect": {
      "routing": {
        "mode": "quality",
        "cost": "high_quality"
      }
    }
  }
}
```

**Use when:**
- Critical features
- Architecture decisions
- Production deployments
- Security reviews

## Debugging Routing Decisions

### Check What Model Was Used

```bash
# View the last routing decision
opencode router history | tail -5

# Show why a model was selected
opencode router stats --model anthropic/claude-3.5-sonnet
```

### Force a Specific Model (Override Routing)

```jsonc
{
  "agent": {
    "implementer": {
      "model": "anthropic/claude-3.5-sonnet" // Explicit = no routing
    }
  }
}
```

**Use when:**
- Testing specific model behavior
- Known good model for specific task
- Debugging routing issues

### Debug Mode

```jsonc
{
  "router": {
    "enabled": true,
    "debug": true
  }
}
```

Shows detailed logs:
```
[router] Task: "Implement user authentication"
[router] Inferred task type: coding
[router] Constraints: { mode: auto, privacy: allow_cloud }
[router] Filtered 15 models for coding capability
[router] Selected: anthropic/claude-3.5-sonnet
[router] Reasoning: Selected based on auto mode, optimized for coding
[router] Fallbacks: anthropic/claude-3-haiku, ollama/qwen2.5:7b
```

## Performance Tips

### Speed Up Iteration Cycles

```jsonc
{
  "agent": {
    "implementer": {
      "routing": {
        "mode": "speed",
        "latency": "fast"
      }
    }
  }
}
```

**Good for:**
- Rapid prototyping
- Quick iterations
- Feature flags

### Use Local Models for Privacy & Speed

```jsonc
{
  "agent": {
    "local-coder": {
      "routing": {
        "mode": "local",
        "privacy": "local_only"
      }
    }
  }
}
```

**Best for:**
- Simple code changes
- Bug fixes
- Utility functions
- Test writing

### Cloud Models for Complex Tasks

Let auto-routing decide:
- Complex business logic
- Architecture planning
- Code reviews
- Security analysis

## Common Mistakes to Avoid

### ❌ Don't: Disable Routing for All Agents

```jsonc
{
  "router": {
    "enabled": false
  }
}
```

**Why:** Loses all benefits of intelligent model selection

### ✅ Do: Use Per-Agent Routing Control

```jsonc
{
  "agent": {
    "code-scout": {
      "routing": {
        "enabled": true,
        "mode": "speed"
      }
    }
  }
}
```

### ❌ Don't: Always Use Quality Mode

```jsonc
{
  "agent": {
    "code-scout": {
      "routing": {
        "mode": "quality" // Overkill for exploration
      }
    }
  }
}
```

**Why:** Slow and expensive for simple tasks

### ✅ Do: Match Mode to Task Complexity

```jsonc
{
  "agent": {
    "code-scout": { "routing": { "mode": "speed" } }, // Fast exploration
    "architect": { "routing": { "mode": "quality" } } // Deep thinking
  }
}
```

### ❌ Don't: Ignore Privacy Constraints

```jsonc
{
  "router": {
    "defaultPrivacy": "allow_cloud" // Sends everything to cloud
  }
}
```

**Why:** May violate policies or NDA

### ✅ Do: Set Privacy per-Agent

```jsonc
{
  "agent": {
    "implementer": {
      "routing": {
        "privacy": "allow_cloud" // OK for non-sensitive code
      }
    },
    "test-writer": {
      "routing": {
        "privacy": "local_only" // Keep test data local
      }
    }
  }
}
```

## Monitoring & Optimization

### Track Router Performance

```bash
# View routing statistics
opencode router stats

# See which models are most used
opencode router stats --by-model

# View success rate per model
opencode router stats --by-success-rate
```

### Optimize Based on Patterns

After a week of usage:

```bash
# Identify common tasks
opencode router history | grep "Selected:" | sort | uniq -c

# See if certain models are underperforming
opencode router stats --failures
```

Adjust config based on patterns:

```jsonc
{
  "modelMetadata": {
    "ollama/qwen2.5:7b": {
      "strengths": ["excellent at code", "very fast"],
      "weaknesses": ["limited reasoning", "small context"]
    }
  }
}
```

## Example Full Project Config

```jsonc
{
  "router": {
    "enabled": true,
    "defaultMode": "auto",
    "defaultPrivacy": "allow_cloud",
    "modelMetadata": {
      "anthropic/claude-3.5-sonnet": {
        "capabilities": ["reasoning", "coding", "vision"],
        "strengths": ["best for complex reasoning", "excellent at code"],
        "costClass": "high"
      },
      "anthropic/claude-3-haiku": {
        "capabilities": ["general", "coding"],
        "strengths": ["fast", "cost-effective"],
        "costClass": "low"
      },
      "ollama/qwen2.5:7b": {
        "capabilities": ["coding", "general"],
        "strengths": ["free", "fast", "good at code"],
        "privacy": "local_only"
      }
    }
  },

  "agent": {
    "architect": {
      "description": "System design and architecture",
      "routing": { "mode": "quality", "cost": "high_quality" }
    },
    "code-scout": {
      "description": "Fast codebase exploration",
      "routing": { "mode": "speed", "latency": "fast" }
    },
    "implementer": {
      "description": "Feature implementation",
      "routing": { "mode": "auto", "capabilities": ["coding"] }
    },
    "debugger": {
      "description": "Bug investigation and fixing",
      "routing": { "mode": "auto", "capabilities": ["coding", "reasoning"] }
    },
    "test-writer": {
      "description": "Test generation",
      "routing": { "mode": "local", "privacy": "local_only" }
    },
    "code-reviewer": {
      "description": "Code review and validation",
      "routing": { "mode": "quality", "cost": "medium" }
    }
  }
}
```

## Quick Reference Card

| Agent | Best For | Routing Mode | Privacy |
|-------|----------|--------------|---------|
| architect | Planning, design | quality | allow_cloud |
| code-scout | Exploration | speed | allow_cloud |
| implementer | Features | auto | allow_cloud |
| local-coder | Simple changes | local | local_only |
| debugger | Bug fixing | auto | allow_cloud |
| test-writer | Tests | local | local_only |
| code-reviewer | Reviews | quality | allow_cloud |
| documenter | Docs | speed | allow_cloud |

## Getting Help

```bash
# See what models are available
opencode models

# Check router status
opencode router status

# View documentation
opencode --help router
```
