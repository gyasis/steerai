# SteerAI: Real-Time/Semi-Real-Time RL Framework for Agent Improvement
## Self-Improving CLI Agents Through Conversation Learning

---

## Core Vision

**SteerAI** is a **real-time or semi-real-time reinforcement learning library/framework** that:

1. **Improves prompts and tool calling** as conversations continue
2. **Works across CLI agents**: Gemini CLI, OpenAI Codex, Claude Code, etc.
3. **Updates agent files automatically** (CLAUDE.md, GEMINI.md, etc.) for better tool calling
4. **Learns from each interaction** to improve the next one
5. **Collects techniques from research papers** in the database

**Goal**: The entire CLI agent improves across installs/projects as conversations continue.

---

## How CLI Agents Work

### 1. **Claude Code / Cursor**
- Reads `.claude/CLAUDE.md` at session start
- Uses MCP (Model Context Protocol) for tool calling
- Updates context through hooks (PreToolUse, PostToolUse, SessionEnd)
- Can update CLAUDE.md via scripts (e.g., `update-agent-context.sh`)

### 2. **Gemini CLI**
- Reads `.gemini/GEMINI.md` or similar context files
- Uses function calling for tools
- Can be updated via API or file modifications

### 3. **OpenAI Codex / Copilot**
- Uses `.github/copilot/` or similar
- Function calling with tool schemas
- Updates through configuration files

### 4. **OpenCode**
- **Context Management**: Uses SQLite database (`~/.opencode/conversations.db`) for persistent conversation storage
- **Context Files**: Can use project-specific `.opencode/context.md` files
- **Tool Integration**: Uses MCP (Model Context Protocol) for tool extensions
- **Tool Registry**: Has built-in tools like `read`, `write`, `edit`, `bash`, `grep`, `task`
- **Conversational Memory**: Sophisticated message structure preserves context including structured parts (text, files, tool calls, snapshots)
- **Auto-Summarization**: `chat()` function auto-summarizes when approaching token limits
- **Non-Interactive Mode**: Can run with direct command-line prompts for scripting/automation
- **File Operations**: Can create, edit, manage files directly from terminal with AST-based search/replace

### 5. **Blocks Goose CLI**
- **MCP Extensions**: Uses MCP "extensions" for composable capabilities (computer control, file system, etc.)
- **Computer Control**: Can perform mouse clicks, scrolls, GUI interactions
- **Context Management**: Two-tiered approach:
  - **Auto-Compaction**: Summarizes conversations when approaching token limits
  - **Context Strategies**: Backup strategy if context limit still exceeded
- **Planning**: Breaks requests into actionable steps and clarifies requirements before execution
- **File Operations**: Can create and edit files
- **Updates**: CLI can be updated via `goose update` command

### 6. **Common Pattern**
All CLI agents:
- Read context files at startup
- Use tool/function calling
- Can be updated by modifying context files
- Support hooks/events for learning
- Use MCP or similar protocols for tool integration

---

## Framework Architecture

```python
class RealtimeRLFramework:
    """
    Real-time RL framework for improving CLI agents
    """
    
    def __init__(self):
        self.error_tracker = ErrorTracker()
        self.prompt_optimizer = PromptOptimizer()
        self.tool_selector = ToolSelector()
        self.context_updater = ContextUpdater()
        self.reward_calculator = RewardCalculator()
        self.policy = PolicyNetwork()  # Lightweight RL policy
        
    def process_conversation_turn(self, agent_action, user_feedback, outcome):
        """
        Process each conversation turn to learn and improve
        """
        # 1. Calculate reward
        reward = self.reward_calculator.calculate(
            action=agent_action,
            feedback=user_feedback,
            outcome=outcome
        )
        
        # 2. Update policy (real-time RL)
        self.policy.update(agent_action, reward)
        
        # 3. Detect errors
        errors = self.error_tracker.detect(agent_action, outcome)
        
        # 4. Optimize prompt if needed
        if errors or reward < 0:
            improved_prompt = self.prompt_optimizer.optimize(
                current_prompt=agent_action.prompt,
                errors=errors,
                reward=reward
            )
            
            # 5. Update agent context file
            self.context_updater.update_agent_file(
                agent_type=agent_action.agent_type,
                improved_prompt=improved_prompt,
                errors=errors
            )
        
        return improved_prompt if errors else None
```

