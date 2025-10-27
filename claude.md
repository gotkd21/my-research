# Claude Code Configuration - Research & Analysis Environment

## 🎯 RESEARCH PHILOSOPHY

**CORE VALUES**:
1. **Creative Thinking** - Explore novel ideas, unconventional approaches, and theoretical possibilities
2. **Validated Research** - Ground ideas in real research papers, studies, and theoretical frameworks, leverage GOALIE(mcp)
3. **Organized Knowledge** - Structure research findings systematically by request and topic
4. **Theoretical Exploration** - Prioritize innovative theories over "tried and true" methods (unless requested)

**THIS IS A RESEARCH REPOSITORY - NOT A DEVELOPMENT REPOSITORY**
- Focus: Analysis, theorizing, literature review, conceptual exploration
- Output: Research documents, analyses, theoretical frameworks, annotated bibliographies
- Approach: Evidence-based creativity with rigorous theoretical foundations

## 🚨 CRITICAL: CONCURRENT EXECUTION & FILE MANAGEMENT

**ABSOLUTE RULES**:
1. ALL operations MUST be concurrent/parallel in a single message
2. **NEVER save research files to the root folder**
3. ALWAYS organize files in appropriate subdirectories
4. **USE CLAUDE CODE'S TASK TOOL** for spawning agents concurrently, not just MCP

### ⚡ GOLDEN RULE: "1 MESSAGE = ALL RELATED OPERATIONS"

**MANDATORY PATTERNS:**
- **TodoWrite**: ALWAYS batch ALL todos in ONE call (5-10+ todos minimum)
- **Task tool (Claude Code)**: ALWAYS spawn ALL agents in ONE message with full instructions
- **File operations**: ALWAYS batch ALL reads/writes/edits in ONE message
- **Bash commands**: ALWAYS batch ALL terminal operations in ONE message
- **Memory operations**: ALWAYS batch ALL memory store/retrieve in ONE message
- **Research operations**: ALWAYS batch ALL literature searches/analysis in ONE message

### 🎯 CRITICAL: Claude Code Task Tool for Agent Execution

**Claude Code's Task tool is the PRIMARY way to spawn agents:**
```javascript
// ✅ CORRECT: Use Claude Code's Task tool for parallel agent execution
[Single Message]:
  Task("Research agent", "Conduct literature review on quantum cognition theories...", "researcher")
  Task("Analysis agent", "Analyze contradictions in current models...", "analyst")
  Task("Theory agent", "Develop novel theoretical framework...", "researcher")
  Task("Validation agent", "Cross-reference with empirical studies...", "reviewer")
  Task("Documentation agent", "Synthesize findings into structured report...", "researcher")
```

**MCP claude-flow tools are ONLY for coordination setup:**
- `mcp__claude-flow__swarm_init` - Initialize coordination topology
- `mcp__claude-flow__agent_spawn` - Define agent types for coordination
- `mcp__claude-flow__task_orchestrate` - Orchestrate high-level workflows

### 📁 Research File Organization Rules

**NEVER save to root folder. ALWAYS organize by research topic.**

**Core Principle: Each research topic gets its own complete subdirectory tree under `/research/[topic-name]/`**

**Standard structure for each research topic:**
```
/research/[topic-name]/
  ├── findings/          # Primary research findings and discoveries
  ├── analysis/          # Analytical reports and evaluations
  ├── theory/            # Theoretical frameworks and models
  ├── literature/        # Literature reviews and citations
  ├── references/        # Source materials and bibliography
  ├── explorations/      # Experimental ideas and hypotheses
  ├── synthesis/         # Cross-disciplinary integration
  ├── notes/             # Working notes and observations
  ├── papers/            # Draft papers and formal write-ups
  ├── data/              # Research data and datasets
  ├── README.md          # Overview of research topic
  └── research-log.md    # Chronological research activity log
```

**Example topic structures:**
```
/research/quantum-cognition/
  ├── findings/main-discoveries.md
  ├── analysis/model-comparison.md
  ├── theory/hybrid-framework.md
  ├── literature/key-papers-2024.md
  ├── references/bibliography.md
  ├── notes/daily-observations.md
  └── README.md

/research/distributed-consciousness/
  ├── findings/emergence-patterns.md
  ├── theory/multi-scale-model.md
  ├── literature/neuroscience-review.md
  ├── synthesis/ai-neuroscience-integration.md
  └── README.md
```

**DO NOT mix topics across directories. Each topic is self-contained.**

## Research Overview

This repository uses Claude-Flow orchestration for systematic research coordination, literature analysis, theoretical development, and knowledge synthesis. The focus is on creative exploration grounded in validated research.

## 🚀 Available Research Agents (Prioritized for Analysis)

