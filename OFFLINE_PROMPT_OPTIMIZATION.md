# SteerAI: Offline Prompt Optimization & Error Analysis
## Batch Learning for Agent Improvement (NOT Real-Time)

---

## Core Concept

**This is NOT real-time learning.** Instead, this is **offline/training-time** error analysis and solution parsing that happens:

- **Between sessions** - After agent interactions complete
- **During training periods** - When analyzing collected data
- **Before deployment** - To improve prompts before next use

**Goal**: Given a CLI command + prompt → desired output, use error analysis and DSPy to optimize prompts so the agent produces the correct outcomes.

---

## Why This Matters (Just As Important)

While real-time RL improves during conversations, **offline optimization** is crucial because:

1. **Better Data**: Can analyze full sessions, not just single turns
2. **Systematic Testing**: Can test many prompt variations
3. **DSPy Integration**: Perfect for optimizing prompts with evaluation metrics
4. **Error Pattern Discovery**: Find common mistakes across many sessions
5. **Prompt Engineering**: Systematically improve prompts based on failures

---

## The Problem We're Solving

### Input
- **CLI Command**: `opencode fix error in main.go`
- **Current Prompt**: The prompt the agent uses
- **Actual Output**: What the agent produced
- **Desired Output**: What we wanted

### Process
1. **Collect Errors**: Gather all failures from sessions
2. **Analyze Patterns**: Find common error types
3. **Generate Solutions**: Create improved prompts
4. **Test with DSPy**: Use DSPy to optimize prompts
5. **Deploy**: Update agent files with improved prompts

### Output
- **Improved Prompt**: Optimized prompt that produces desired outputs
- **Updated Agent Files**: CLAUDE.md, GEMINI.md, etc. with better prompts

---

## DSPy for Prompt Optimization

### Why DSPy is Perfect

DSPy is designed for exactly this:
- **Declarative Signatures**: Define input/output structure
- **Automatic Optimization**: Optimizes prompts based on examples
- **Evaluation Metrics**: Test prompt performance
- **Bootstrap Few-Shot**: Automatically generates examples
- **MIPRO Optimizer**: Finds best prompt configurations

### DSPy Workflow

```python
import dspy
from dspy.teleprompt import BootstrapFewShot, MIPRO
from dspy.evaluate import Evaluate

# 1. Define the signature (CLI command + prompt → output)
class CLIPromptSignature(dspy.Signature):
    """Execute CLI command with optimized prompt to get desired output."""
    cli_command = dspy.InputField(desc="The CLI command to execute")
    user_prompt = dspy.InputField(desc="User's natural language request")
    optimized_prompt = dspy.OutputField(desc="Optimized prompt for the agent")
    expected_output = dspy.OutputField(desc="What output we want from the agent")

# 2. Create a DSPy module
class CLIPromptOptimizer(dspy.Module):
    def __init__(self):
        super().__init__()
        self.optimize = dspy.ChainOfThought(CLIPromptSignature)
    
    def forward(self, cli_command, user_prompt, expected_output):
        result = self.optimize(
            cli_command=cli_command,
            user_prompt=user_prompt,
            expected_output=expected_output
        )
        return result.optimized_prompt

# 3. Set up DSPy
lm = dspy.LM(model='gpt-4')
dspy.settings.configure(lm=lm)

# 4. Create training examples from error analysis
trainset = [
    dspy.Example(
        cli_command="opencode fix error in main.go",
        user_prompt="Fix the syntax error",
        expected_output="Fixed syntax error: missing semicolon on line 42"
    ).with_inputs('cli_command', 'user_prompt', 'expected_output'),
    
    dspy.Example(
        cli_command="gemini add authentication",
        user_prompt="Add JWT authentication to Express app",
        expected_output="Added JWT middleware, login route, and protected routes"
    ).with_inputs('cli_command', 'user_prompt', 'expected_output'),
    
    # More examples from error analysis...
]

# 5. Optimize the prompt optimizer
optimizer = MIPRO(
    metric=cli_output_match_metric,  # Custom metric
    max_iters=10
)

optimized_module = optimizer.compile(
    CLIPromptOptimizer(),
    trainset=trainset
)

# 6. Use optimized module to generate improved prompts
improved_prompt = optimized_module(
    cli_command="opencode refactor user service",
    user_prompt="Refactor to use dependency injection",
    expected_output="Refactored UserService to use DI container"
)
```

