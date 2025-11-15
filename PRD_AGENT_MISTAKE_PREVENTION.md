# How CLAUDE.md Files Are Updated During AI Coding Sessions

## Executive Summary

This document provides a comprehensive investigation into the mechanisms by which `CLAUDE.md` (and similar agent context files) are automatically updated during AI coding sessions. This research is independent and isolated, prepared for future ideation and implementation planning.

---

## 1. Core Concept: CLAUDE.md as Dynamic Knowledge Base

### Purpose
- **Persistent Memory**: `CLAUDE.md` acts as a persistent, project-specific memory for AI coding assistants
- **Context Repository**: Stores project structure, dependencies, coding standards, workflows, and key information
- **Session Continuity**: Enables AI assistants to maintain context across multiple sessions
- **Team Collaboration**: When version-controlled, ensures consistent agent behavior across team members

### File Locations
- **Project Memory**: `./CLAUDE.md` (root of project) - most common, should be version-controlled
- **User Memory**: `~/.claude/CLAUDE.md` - loaded for all projects, suitable for personal preferences
- **Hierarchical Loading**: Claude recursively looks for `CLAUDE.md` files up the directory tree (useful for monorepos)

---

## 2. Update Mechanisms: How Updates Are Triggered

### 2.1 Automatic Reading (Baseline Behavior)
- **Session Start**: Claude automatically reads and includes `CLAUDE.md` contents at the start of every conversation in that directory
- **No Update Required**: This is passive - the file is read but not necessarily modified

### 2.2 Hooks and Event-Driven Updates

#### File System Hooks
- **File Modification (Save)**: Primary trigger - when files are saved, Claude analyzes changes and may update `CLAUDE.md`
- **File Creation/Deletion**: Updates project structure documentation when files are added/removed
- **Branch Switching**: Updates context when Git branches change to reflect different codebase states

#### Build/Test Events
- **Build Failures**: Updates `CLAUDE.md` with error information and debugging context
- **Test Results**: Records test patterns, failures, and success criteria

#### Version Control Events
- **Git Commits**: Monitors commits to stay synchronized with project evolution
- **Git Pushes/Pulls**: Updates when repository state changes

### 2.3 Slash Commands (Explicit Triggers)

#### `/init` Command
- **Purpose**: Initialize or regenerate `CLAUDE.md` file
- **When Used**: 
  - Beginning of new project or session
  - After major architectural changes
  - When dependencies are updated
  - When onboarding new team members
- **Behavior**: 
  - Scans entire codebase
  - Analyzes project structure, dependencies, key files
  - Generates high-level summary of architecture and components
  - Can reset and start fresh

#### `/memory` Command
- **Purpose**: Explicitly trigger review and update of `CLAUDE.md`
- **When Used**: 
  - After significant changes
  - When suspecting outdated understanding
  - To force refresh of knowledge base
- **Behavior**: 
  - Opens `CLAUDE.md` in default editor
  - Triggers deep analysis of codebase
  - Updates file with new findings
  - Allows manual editing combined with AI updates

### 2.4 The `#` Symbol Mechanism

#### Markdown Structure
- **Headers (`#`, `##`, `###`)**: Organize information hierarchically
  - `# Project Overview`
  - `## Dependencies`
  - `### Key Files`