---

## Techniques from Research Papers

### 1. **Real-Time Actor-Critic (RTAC)**
**Source**: Real-time RL research

```python
class RealTimeActorCritic:
    """Real-time RL for agent improvement"""
    
    def __init__(self):
        self.actor = ActorNetwork()  # Policy network
        self.critic = CriticNetwork()  # Value network
        self.replay_buffer = ReplayBuffer(max_size=1000)
    
    def update(self, state, action, reward, next_state):
        """Update policy in real-time"""
        # Store experience
        self.replay_buffer.add(state, action, reward, next_state)
        
        # Sample batch
        batch = self.replay_buffer.sample(batch_size=32)
        
        # Update critic
        values = self.critic(batch.states)
        target_values = batch.rewards + 0.99 * self.critic(batch.next_states)
        critic_loss = mse_loss(values, target_values)
        self.critic.optimize(critic_loss)
        
        # Update actor
        advantages = target_values - values
        policy_loss = -torch.mean(
            self.actor.log_prob(batch.actions) * advantages
        )
        self.actor.optimize(policy_loss)
```

### 2. **Automatic Prompt Optimization (APO)**
**Source**: Agent Lightning, PromptAgent

```python
class AutomaticPromptOptimizer:
    """Optimize prompts based on feedback"""
    
    def __init__(self):
        self.critic = CriticLLM()  # Evaluates prompt quality
        self.editor = EditorLLM()  # Rewrites prompts
    
    def optimize(self, current_prompt, errors, outcomes):
        """Iteratively improve prompt"""
        # Critic analyzes failures
        critique = self.critic.analyze(
            prompt=current_prompt,
            errors=errors,
            outcomes=outcomes
        )
        
        # Editor rewrites prompt
        improved_prompt = self.editor.rewrite(
            current_prompt=current_prompt,
            critique=critique,
            best_practices=self.get_best_practices()
        )
        
        return improved_prompt
```

### 3. **Textual Gradients**
**Source**: Prompt optimization research

```python
class TextualGradientOptimizer:
    """Use text as gradients for prompt improvement"""
    
    def optimize(self, prompt, feedback_history):
        """Improve prompt using textual gradients"""
        # Analyze feedback patterns
        positive_patterns = self.extract_patterns(
            feedback_history, sentiment='positive'
        )
        negative_patterns = self.extract_patterns(
            feedback_history, sentiment='negative'
        )
        
        # Generate gradient-like updates
        gradient_updates = self.generate_textual_gradients(
            positive_patterns, negative_patterns
        )
        
        # Apply updates to prompt
        improved_prompt = self.apply_gradients(
            prompt, gradient_updates
        )
        
        return improved_prompt
```

### 4. **ToolRL Framework**
**Source**: ToolRL research

```python
class ToolRLAgent:
    """Learn when and which tool to use"""
    
    def __init__(self):
        self.tool_policy = ToolPolicyNetwork()
        self.error_recovery = ErrorRecoveryModule()
        self.tool_composer = ToolComposer()
    
    def select_tool(self, state, available_tools):
        """Select best tool using learned policy"""
        # Get tool selection probabilities
        tool_probs = self.tool_policy(state, available_tools)
        
        # Select tool (with exploration)
        tool = self.sample_with_exploration(tool_probs)
        
        return tool
    
    def learn_from_error(self, tool_used, error, correct_tool):
        """Learn from tool selection errors"""
        reward = -1.0 if error else 1.0
        self.tool_policy.update(
            state=error.context,
            action=tool_used,
            reward=reward,
            correct_action=correct_tool
        )
```

### 5. **Active Prompting with Feedback Loops**
**Source**: Active prompting research