---

## Complete Offline Optimization System

```python
class OfflinePromptOptimizer:
    """
    Offline prompt optimization system using error analysis and DSPy
    """
    
    def __init__(self):
        self.error_collector = ErrorCollector()
        self.error_analyzer = ErrorAnalyzer()
        self.solution_generator = SolutionGenerator()
        self.dspy_optimizer = DSPyOptimizer()
        self.context_updater = ContextUpdater()
    
    def collect_session_errors(self, session_data):
        """
        Collect all errors from a completed session
        """
        errors = []
        
        for turn in session_data.turns:
            # Detect errors
            if turn.outcome != turn.expected_outcome:
                error = {
                    'cli_command': turn.cli_command,
                    'user_prompt': turn.user_prompt,
                    'current_prompt': turn.agent_prompt,
                    'actual_output': turn.outcome,
                    'expected_output': turn.expected_outcome,
                    'error_type': self.classify_error(turn),
                    'context': turn.context
                }
                errors.append(error)
        
        return errors
    
    def analyze_error_patterns(self, all_errors):
        """
        Analyze errors across multiple sessions to find patterns
        """
        patterns = {}
        
        for error in all_errors:
            error_type = error['error_type']
            if error_type not in patterns:
                patterns[error_type] = []
            patterns[error_type].append(error)
        
        # Find common patterns
        common_patterns = {}
        for error_type, errors in patterns.items():
            if len(errors) >= 3:  # At least 3 occurrences
                common_patterns[error_type] = {
                    'count': len(errors),
                    'examples': errors[:5],
                    'common_context': self.find_common_context(errors)
                }
        
        return common_patterns
    
    def generate_training_examples(self, error_patterns):
        """
        Generate DSPy training examples from error patterns
        """
        examples = []
        
        for error_type, pattern_data in error_patterns.items():
            for error in pattern_data['examples']:
                # Create positive example (what we want)
                example = dspy.Example(
                    cli_command=error['cli_command'],
                    user_prompt=error['user_prompt'],
                    current_prompt=error['current_prompt'],
                    expected_output=error['expected_output'],
                    error_type=error_type
                ).with_inputs('cli_command', 'user_prompt', 'current_prompt', 'expected_output')
                
                examples.append(example)
        
        return examples
    
    def optimize_with_dspy(self, training_examples):
        """
        Use DSPy to optimize prompts based on training examples
        """
        # Define signature for prompt optimization
        class PromptOptimizationSignature(dspy.Signature):
            """Optimize agent prompt to produce desired output."""
            cli_command = dspy.InputField()
            user_prompt = dspy.InputField()
            current_prompt = dspy.InputField()
            expected_output = dspy.InputField()
            error_type = dspy.InputField()
            optimized_prompt = dspy.OutputField()
        
        class PromptOptimizer(dspy.Module):
            def __init__(self):
                super().__init__()
                self.optimize = dspy.ChainOfThought(PromptOptimizationSignature)
            
            def forward(self, cli_command, user_prompt, current_prompt, expected_output, error_type):
                result = self.optimize(
                    cli_command=cli_command,
                    user_prompt=user_prompt,
                    current_prompt=current_prompt,
                    expected_output=expected_output,
                    error_type=error_type
                )
                return result.optimized_prompt
        
        # Optimize with MIPRO
        optimizer = MIPRO(
            metric=self.evaluate_prompt_quality,
            max_iters=10
        )
        
        optimized_module = optimizer.compile(
            PromptOptimizer(),
            trainset=training_examples
        )
        
        return optimized_module
    
    def evaluate_prompt_quality(self, example, prediction, trace=None):
        """
        Evaluate if optimized prompt produces desired output
        """
        # Simulate agent execution with optimized prompt
        simulated_output = self.simulate_agent_execution(
            cli_command=example.cli_command,
            optimized_prompt=prediction.optimized_prompt,
            user_prompt=example.user_prompt
        )
        
        # Compare with expected output
        similarity = self.compare_outputs(
            simulated_output,
            example.expected_output
        )
        
        return similarity  # 0.0 to 1.0
    
    def update_agent_files(self, optimized_prompts, error_patterns):
        """
        Update agent context files with optimized prompts
        """
        for agent_type in ['claude', 'gemini', 'opencode', 'goose']:
            updater = self.context_updater.get_updater(agent_type)
            
            # Generate update section
            update_section = self.generate_update_section(
                optimized_prompts,
                error_patterns
            )
            
            # Update agent file
            updater.update_agent_file(
                improved_prompts=optimized_prompts,
                error_patterns=error_patterns,
                update_section=update_section
            )
    
    def run_offline_optimization(self, session_data_list):
        """
        Complete offline optimization pipeline
        """
        # 1. Collect all errors
        all_errors = []
        for session_data in session_data_list:
            errors = self.collect_session_errors(session_data)
            all_errors.extend(errors)
        
        # 2. Analyze patterns
        error_patterns = self.analyze_error_patterns(all_errors)
        
        # 3. Generate training examples
        training_examples = self.generate_training_examples(error_patterns)
        
        # 4. Optimize with DSPy
        optimized_module = self.optimize_with_dspy(training_examples)
        
        # 5. Generate improved prompts for all error patterns
        optimized_prompts = {}
        for error_type, pattern_data in error_patterns.items():
            for error in pattern_data['examples']:
                improved_prompt = optimized_module(
                    cli_command=error['cli_command'],
                    user_prompt=error['user_prompt'],
                    current_prompt=error['current_prompt'],
                    expected_output=error['expected_output'],
                    error_type=error_type
                )
                optimized_prompts[error_type] = improved_prompt
        
        # 6. Update agent files
        self.update_agent_files(optimized_prompts, error_patterns)
        
        return {
            'error_patterns': error_patterns,
            'optimized_prompts': optimized_prompts,
            'improvement_metrics': self.calculate_improvements(all_errors, optimized_prompts)
        }
```