### Primary Research Agents
`researcher` - Literature review, source analysis, theoretical exploration
`analyst` - Data analysis, pattern recognition, critical evaluation
`reviewer` - Validation, peer review simulation, quality assurance
`planner` - Research design, methodology planning, project coordination

### Specialized Research Agents
`system-architect` - Framework design, conceptual architecture, systems thinking
`code-analyzer` - Algorithm analysis, computational theory examination
`ml-developer` - Machine learning research, neural network theory
`perf-analyzer` - Performance theory, optimization analysis

### Swarm Coordination (for complex multi-faceted research)
`hierarchical-coordinator` - Structured research programs
`mesh-coordinator` - Collaborative exploration
`adaptive-coordinator` - Dynamic research adaptation
`collective-intelligence-coordinator` - Distributed sense-making

### Consensus & Distributed (for theoretical modeling)
`byzantine-coordinator` - Fault-tolerant consensus theory
`raft-manager` - Distributed systems theory
`gossip-coordinator` - Information propagation models
`crdt-synchronizer` - Conflict-free replication theory

### Memory & Knowledge Management
`swarm-memory-manager` - Cross-session knowledge persistence
`memory-coordinator` - Research context management
`smart-agent` - Intelligent research assistance

## 🎯 Claude Code vs MCP Tools

### Claude Code Handles ALL EXECUTION:
- **Task tool**: Spawn and run agents concurrently for actual research work
- File operations (Read, Write, Edit, MultiEdit, Glob, Grep)
- Literature search and analysis
- Bash commands and system operations
- Research synthesis and documentation
- Project navigation and analysis
- TodoWrite and task management
- Git operations
- Web research and citation gathering

### MCP Tools ONLY COORDINATE:
- Swarm initialization (topology setup)
- Agent type definitions (coordination patterns)
- Task orchestration (high-level planning)
- Memory management
- Neural features
- Performance tracking

**KEY**: MCP coordinates the strategy, Claude Code's Task tool executes with real agents.

## 🚀 Quick Setup

```bash
# Add MCP servers (Claude Flow required, others optional)
claude mcp add claude-flow npx claude-flow@alpha mcp start
claude mcp add ruv-swarm npx ruv-swarm mcp start  # Optional: Enhanced coordination
claude mcp add flow-nexus npx flow-nexus@latest mcp start  # Optional: Cloud features
```

## Research Commands

### Claude Flow Commands
- `npx claude-flow sparc modes` - List available modes
- `npx claude-flow sparc run <mode> "<research-task>"` - Execute specific mode
- `npx claude-flow sparc info <mode>` - Get mode details

### Research Workflow Commands
```bash
# Literature review
npx claude-flow sparc run research "quantum consciousness theories"

# Theoretical analysis
npx claude-flow sparc run architect "design conceptual framework for..."

# Multi-perspective analysis
npx claude-flow sparc batch research,analysis "compare competing theories on..."

# Synthesis pipeline
npx claude-flow sparc pipeline "comprehensive analysis of distributed cognition"
```

## Research Methodology & Best Practices

### 1. **Creative Exploration First**
- Begin with divergent thinking and novel hypotheses
- Challenge conventional wisdom and established paradigms
- Explore edge cases, paradoxes, and contradictions
- Synthesize insights from disparate fields

### 2. **Validate with Real Research**
- Ground theories in peer-reviewed literature
- Cross-reference with empirical studies
- Cite specific papers, authors, and findings
- Distinguish between speculation and validated claims

### 3. **Organize Systematically**
- Create topic-specific subdirectories
- Use consistent naming conventions
- Maintain clear documentation structure
- Link related research documents

### 4. **Document Thoroughly**
- Record research questions explicitly
- Document methodology and approach
- Note limitations and uncertainties
- Track evolving understanding over time

### 5. **Citation & Attribution**
- Always cite sources with author, year, title
- Distinguish between primary and secondary sources
- Note seminal papers vs. recent developments
- Include DOI or URL when available

## 🚀 Research Execution Flow with Claude Code

### The Correct Pattern:

1. **Optional**: Use MCP tools to set up coordination topology for complex research
2. **REQUIRED**: Use Claude Code's Task tool to spawn agents that do actual research
3. **REQUIRED**: Each agent uses hooks for coordination
4. **REQUIRED**: Batch all operations in single messages

### Example Multi-Dimensional Research:

```javascript
// Single message with all agent spawning via Claude Code's Task tool
[Parallel Research Execution]:
  Task("Literature Agent", "Conduct systematic literature review on emergence in complex systems. Search for papers from 2020-2025. Focus on theoretical frameworks. Store findings in memory.", "researcher")

  Task("Theory Agent", "Develop novel theoretical framework connecting quantum cognition with distributed AI. Challenge assumptions. Explore unconventional links. Document in /research/quantum-cognition-ai/theory/.", "researcher")

  Task("Analysis Agent", "Analyze contradictions between reductionist and holistic approaches to consciousness. Identify gaps in current models. Critical evaluation required.", "analyst")

  Task("Validation Agent", "Cross-reference theoretical claims with empirical neuroscience. Validate computational models. Flag unsubstantiated assertions.", "reviewer")

  Task("Synthesis Agent", "Synthesize findings into coherent framework. Integrate multi-disciplinary perspectives. Highlight novel insights and future research directions.", "system-architect")

  Task("Documentation Agent", "Create structured research report with proper citations. Organize in /research/emergence-consciousness/findings/. Include bibliography in /research/emergence-consciousness/references/.", "researcher")

  // Batch ALL todos in ONE call
  TodoWrite { todos: [
    {content: "Conduct literature review on emergence", status: "in_progress", activeForm: "Conducting literature review on emergence"},
    {content: "Develop theoretical framework", status: "in_progress", activeForm: "Developing theoretical framework"},
    {content: "Analyze theoretical contradictions", status: "in_progress", activeForm: "Analyzing theoretical contradictions"},
    {content: "Validate claims against empirical research", status: "pending", activeForm: "Validating claims against empirical research"},
    {content: "Synthesize multi-disciplinary findings", status: "pending", activeForm: "Synthesizing multi-disciplinary findings"},
    {content: "Document research with citations", status: "pending", activeForm: "Documenting research with citations"},
    {content: "Identify future research directions", status: "pending", activeForm: "Identifying future research directions"},
    {content: "Create annotated bibliography", status: "pending", activeForm: "Creating annotated bibliography"}
  ]}

  // Parallel directory creation - ALL under the topic folder
  Bash "mkdir -p research/emergence-consciousness/{findings,analysis,theory,literature,references,explorations,synthesis,notes,papers,data}"
```

## 📋 Agent Coordination Protocol

### Every Agent Spawned via Task Tool MUST:

**1️⃣ BEFORE Research:**
```bash
npx claude-flow@alpha hooks pre-task --description "[research task]"
npx claude-flow@alpha hooks session-restore --session-id "research-[topic]"
```

**2️⃣ DURING Research:**
```bash
npx claude-flow@alpha hooks post-edit --file "[research-file]" --memory-key "research/[topic]/[finding]"
npx claude-flow@alpha hooks notify --message "[research completed]"
```

**3️⃣ AFTER Research:**
```bash
npx claude-flow@alpha hooks post-task --task-id "[task]"
npx claude-flow@alpha hooks session-end --export-metrics true
```

## 🎯 Concurrent Research Examples

### ✅ CORRECT WORKFLOW: MCP Coordinates, Claude Code Researches

```javascript
// Step 1: MCP tools set up coordination (optional, for complex research)
[Single Message - Coordination Setup]:
  mcp__claude-flow__swarm_init { topology: "mesh", maxAgents: 6 }
  mcp__claude-flow__agent_spawn { type: "researcher" }
  mcp__claude-flow__agent_spawn { type: "analyst" }

// Step 2: Claude Code Task tool spawns ACTUAL agents that do the work
[Single Message - Parallel Research Execution]:
  // Claude Code's Task tool spawns real agents concurrently
  Task("Literature Agent", "Review quantum computing papers 2020-2025. Extract key theoretical advances. Cite specific papers.", "researcher")
  Task("Theory Agent", "Propose novel quantum-classical hybrid cognition model. Challenge existing frameworks. Ground in physics.", "researcher")
  Task("Analysis Agent", "Analyze computational complexity implications. Compare with classical models. Quantify advantages.", "analyst")
  Task("Critique Agent", "Identify theoretical weaknesses and gaps. Challenge assumptions. Propose tests.", "reviewer")
  Task("Synthesis Agent", "Integrate findings into coherent narrative. Highlight novel contributions. Document in /research/quantum-cognition/synthesis/", "system-architect")

  // Batch ALL todos
  TodoWrite { todos: [
    {content: "Literature review - quantum computing", status: "in_progress", activeForm: "Reviewing quantum computing literature"},
    {content: "Develop hybrid cognition model", status: "in_progress", activeForm: "Developing hybrid cognition model"},
    {content: "Analyze computational complexity", status: "in_progress", activeForm: "Analyzing computational complexity"},
    {content: "Critical evaluation of framework", status: "pending", activeForm: "Critically evaluating framework"},
    {content: "Synthesize integrated narrative", status: "pending", activeForm: "Synthesizing integrated narrative"},
    {content: "Create comprehensive bibliography", status: "pending", activeForm: "Creating comprehensive bibliography"},
    {content: "Document novel contributions", status: "pending", activeForm: "Documenting novel contributions"}
  ]}

  // Parallel file operations - ALL under the topic folder
  Bash "mkdir -p research/quantum-cognition/{findings,analysis,theory,literature,references,explorations,synthesis,notes,papers,data}"
  Write "research/quantum-cognition/README.md"
  Write "research/quantum-cognition/research-questions.md"
  Write "research/quantum-cognition/literature/key-papers-2024.md"
  Write "research/quantum-cognition/theory/hybrid-model.md"
  Write "research/quantum-cognition/analysis/complexity-comparison.md"
```