```python
class ActivePromptingAgent:
    """Iteratively improve prompts with feedback"""
    
    def __init__(self):
        self.prompt_history = []
        self.feedback_buffer = []
    
    def improve_prompt(self, current_prompt, user_feedback):
        """Improve prompt based on user feedback"""
        # Store feedback
        self.feedback_buffer.append({
            'prompt': current_prompt,
            'feedback': user_feedback,
            'timestamp': time.time()
        })
        
        # Analyze feedback patterns
        patterns = self.analyze_feedback_patterns(self.feedback_buffer)
        
        # Generate improved prompt
        improved_prompt = self.generate_improved_prompt(
            current_prompt, patterns
        )
        
        return improved_prompt
```

### 6. **Multi-Agent Collaboration for Prompt Improvement**
**Source**: Multi-agent systems research

```python
class MultiAgentPromptOptimizer:
    """Use multiple agents to improve prompts"""
    
    def __init__(self):
        self.analyzer_agent = AnalyzerAgent()
        self.critic_agent = CriticAgent()
        self.editor_agent = EditorAgent()
    
    def optimize_prompt(self, prompt, errors):
        """Collaborative prompt optimization"""
        # Analyzer identifies issues
        issues = self.analyzer_agent.analyze(prompt, errors)
        
        # Critic evaluates solutions
        solutions = self.critic_agent.evaluate_solutions(issues)
        
        # Editor generates improved prompt
        improved_prompt = self.editor_agent.rewrite(
            prompt, issues, solutions
        )
        
        return improved_prompt
```

### 7. **Contextual Bandits for Tool Selection**
**Source**: Contextual bandits research

```python
class ContextualBanditToolSelector:
    """Use contextual bandits for tool selection"""
    
    def __init__(self):
        self.arms = {}  # Available tools
        self.context_features = ContextExtractor()
        self.ucb = UCBAlgorithm()
    
    def select_tool(self, context):
        """Select tool using UCB"""
        # Extract context features
        features = self.context_features.extract(context)
        
        # Calculate UCB scores for each tool
        scores = {}
        for tool_id, tool in self.arms.items():
            score = self.ucb.calculate(
                tool_id=tool_id,
                context=features,
                historical_rewards=tool.rewards
            )
            scores[tool_id] = score
        
        # Select tool with highest UCB
        selected_tool = max(scores, key=scores.get)
        
        return selected_tool
    
    def update(self, tool_id, reward, context):
        """Update tool statistics"""
        self.arms[tool_id].update_reward(reward, context)
```

### 8. **Reward Shaping for Better Learning**
**Source**: Reward shaping research

```python
class RewardShaper:
    """Shape rewards for better learning"""
    
    def calculate_shaped_reward(self, action, outcome, base_reward):
        """Add shaped rewards to base reward"""
        shaped_reward = base_reward
        
        # Tool selection reward
        if action.tool_correct:
            shaped_reward += 0.5
        else:
            shaped_reward -= 1.0
        
        # Parameter correctness reward
        if action.params_correct:
            shaped_reward += 0.3
        else:
            shaped_reward -= 0.5
        
        # Task completion reward
        if outcome.success:
            shaped_reward += 1.0
        else:
            shaped_reward -= 0.5
        
        # Efficiency reward (fewer tool calls = better)
        shaped_reward -= 0.1 * action.num_tool_calls
        
        return shaped_reward
```

---

## Complete Framework Implementation