---

## DSPy Testing & Evaluation

### Custom Evaluation Metric

```python
def cli_output_match_metric(example, prediction, trace=None):
    """
    Evaluate if optimized prompt produces desired CLI output
    """
    # Execute CLI command with optimized prompt
    actual_output = execute_cli_with_prompt(
        cli_command=example.cli_command,
        prompt=prediction.optimized_prompt,
        user_input=example.user_prompt
    )
    
    # Compare with expected output
    expected = example.expected_output
    
    # Use semantic similarity or exact match
    if isinstance(expected, str):
        similarity = semantic_similarity(actual_output, expected)
        return similarity
    else:
        # For structured outputs, compare fields
        return structured_output_match(actual_output, expected)

# Use in DSPy optimizer
optimizer = MIPRO(
    metric=cli_output_match_metric,
    max_iters=10,
    num_candidates=20
)
```

### Bootstrap Few-Shot for Examples

```python
# DSPy can automatically generate few-shot examples
bootstrap_optimizer = BootstrapFewShot(
    metric=cli_output_match_metric,
    max_bootstrapped_demos=4,
    max_labeled_demos=16
)

optimized_module = bootstrap_optimizer.compile(
    CLIPromptOptimizer(),
    trainset=training_examples
)
```

---

## Error Analysis & Solution Generation

### Error Classification

```python
class ErrorClassifier:
    """Classify errors into types"""
    
    ERROR_TYPES = {
        'wrong_tool': 'Agent used wrong tool',
        'wrong_parameters': 'Tool used with incorrect parameters',
        'missing_context': 'Insufficient context for decision',
        'logical_error': 'Flawed reasoning',
        'output_format_error': 'Output not in expected format',
        'partial_completion': 'Task partially completed',
        'hallucination': 'Generated incorrect information'
    }
    
    def classify_error(self, error):
        """Classify error based on characteristics"""
        if error['actual_output'] is None:
            return 'missing_context'
        
        if self.is_wrong_tool(error):
            return 'wrong_tool'
        
        if self.is_wrong_params(error):
            return 'wrong_parameters'
        
        if self.is_format_error(error):
            return 'output_format_error'
        
        if self.is_partial(error):
            return 'partial_completion'
        
        return 'logical_error'
```

### Solution Generation