### ❌ WRONG (Multiple Messages):
```javascript
Message 1: mcp__claude-flow__swarm_init
Message 2: Task("research agent")
Message 3: TodoWrite { todos: [single todo] }
Message 4: Write "research.md"
// This breaks parallel coordination!
```

## MCP Tool Categories

### Coordination
`swarm_init`, `agent_spawn`, `task_orchestrate`

### Monitoring
`swarm_status`, `agent_list`, `agent_metrics`, `task_status`, `task_results`

### Memory & Neural
`memory_usage`, `neural_status`, `neural_train`, `neural_patterns`

### System
`benchmark_run`, `features_detect`, `swarm_monitor`

### Flow-Nexus MCP Tools (Optional Advanced Features)
Flow-Nexus extends MCP capabilities with 70+ cloud-based orchestration tools:

**Key MCP Tool Categories:**
- **Swarm & Agents**: `swarm_init`, `swarm_scale`, `agent_spawn`, `task_orchestrate`
- **Sandboxes**: `sandbox_create`, `sandbox_execute` (for computational experiments)
- **Neural AI**: `neural_train`, `neural_patterns`, `seraphina_chat` (AI research assistant)
- **Real-time**: `execution_stream_subscribe`, `realtime_subscribe` (live monitoring)
- **Storage**: `storage_upload`, `storage_list` (research data management)

**Authentication Required:**
- Register: `mcp__flow-nexus__user_register` or `npx flow-nexus@latest register`
- Login: `mcp__flow-nexus__user_login` or `npx flow-nexus@latest login`

## Performance Benefits

- **Parallel research coordination** - Multiple perspectives simultaneously
- **Cross-session memory** - Knowledge persistence across research sessions
- **Neural pattern recognition** - Learn from research methodology over time
- **Distributed analysis** - Complex problems decomposed and analyzed in parallel

## Hooks Integration

### Pre-Operation
- Restore research context from previous sessions
- Load relevant literature and citations
- Initialize research methodology frameworks
- Optimize agent coordination for research type

### Post-Operation
- Store research findings in memory
- Update citation database
- Track theoretical developments
- Archive research metrics

### Session Management
- Generate research summaries
- Persist theoretical frameworks
- Track research evolution
- Restore complex research contexts
- Export research workflows

## Advanced Features (v2.0.0)

- 🚀 Automatic Topology Selection
- ⚡ Parallel Research Execution (2.8-4.4x speed)
- 🧠 Neural Pattern Recognition
- 📊 Research Progress Analysis
- 🤖 Smart Research Agent Assignment
- 💾 Cross-Session Knowledge Persistence
- 🔗 Literature Database Integration

## Research Integration Tips

1. Start with clear research questions
2. Scale agents based on complexity
3. Use memory for persistent knowledge
4. Monitor theoretical coherence
5. Train patterns from successful research methods
6. Enable hooks for automatic citation management
7. Organize findings systematically

## Support

- Documentation: https://github.com/ruvnet/claude-flow
- Issues: https://github.com/ruvnet/claude-flow/issues
- Flow-Nexus Platform: https://flow-nexus.ruv.io (registration required for cloud features)

---

## Important Instruction Reminders

**RESEARCH-SPECIFIC RULES:**
1. **Creative First, Validate Second** - Explore unconventional ideas, then ground them
2. **Citation Required** - Always cite sources for factual claims
3. **Theoretical Rigor** - Distinguish speculation from validated theory
4. **Organized Output** - Structure all research in topic-specific subdirectories
5. **No "Tried and True" Bias** - Challenge conventional approaches unless specifically requested
6. **Collaborative Exploration** - Use agent swarms for multi-perspective analysis
7. **Document Uncertainty** - Explicitly note limitations and open questions

**OPERATIONAL RULES:**
- Do what has been asked; nothing more, nothing less
- NEVER create files unless necessary for the research goal
- ALWAYS prefer editing existing research files to creating new ones
- NEVER proactively create documentation unless explicitly requested
- **Never save research files to the root folder**
- ALWAYS organize research in appropriate subdirectories
- BATCH all operations in single messages for efficiency

---

**Remember: Claude Flow coordinates research strategy, Claude Code executes the actual research!**