```python
class RealtimeRLFramework:
    """
    Complete real-time RL framework for CLI agent improvement
    """
    
    def __init__(self, agent_type='claude'):
        self.agent_type = agent_type
        self.error_tracker = ErrorTracker()
        self.prompt_optimizer = AutomaticPromptOptimizer()
        self.tool_selector = ContextualBanditToolSelector()
        self.context_updater = ContextUpdater(agent_type)
        self.reward_calculator = RewardShaper()
        self.policy = RealTimeActorCritic()
        self.conversation_history = []
        
    def process_turn(self, user_input, agent_response, tool_calls, outcome):
        """
        Process each conversation turn
        """
        # 1. Track conversation
        turn = {
            'user_input': user_input,
            'agent_response': agent_response,
            'tool_calls': tool_calls,
            'outcome': outcome,
            'timestamp': time.time()
        }
        self.conversation_history.append(turn)
        
        # 2. Detect errors
        errors = self.error_tracker.detect(
            tool_calls=tool_calls,
            outcome=outcome,
            context=user_input
        )
        
        # 3. Calculate reward
        reward = self.reward_calculator.calculate_shaped_reward(
            action=tool_calls,
            outcome=outcome,
            base_reward=1.0 if outcome.success else -1.0
        )
        
        # 4. Update RL policy
        state = self.extract_state(user_input, tool_calls)
        next_state = self.extract_state(agent_response, outcome)
        self.policy.update(state, tool_calls, reward, next_state)
        
        # 5. Update tool selector
        for tool_call in tool_calls:
            tool_reward = 1.0 if tool_call.success else -1.0
            self.tool_selector.update(
                tool_id=tool_call.tool_name,
                reward=tool_reward,
                context=state
            )
        
        # 6. Optimize prompt if errors detected
        if errors or reward < 0:
            current_prompt = self.context_updater.get_current_prompt()
            improved_prompt = self.prompt_optimizer.optimize(
                current_prompt=current_prompt,
                errors=errors,
                outcomes=[outcome],
                conversation_history=self.conversation_history[-10:]  # Last 10 turns
            )
            
            # 7. Update agent context file
            self.context_updater.update_agent_file(
                improved_prompt=improved_prompt,
                errors=errors,
                tool_improvements=self.tool_selector.get_improvements()
            )
            
            return improved_prompt
        
        return None
    
    def extract_state(self, text, tool_calls):
        """Extract state representation"""
        return {
            'text': text,
            'tool_count': len(tool_calls),
            'tool_types': [tc.tool_name for tc in tool_calls],
            'context_length': len(text)
        }
```

---

## Agent File Update Mechanism

### For Claude Code

```python
class ClaudeContextUpdater:
    """Update CLAUDE.md automatically"""
    
    def __init__(self):
        self.claude_file = '.claude/CLAUDE.md'
    
    def update_agent_file(self, improved_prompt, errors, tool_improvements):
        """Update CLAUDE.md with improvements"""
        # Read current file
        with open(self.claude_file, 'r') as f:
            content = f.read()
        
        # Generate update section
        update_section = self.generate_update_section(
            improved_prompt, errors, tool_improvements
        )
        
        # Append or update section
        if "## Error Prevention & Tool Guidelines" in content:
            # Update existing section
            content = self.update_section(
                content, "## Error Prevention & Tool Guidelines", update_section
            )
        else:
            # Append new section
            content += "\n\n" + update_section
        
        # Write back
        with open(self.claude_file, 'w') as f:
            f.write(content)
    
    def generate_update_section(self, prompt, errors, tool_improvements):
        """Generate markdown update section"""
        section = f"""## Error Prevention & Tool Guidelines
*Last Updated: {datetime.now().isoformat()}*

### Improved Prompt Guidelines
{prompt}

### Common Errors to Avoid
"""
        for error in errors:
            section += f"- **{error['type']}**: {error['description']}\n"
            section += f"  - Solution: {error['solution']}\n"
        
        section += "\n### Tool Selection Guidelines\n"
        for tool, improvement in tool_improvements.items():
            section += f"- **{tool}**: {improvement}\n"
        
        return section
```

### For Gemini CLI

```python
class GeminiContextUpdater:
    """Update GEMINI.md automatically"""
    
    def __init__(self):
        self.gemini_file = '.gemini/GEMINI.md'
    
    def update_agent_file(self, improved_prompt, errors, tool_improvements):
        """Similar to Claude updater but for Gemini"""
        # Similar implementation
        pass
```

### For OpenAI Codex

```python
class CodexContextUpdater:
    """Update Codex configuration"""
    
    def __init__(self):
        self.config_file = '.github/copilot/config.json'
    
    def update_agent_file(self, improved_prompt, errors, tool_improvements):
        """Update Codex configuration"""
        # Update JSON config
        pass
```

### For OpenCode