```python
class SolutionGenerator:
    """Generate solutions from error patterns"""
    
    def generate_solution(self, error_pattern):
        """Generate improved prompt solution"""
        solution = {
            'error_type': error_pattern['error_type'],
            'common_context': error_pattern['common_context'],
            'improved_prompt_template': self.create_prompt_template(error_pattern),
            'tool_guidelines': self.create_tool_guidelines(error_pattern),
            'examples': self.create_examples(error_pattern)
        }
        
        return solution
    
    def create_prompt_template(self, error_pattern):
        """Create improved prompt template"""
        # Use LLM to generate improved prompt
        prompt = f"""
        Based on these errors:
        {error_pattern['examples']}
        
        Generate an improved prompt template that prevents these errors.
        """
        
        improved_template = llm.generate(prompt)
        return improved_template
```

---

## Integration with Agent Files

### Update CLAUDE.md

```python
class OfflineContextUpdater:
    """Update agent files with optimized prompts"""
    
    def update_claude_md(self, optimized_prompts, error_patterns):
        """Update CLAUDE.md with offline optimizations"""
        section = f"""## Offline-Optimized Prompts
*Last Updated: {datetime.now().isoformat()}*
*Optimized using DSPy with {len(error_patterns)} error patterns*

### Optimized Prompt Templates

"""
        
        for error_type, prompt in optimized_prompts.items():
            section += f"""#### {error_type.replace('_', ' ').title()}

**Problem**: {error_patterns[error_type]['description']}

**Optimized Prompt**:
```
{prompt}
```

**Usage**: Use this prompt when {error_patterns[error_type]['common_context']}

**Examples**:
"""
            for example in error_patterns[error_type]['examples'][:3]:
                section += f"- CLI: `{example['cli_command']}` | Prompt: {example['user_prompt']}\n"
            
            section += "\n"
        
        # Append to CLAUDE.md
        self.append_to_file('.claude/CLAUDE.md', section)
```

---

## Complete Workflow Example

```python
# 1. Collect session data (after sessions complete)
session_data_list = [
    load_session('session_001.json'),
    load_session('session_002.json'),
    load_session('session_003.json'),
    # ... more sessions
]

# 2. Run offline optimization
optimizer = OfflinePromptOptimizer()
results = optimizer.run_offline_optimization(session_data_list)

# 3. Review results
print(f"Found {len(results['error_patterns'])} error patterns")
print(f"Generated {len(results['optimized_prompts'])} optimized prompts")
print(f"Improvement: {results['improvement_metrics']['accuracy_gain']:.2%}")

# 4. Test optimized prompts
test_results = test_optimized_prompts(results['optimized_prompts'])

# 5. Deploy if improvements are significant
if test_results['accuracy'] > 0.85:  # 85% accuracy threshold
    optimizer.update_agent_files(
        results['optimized_prompts'],
        results['error_patterns']
    )
    print("✅ Optimized prompts deployed to agent files")
else:
    print("⚠️  Improvements not significant enough, need more training data")
```

---

## Key Differences: Offline vs Real-Time

| Aspect | Real-Time RL | Offline Optimization |
|--------|-------------|---------------------|
| **Timing** | During conversation | Between sessions |
| **Data** | Single turn | Full sessions |
| **Optimization** | Policy updates | Prompt optimization |
| **Testing** | Live feedback | Systematic testing |
| **Tool** | RL algorithms | DSPy optimizers |
| **Updates** | Immediate | Batch deployment |

**Both are important!**
- **Real-time**: Improves during conversation
- **Offline**: Systematically optimizes based on collected data

---

## DSPy Libraries Needed

```bash
pip install dspy
pip install dspy-ai  # Additional DSPy tools
```

### Key DSPy Components

- **Signatures**: Define input/output structure
- **Modules**: Reusable prompt components
- **Optimizers**: MIPRO, BootstrapFewShot
- **Evaluators**: Custom metrics for testing
- **Teleprompters**: Automatic prompt optimization

---

## Next Steps

1. **Collect Session Data**: Gather errors from agent sessions
2. **Set Up DSPy**: Install and configure DSPy
3. **Define Metrics**: Create evaluation metrics for CLI outputs
4. **Run Optimization**: Use DSPy to optimize prompts
5. **Test & Deploy**: Test optimized prompts, then update agent files

---

**Document Status**: Offline Optimization Design  
**Project**: SteerAI  
**Folder**: steerai  
**Purpose**: Batch learning for agent improvement (NOT real-time)  
**Key Tool**: DSPy for prompt optimization