- **Lists (`-`, `*`, `1.`)**: For dependencies, tasks, issues
- **Code Blocks (```)**: Store important code snippets extracted from codebase
- **Links**: Reference documentation, external resources, or project files
- **Emphasis**: Highlight critical information

#### Update Process
- **Parsing**: Claude parses `CLAUDE.md` using Markdown conventions to understand structure
- **Categorization**: When updating, Claude tries to find the best place to put new information
- **Organization**: Maintains hierarchical structure using headers
- **Preservation**: Keeps existing structure while adding new content

### 2.5 Automated Rules and Heuristics

#### Keyword Detection
- Detects specific keywords or patterns in code/user instructions
- Example: Mentioning "authentication" → updates `CLAUDE.md` with auth mechanism info

#### Code Complexity Analysis
- Detects complex or critical code sections
- Automatically adds descriptions to `CLAUDE.md`

#### Error/Warning Detection
- Monitors for errors or warnings
- Adds sections describing errors and potential solutions

#### Task Completion Tracking
- Updates `CLAUDE.md` when tasks are completed
- Records relevant code changes

#### Dependency Updates
- Detects dependency version changes
- Updates dependency sections with new versions and API changes

#### Project Goal Tracking
- Tracks overall project goals
- Updates progress and goal changes

---

## 3. Update Timing: When Updates Occur

### 3.1 Event-Driven (Most Common)
- **On File Save**: Primary trigger - happens when files are saved
- **On Command Execution**: Immediate updates when `/memory` or `/init` are used
- **On Specific Events**: Build failures, branch switches, dependency updates

### 3.2 Periodic Background Updates
- **Frequency**: Varies by project size and complexity
- **Purpose**: Ensures knowledge base stays relatively up-to-date
- **Behavior**: Background process analyzes codebase periodically

### 3.3 Session End (Potential)
- **Final Update**: May perform final update at session end to capture all changes
- **Less Common**: Incremental updates throughout session are more efficient

### 3.4 NOT Continuous
- Updates are **not** triggered by every keystroke
- Updates occur at meaningful events (saves, commands, significant changes)

---

## 4. Hook System: Advanced Automation

### 4.1 Hook Lifecycle Events

Claude Code supports hooks that can trigger custom scripts at various lifecycle events:

#### Available Hook Events
- **`PreToolUse`**: Runs before Claude uses a specific tool (can block tool calls)
- **`PostToolUse`**: Runs after a tool has been used successfully
- **`UserPromptSubmit`**: Runs when user submits a prompt, before Claude processes it
- **`Notification`**: Runs when Claude sends notifications (e.g., needing input)
- **`Stop`**: Runs when Claude finishes responding
- **`SubagentStop`**: Runs when subagent tasks are complete
- **`PreCompact`**: Runs before Claude runs a compact operation
- **`SessionStart`**: Runs when a new session starts or resumes
- **`SessionEnd`**: Runs when a Claude Code session ends

### 4.2 Hook Configuration

#### Configuration Files
- **User Settings**: `~/.claude/settings.json`
- **Project Settings**: `.claude/settings.json`
- **Local Settings**: `.claude/settings.local.json` (not committed)

#### Example Use Cases
- Automatic code formatting and linting after file edits
- Running test suites to enforce quality checks
- Sending custom notifications for task completion
- Integrating with version control (pre-commit backups)
- **Updating `CLAUDE.md` at session end**

### 4.3 SessionEnd Hook Details

#### Session End Reasons
The `SessionEnd` hook receives a `reason` field indicating why the session ended:
- **`clear`**: Session cleared with `/clear` command
- **`logout`**: User logged out
- **`prompt_input_exit`**: User exited while prompt input was visible
- **`other`**: Other exit reasons

#### Session Limits
- **Duration**: Each session lasts for a 5-hour block
- **Message Limits**: Different caps per plan (free, pro, max)
- **Automatic End**: Session ends when message limit is hit or 5 hours expire

---

## 5. Context Management Features

### 5.1 Context Editing
- **Automatic Cleanup**: Clears stale tool calls and results when approaching token limits
- **Relevance Filtering**: Ensures only relevant data stays in context
- **Extended Runtime**: Allows agents to run longer without intervention

### 5.2 Memory Tool
- **File-Based System**: Enables Claude to store information outside context window
- **CRUD Operations**: Create, read, update, and delete files in dedicated memory directory
- **Persistent Storage**: Information persists across sessions

### 5.3 File Change Tracking
- **Automatic Detection**: Claude gets notified of manual changes to files it has accessed
- **No Re-reading Required**: Can track changes without re-reading entire files
- **Incremental Updates**: Updates only changed portions

---

## 6. Best Practices for CLAUDE.md Updates

### 6.1 Content Guidelines
- **Keep Concise**: Human-readable and focused
- **Iterate**: Refine like any frequently used prompt
- **Update Regularly**: When file structure, packages, or guidelines change
- **Version Control**: Commit `CLAUDE.md` to repository for team collaboration

### 6.2 Update Triggers
- **After Major Changes**: Run `/init` after architectural changes
- **After Dependency Updates**: Update when dependencies change
- **Periodic Reviews**: Use `/memory` periodically to refresh understanding
- **Before Team Onboarding**: Ensure `CLAUDE.md` is current for new team members

### 6.3 Structure Recommendations
- **Project Overview**: High-level description
- **Dependencies**: List of dependencies and versions
- **Key Files**: Important files and their roles
- **Code Style**: Coding standards and conventions
- **Workflows**: Common bash commands, testing procedures
- **Warnings**: Unexpected behaviors or gotchas

---

## 7. Example Update Scenarios

### Scenario 1: Initial Setup
1. User starts new project
2. Runs `/init` command
3. Claude analyzes codebase
4. Creates `CLAUDE.md` with:
   - Project Overview
   - Dependencies
   - Key Files
   - Architecture summary

### Scenario 2: Active Development
1. User makes changes to multiple files
2. Each file save triggers analysis
3. Claude updates `CLAUDE.md` incrementally:
   - Adds new function descriptions
   - Updates file structure
   - Records coding patterns

### Scenario 3: Dependency Update
1. User updates a dependency
2. Claude detects the change
3. Updates "Dependencies" section with:
   - New version number
   - Relevant API changes
   - Migration notes if needed

### Scenario 4: Error Handling
1. User introduces error causing build failure
2. Claude detects the error
3. Adds section to `CLAUDE.md`:
   - Error description
   - Potential solutions
   - Prevention strategies

### Scenario 5: Manual Refresh
1. User makes significant structural changes
2. Runs `/memory` command
3. Claude re-analyzes codebase
4. Updates `CLAUDE.md` comprehensively

---

## 8. Integration with External Systems

### 8.1 Custom Scripts (Example: update-agent-context.sh)

The codebase includes an example of external automation:

**Script**: `.specify/scripts/bash/update-agent-context.sh`

**Functionality**:
- Parses `plan.md` files to extract project metadata
- Identifies language/version, frameworks, databases, project types
- Updates agent-specific context files (CLAUDE.md, GEMINI.md, etc.)
- Preserves manual additions while adding new technology info
- Supports multiple AI agents (Claude, Gemini, Copilot, Cursor, etc.)

**Trigger Points**:
- Can be called manually
- Can be integrated into workflow hooks
- Can be called from planning workflows (e.g., Phase 1 of spec planning)

**Update Process**:
1. Validates environment (git branch, plan.md existence)
2. Extracts metadata from plan.md
3. Formats technology stack information
4. Updates existing file or creates from template
5. Preserves existing content while adding new entries
6. Updates timestamps

---

## 9. Technical Implementation Details

### 9.1 File Update Strategy
- **Atomic Updates**: Uses temporary files and atomic moves to prevent corruption
- **Incremental Updates**: Updates only changed sections, preserves formatting
- **Section Detection**: Identifies existing sections (Active Technologies, Recent Changes)
- **Content Preservation**: Maintains manual additions between markers

### 9.2 Parsing and Analysis
- **Markdown Parsing**: Uses Markdown conventions to understand structure
- **Code Analysis**: Analyzes codebase to extract:
  - Project structure
  - Dependencies
  - Key functions and classes
  - Architecture patterns
- **Pattern Recognition**: Identifies coding patterns, conventions, and best practices

### 9.3 Context Hierarchy
Claude resolves instructions in this priority order:
1. **Direct Prompts** (highest priority)
2. **Project-Specific CLAUDE.md**
3. **Global User CLAUDE.md** (lowest priority)

This hierarchy helps structure instructions and avoid conflicts.

---

## 10. Security and Privacy Considerations

### 10.1 Hook Security
- **Environment Credentials**: Hooks run with user's environment credentials
- **Review Required**: Carefully review hook implementations before registering
- **Local Settings**: Use `.claude/settings.local.json` for sensitive configurations (not committed)

### 10.2 File Permissions
- **Project Files**: Should be version-controlled and shared with team
- **User Files**: Personal preferences in `~/.claude/CLAUDE.md`
- **Local Settings**: Exclude sensitive settings from version control

---

## 11. Comparison: Manual vs. Automatic Updates

### Manual Updates
- **User Control**: Full control over content
- **Precision**: Exact content desired
- **Time Investment**: Requires manual effort
- **Use Cases**: Initial setup, major restructuring, specific documentation needs

### Automatic Updates
- **Convenience**: Happens without user intervention
- **Consistency**: Regular updates maintain accuracy
- **Context Awareness**: AI understands codebase changes
- **Use Cases**: Active development, incremental changes, session continuity

### Hybrid Approach (Recommended)
- **Initial Setup**: Use `/init` for comprehensive initial generation
- **Active Development**: Rely on automatic updates during coding
- **Periodic Review**: Use `/memory` for manual review and refinement
- **Major Changes**: Re-run `/init` after significant architectural changes

---

## 12. Future Research Directions

### 12.1 Potential Enhancements
- **Real-time Updates**: More granular, real-time update mechanisms
- **Conflict Resolution**: Better handling of manual vs. automatic edits
- **Multi-Agent Coordination**: Updates that work across multiple AI agents
- **Intelligent Merging**: Smarter merging of user edits with AI updates

### 12.2 Integration Opportunities
- **CI/CD Integration**: Automatic updates in build pipelines
- **Git Hooks**: Pre-commit hooks for validation
- **IDE Integration**: Tighter integration with code editors
- **Team Workflows**: Better collaboration features

---

## 13. Conclusion

The `CLAUDE.md` update mechanism is a sophisticated system combining:

1. **Event-Driven Triggers**: File saves, commands, build events
2. **Explicit Commands**: `/init`, `/memory` for user control
3. **Automated Heuristics**: Keyword detection, complexity analysis, error tracking
4. **Hook System**: Advanced automation through lifecycle events
5. **Context Management**: Smart context editing and memory tools

This multi-layered approach ensures that `CLAUDE.md` remains a dynamic, accurate, and useful knowledge base throughout the development lifecycle, enabling AI assistants to provide better, more context-aware assistance.

---

## References

- Claude Code Best Practices: https://www.anthropic.com/engineering/claude-code-best-practices
- Claude Code Documentation: https://claude.ai/code
- Model Context Protocol (MCP): https://modelcontextprotocol.io
- DeepLake RAG Context Retrieval
- Gemini Research on Claude Code hooks and automation
- Codebase analysis: `.specify/scripts/bash/update-agent-context.sh`

---

**Document Status**: Independent Research Investigation  
**Purpose**: Preparation for future ideation and implementation planning  
**Last Updated**: 2025-01-27