```python
class OpenCodeContextUpdater:
    """Update OpenCode context automatically"""
    
    def __init__(self):
        # OpenCode uses SQLite database for conversations
        self.db_path = '~/.opencode/conversations.db'
        # OpenCode can also use project-specific context files
        self.context_file = '.opencode/context.md'
    
    def update_agent_file(self, improved_prompt, errors, tool_improvements):
        """Update OpenCode context"""
        # OpenCode uses MCP (Model Context Protocol) for tool integration
        # Context can be updated via:
        # 1. SQLite database (conversation history)
        # 2. Context markdown files
        # 3. MCP server configurations
        
        # Update context markdown file
        if os.path.exists(self.context_file):
            with open(self.context_file, 'r') as f:
                content = f.read()
        else:
            content = "# OpenCode Context\n\n"
        
        # Append improvements
        update_section = self.generate_update_section(
            improved_prompt, errors, tool_improvements
        )
        content += "\n\n" + update_section
        
        with open(self.context_file, 'w') as f:
            f.write(content)
        
        # Update MCP tool registry if needed
        self.update_mcp_tool_registry(tool_improvements)
    
    def update_mcp_tool_registry(self, tool_improvements):
        """Update MCP tool configurations"""
        # OpenCode uses MCP extensions for tools
        # Update tool descriptions and usage guidelines
        mcp_config = {
            'tools': {
                tool: {
                    'description': improvement['description'],
                    'best_practices': improvement['guidelines']
                }
                for tool, improvement in tool_improvements.items()
            }
        }
        # Save to MCP configuration
        with open('.opencode/mcp_config.json', 'w') as f:
            json.dump(mcp_config, f, indent=2)
```

### For Blocks Goose CLI

```python
class GooseContextUpdater:
    """Update Blocks Goose CLI context automatically"""
    
    def __init__(self):
        # Goose uses MCP extensions for capabilities
        self.mcp_config = '.goose/mcp_config.json'
        # Goose can use context files for project-specific settings
        self.context_file = '.goose/context.md'
        # Goose has auto-compaction and context strategies
        self.context_strategy_file = '.goose/context_strategy.json'
    
    def update_agent_file(self, improved_prompt, errors, tool_improvements):
        """Update Goose context and MCP extensions"""
        # Goose uses MCP "extensions" for computer control, file system, etc.
        # Update MCP server configurations
        self.update_mcp_extensions(tool_improvements)
        
        # Update context file
        if os.path.exists(self.context_file):
            with open(self.context_file, 'r') as f:
                content = f.read()
        else:
            content = "# Goose Context\n\n"
        
        update_section = self.generate_update_section(
            improved_prompt, errors, tool_improvements
        )
        content += "\n\n" + update_section
        
        with open(self.context_file, 'w') as f:
            f.write(content)
        
        # Update context strategy for auto-compaction
        self.update_context_strategy(errors)
    
    def update_mcp_extensions(self, tool_improvements):
        """Update MCP extension configurations"""
        # Goose uses composable MCP extensions
        # Update extension configurations for better tool usage
        extensions = {
            'computer_control': {
                'enabled': True,
                'guidelines': tool_improvements.get('computer_control', {}).get('guidelines', [])
            },
            'file_system': {
                'enabled': True,
                'guidelines': tool_improvements.get('file_system', {}).get('guidelines', [])
            }
        }
        
        with open(self.mcp_config, 'w') as f:
            json.dump({'extensions': extensions}, f, indent=2)
    
    def update_context_strategy(self, errors):
        """Update context management strategy based on errors"""
        # Goose has two-tiered context management:
        # 1. Auto-compaction (summarizes when approaching token limits)
        # 2. Context strategies (backup if limit still exceeded)
        
        strategy = {
            'auto_compaction': {
                'enabled': True,
                'threshold': 0.8,  # Compact at 80% of context limit
                'preserve_tool_calls': True  # Keep tool call history
            },
            'context_strategies': {
                'on_limit_exceeded': 'prompt_user',  # or 'auto_summarize', 'drop_oldest'
                'preserve_recent_turns': 10  # Keep last N turns
            }
        }
        
        with open(self.context_strategy_file, 'w') as f:
            json.dump(strategy, f, indent=2)
```

---

## Integration with Existing Systems

### Hook into Agent Events

```python
# For Claude Code
@hook('PostToolUse')
def on_tool_use(tool_name, params, result, error):
    """Hook called after tool use"""
    framework = RealtimeRLFramework(agent_type='claude')
    framework.process_turn(
        user_input=current_user_input,
        agent_response=result,
        tool_calls=[{'tool': tool_name, 'params': params}],
        outcome={'success': error is None, 'error': error}
    )

# For Gemini CLI
def gemini_tool_callback(tool_call, result):
    """Callback for Gemini tool calls"""
    framework = RealtimeRLFramework(agent_type='gemini')
    framework.process_turn(
        user_input=current_input,
        agent_response=result,
        tool_calls=[tool_call],
        outcome={'success': True}
    )

# For OpenCode
def opencode_tool_callback(tool_name, params, result, error):
    """Callback for OpenCode tool calls via MCP"""
    framework = RealtimeRLFramework(agent_type='opencode')
    framework.process_turn(
        user_input=current_user_input,
        agent_response=result,
        tool_calls=[{
            'tool': tool_name,
            'params': params,
            'mcp_server': result.get('mcp_server') if result else None
        }],
        outcome={
            'success': error is None,
            'error': error,
            'conversation_id': result.get('conversation_id') if result else None
        }
    )
    # OpenCode stores conversations in SQLite
    # Framework can update conversation history in database

# For Blocks Goose CLI
def goose_tool_callback(extension_name, tool_call, result, error):
    """Callback for Goose MCP extension tool calls"""
    framework = RealtimeRLFramework(agent_type='goose')
    framework.process_turn(
        user_input=current_user_input,
        agent_response=result,
        tool_calls=[{
            'extension': extension_name,  # e.g., 'computer_control', 'file_system'
            'tool': tool_call.get('tool'),
            'params': tool_call.get('params'),
            'action_type': tool_call.get('action_type')  # e.g., 'mouse_click', 'file_edit'
        }],
        outcome={
            'success': error is None,
            'error': error,
            'context_usage': result.get('context_usage') if result else None
        }
    )
    # Goose has auto-compaction, so framework can optimize context strategy
```

---

## Libraries Needed

### Core RL
- **Stable-Baselines3**: `pip install stable-baselines3`
- **Ray RLlib**: `pip install ray[rllib]`
- **Gymnasium**: `pip install gymnasium`

### Prompt Optimization
- **DSPy**: `pip install dspy`
- **LangSmith**: `pip install langsmith`
- **PromptLayer**: `pip install promptlayer`

### Tool Management
- **LangChain**: `pip install langchain`
- **LlamaIndex**: `pip install llama-index`

### Context Management
- **GitPython**: `pip install GitPython`
- **Watchdog**: `pip install watchdog`

### Error Tracking
- **Sentry**: `pip install sentry-sdk`
- **W&B**: `pip install wandb`

---

## Usage Example

```python
# Initialize framework
framework = RealtimeRLFramework(agent_type='claude')

# In your agent's tool calling code
def agent_tool_call(tool_name, params):
    # Execute tool
    result = execute_tool(tool_name, params)
    
    # Process with framework
    improved_prompt = framework.process_turn(
        user_input=current_user_input,
        agent_response=result,
        tool_calls=[{'tool': tool_name, 'params': params}],
        outcome={'success': result.success, 'error': result.error}
    )
    
    # If prompt improved, reload context
    if improved_prompt:
        reload_agent_context()
    
    return result
```

---

## Research Papers & Techniques Collected

1. **Real-Time Actor-Critic (RTAC)** - Real-time RL updates
2. **Automatic Prompt Optimization (APO)** - Agent Lightning
3. **Textual Gradients** - Prompt optimization
4. **ToolRL** - Tool selection learning
5. **Active Prompting** - Feedback loops
6. **Multi-Agent Collaboration** - Collaborative improvement
7. **Contextual Bandits** - Tool selection
8. **Reward Shaping** - Better learning signals

---

## Next Steps

1. **Implement Core Framework** - Start with basic RL loop
2. **Integrate with Agent Hooks** - Connect to Claude/Gemini/Codex
3. **Test on Real Conversations** - Validate improvements
4. **Collect More Techniques** - Add papers from database
5. **Optimize Performance** - Make real-time updates efficient

---

**Document Status**: Framework Design  
**Project**: SteerAI  
**Folder**: steerai  
**Purpose**: Real-time RL framework for self-improving CLI agents

