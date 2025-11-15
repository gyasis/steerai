# SteerAI: SpecStory & Error Analysis System - Cliff Notes
## Learning from Mistakes to Improve Agent Performance

---

## Core Concept

**SpecStory** (or similar systems) analyze agent mistakes, learn from errors, and automatically update context files (like CLAUDE.md) to prevent repeating the same errors.

### The Problem
- Agents use wrong tools with wrong parameters
- Same mistakes repeated across sessions
- No learning from past failures
- Context files (CLAUDE.md) don't get updated with error prevention

### The Solution
- **Query & Analyze**: Query parts of sessions to identify mistakes
- **Error Collection**: Collect errors and their solutions
- **Context Update**: Feed analyzed mistakes to LLM to update CLAUDE.md
- **Prevention**: Future prompts automatically steer away from known errors

---

## How It Works

### 1. Error Detection & Collection

```python
class ErrorTracker:
    """Tracks agent errors and categorizes them"""
    
    def detect_error(self, agent_action, expected_outcome, actual_outcome):
        """Detect when agent makes a mistake"""
        errors = []
        
        # Wrong tool selection
        if agent_action.tool != expected_tool:
            errors.append({
                'type': 'wrong_tool',
                'used': agent_action.tool,
                'expected': expected_tool,
                'context': agent_action.context
            })
        
        # Wrong parameters
        if agent_action.tool == expected_tool:
            if agent_action.params != expected_params:
                errors.append({
                    'type': 'wrong_parameters',
                    'tool': agent_action.tool,
                    'used_params': agent_action.params,
                    'expected_params': expected_params
                })
        
        return errors
```

### 2. Error Analysis & Categorization

```python
class ErrorAnalyzer:
    """Analyzes errors to find patterns"""
    
    ERROR_TYPES = {
        'wrong_tool': 'Agent selected incorrect tool',
        'wrong_parameters': 'Tool used with incorrect parameters',
        'missing_context': 'Insufficient context for decision',
        'logical_error': 'Flawed reasoning in decision',
        'hallucination': 'Generated incorrect information'
    }
    
    def analyze_error_patterns(self, error_history):
        """Find common error patterns"""
        patterns = {}
        for error in error_history:
            error_type = error['type']
            if error_type not in patterns:
                patterns[error_type] = []
            patterns[error_type].append(error)
        
        return patterns
```

### 3. Solution Generation

```python
class SolutionGenerator:
    """Generates solutions to prevent errors"""
    
    def generate_prevention_rules(self, error_pattern):
        """Create rules to prevent specific errors"""
        rules = []
        
        if error_pattern['type'] == 'wrong_tool':
            rules.append({
                'condition': error_pattern['context'],
                'rule': f"Always use {error_pattern['expected']} instead of {error_pattern['used']}",
                'example': error_pattern
            })
        
        return rules
```

### 4. Context File Update

```python
class ContextUpdater:
    """Updates CLAUDE.md with error prevention rules"""
    
    def update_claude_md(self, error_analysis, solutions):
        """Update CLAUDE.md with learned lessons"""
        prevention_section = f"""
## Error Prevention Rules

### Common Mistakes to Avoid

{self.format_prevention_rules(solutions)}

### Tool Usage Guidelines

{self.format_tool_guidelines(error_analysis)}

### Parameter Patterns

{self.format_parameter_patterns(error_analysis)}
"""
        
        # Append or update CLAUDE.md
        self.append_to_claude_md(prevention_section)
```

---

## Libraries & Tools for Building This System

### 1. Error Tracking & Logging

#### **Sentry**
- **Purpose**: Error tracking and monitoring
- **Use Case**: Track agent errors in production
- **Install**: `pip install sentry-sdk`
- **Example**:
```python
import sentry_sdk
sentry_sdk.init(dsn="your-dsn")

try:
    agent.execute_action()
except AgentError as e:
    sentry_sdk.capture_exception(e)
    error_tracker.record(e)
```

#### **LogRocket**
- **Purpose**: Session replay and error tracking
- **Use Case**: Replay agent sessions to see where errors occurred
- **Features**: User session replay, error tracking

#### **Rollbar**
- **Purpose**: Real-time error tracking
- **Use Case**: Monitor agent errors with context
- **Install**: `pip install rollbar`

### 2. Experiment Tracking & Analysis

#### **Weights & Biases (W&B)**
- **Purpose**: Track experiments and errors
- **Use Case**: Log agent actions, errors, and outcomes
- **Install**: `pip install wandb`
- **Example**:
```python
import wandb

wandb.init(project="agent-error-tracking")
wandb.log({
    "error_type": "wrong_tool",
    "tool_used": "search_web",
    "tool_expected": "query_database",
    "context": user_query
})
```

#### **MLflow**
- **Purpose**: ML lifecycle management
- **Use Case**: Track agent performance and errors
- **Install**: `pip install mlflow`

#### **Arize AI**
- **Purpose**: LLM observability
- **Use Case**: Monitor LLM agent behavior, detect drift
- **Features**: Error detection, performance monitoring

### 3. Prompt Engineering & Management

#### **PromptLayer**
- **Purpose**: Prompt management and evaluation
- **Use Case**: Track prompt versions, evaluate performance
- **Install**: `pip install promptlayer`
- **Example**:
```python
import promptlayer

# Track prompt and response
response = promptlayer.track.prompt(
    request_id="req_123",
    prompt_name="agent_prompt",
    prompt_input_variables={"query": user_query},
    response=agent_response
)

# Log errors
if is_error(response):
    promptlayer.track.score(
        request_id="req_123",
        score=0,
        metadata={"error": error_details}
    )
```

#### **LangSmith**
- **Purpose**: LLM application monitoring
- **Use Case**: Track agent runs, detect errors, evaluate performance
- **Features**: Dataset curation, evaluation, debugging

#### **DSPy**
- **Purpose**: Prompt optimization
- **Use Case**: Automatically optimize prompts based on errors
- **Install**: `pip install dspy`
- **Example**:
```python
import dspy

# Use DSPy to optimize prompts based on error patterns
optimizer = dspy.MIPRO(metric=error_prevention_metric)
optimized_prompt = optimizer.compile(
    student=agent_module,
    trainset=error_corrections
)
```

### 4. Error Analysis & Pattern Detection

#### **Pandas**
- **Purpose**: Data analysis
- **Use Case**: Analyze error patterns, find correlations
- **Install**: `pip install pandas`
- **Example**:
```python
import pandas as pd

# Analyze error patterns
error_df = pd.DataFrame(error_history)
error_patterns = error_df.groupby('error_type').agg({
    'count': 'count',
    'common_context': lambda x: x.mode()[0]
})
```

#### **Scikit-learn**
- **Purpose**: Machine learning for pattern detection
- **Use Case**: Classify error types, predict likely errors
- **Install**: `pip install scikit-learn`

### 5. Context Management & Vector Storage

#### **Pinecone / Weaviate / Chroma**
- **Purpose**: Vector databases
- **Use Case**: Store error patterns, retrieve similar past errors
- **Install**: `pip install chromadb` or `pip install weaviate-client`
- **Example**:
```python
import chromadb

# Store error patterns
client = chromadb.Client()
collection = client.create_collection("error_patterns")

collection.add(
    documents=[error_description],
    metadatas=[{"error_type": "wrong_tool", "solution": solution}],
    ids=[error_id]
)

# Retrieve similar errors
similar_errors = collection.query(
    query_texts=[current_context],
    n_results=5
)
```

### 6. LLM Integration for Context Updates

#### **OpenAI / Anthropic / Gemini APIs**
- **Purpose**: Generate context updates
- **Use Case**: Use LLM to analyze errors and generate CLAUDE.md updates
- **Example**:
```python
from openai import OpenAI
client = OpenAI()

def generate_claude_md_update(error_analysis):
    """Use LLM to generate prevention rules"""
    prompt = f"""
    Analyze these agent errors and generate prevention rules for CLAUDE.md:
    
    Errors: {error_analysis}
    
    Generate a markdown section with:
    1. Common mistakes to avoid
    2. Tool usage guidelines
    3. Parameter patterns
    4. Examples of correct usage
    """
    
    response = client.chat.completions.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}]
    )
    
    return response.choices[0].message.content
```

### 7. File Management & Version Control

#### **GitPython**
- **Purpose**: Git operations
- **Use Case**: Track changes to CLAUDE.md, version control
- **Install**: `pip install GitPython`
- **Example**:
```python
from git import Repo

repo = Repo('.')
# Update CLAUDE.md
# Commit changes
repo.index.add(['.claude/CLAUDE.md'])
repo.index.commit('Update CLAUDE.md with error prevention rules')
```

#### **Watchdog**
- **Purpose**: File system monitoring
- **Use Case**: Monitor when CLAUDE.md changes, trigger updates
- **Install**: `pip install watchdog`

### 8. Schema Validation

#### **Pydantic**
- **Purpose**: Data validation
- **Use Case**: Validate tool parameters before execution
- **Install**: `pip install pydantic`
- **Example**:
```python
from pydantic import BaseModel, ValidationError

class ToolParams(BaseModel):
    tool_name: str
    parameters: dict
    
    def validate_parameters(self):
        """Validate parameters against tool schema"""
        try:
            # Check against known good parameters
            return True
        except ValidationError as e:
            error_tracker.record({
                'type': 'wrong_parameters',
                'error': str(e)
            })
            return False
```

#### **JSON Schema**
- **Purpose**: Schema validation
- **Use Case**: Validate tool call schemas
- **Install**: `pip install jsonschema`

### 9. Testing & Evaluation

#### **Pytest**
- **Purpose**: Testing framework
- **Use Case**: Test error detection, validate solutions
- **Install**: `pip install pytest`

#### **Promptfoo**
- **Purpose**: LLM evaluation
- **Use Case**: Test prompts, evaluate error prevention
- **Install**: `npm install -g promptfoo`

---

## Complete System Architecture

```python
class SpecStorySystem:
    """Complete error analysis and prevention system"""
    
    def __init__(self):
        self.error_tracker = ErrorTracker()
        self.error_analyzer = ErrorAnalyzer()
        self.solution_generator = SolutionGenerator()
        self.context_updater = ContextUpdater()
        self.vector_db = ChromaDB()  # Store error patterns
        self.llm_client = OpenAI()
    
    def process_agent_session(self, session_data):
        """Process entire session to find errors"""
        errors = []
        
        for action in session_data.actions:
            # Detect errors
            detected_errors = self.error_tracker.detect_error(
                action, action.expected, action.actual
            )
            errors.extend(detected_errors)
        
        # Analyze patterns
        patterns = self.error_analyzer.analyze_error_patterns(errors)
        
        # Generate solutions
        solutions = self.solution_generator.generate_prevention_rules(patterns)
        
        # Store in vector DB for future retrieval
        self.vector_db.store_error_patterns(patterns, solutions)
        
        # Update CLAUDE.md
        claude_md_update = self.generate_claude_md_update(patterns, solutions)
        self.context_updater.update_claude_md(claude_md_update)
        
        return solutions
    
    def generate_claude_md_update(self, patterns, solutions):
        """Use LLM to generate CLAUDE.md update"""
        prompt = f"""
        Based on these error patterns and solutions, generate an update 
        for CLAUDE.md that will prevent these errors in the future.
        
        Error Patterns: {patterns}
        Solutions: {solutions}
        
        Generate a markdown section with:
        - Common mistakes to avoid
        - Tool selection guidelines
        - Parameter validation rules
        - Examples of correct usage
        """
        
        response = self.llm_client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}]
        )
        
        return response.choices[0].message.content
    
    def query_similar_errors(self, current_context):
        """Retrieve similar past errors to prevent repeats"""
        similar_errors = self.vector_db.query(
            query_text=current_context,
            n_results=5
        )
        
        # Add to prompt to prevent same errors
        prevention_context = self.format_prevention_context(similar_errors)
        return prevention_context
```

---

## Implementation Checklist

### Phase 1: Error Detection
- [ ] Set up error tracking (Sentry/LogRocket)
- [ ] Implement error detection for wrong tools
- [ ] Implement error detection for wrong parameters
- [ ] Log all agent actions and outcomes

### Phase 2: Error Analysis
- [ ] Categorize error types
- [ ] Find error patterns
- [ ] Identify root causes
- [ ] Store errors in vector database

### Phase 3: Solution Generation
- [ ] Generate prevention rules
- [ ] Create tool usage guidelines
- [ ] Document parameter patterns
- [ ] Create examples of correct usage

### Phase 4: Context Updates
- [ ] Integrate LLM for generating updates
- [ ] Update CLAUDE.md automatically
- [ ] Version control changes
- [ ] Test that updates prevent errors

### Phase 5: Prevention Integration
- [ ] Query similar errors before agent actions
- [ ] Add prevention context to prompts
- [ ] Validate tool parameters before execution
- [ ] Monitor error reduction

---

## Key Libraries Summary

| Category | Library | Purpose | Install |
|----------|---------|---------|---------|
| **Error Tracking** | Sentry | Error monitoring | `pip install sentry-sdk` |
| **Error Tracking** | Rollbar | Real-time errors | `pip install rollbar` |
| **Experiment Tracking** | W&B | Track experiments | `pip install wandb` |
| **LLM Observability** | LangSmith | Monitor LLM apps | `pip install langsmith` |
| **Prompt Management** | PromptLayer | Prompt tracking | `pip install promptlayer` |
| **Prompt Optimization** | DSPy | Auto-optimize prompts | `pip install dspy` |
| **Vector DB** | Chroma | Store error patterns | `pip install chromadb` |
| **Data Analysis** | Pandas | Analyze patterns | `pip install pandas` |
| **Validation** | Pydantic | Validate parameters | `pip install pydantic` |
| **File Monitoring** | Watchdog | Monitor file changes | `pip install watchdog` |
| **Git Operations** | GitPython | Version control | `pip install GitPython` |
| **LLM APIs** | OpenAI | Generate updates | `pip install openai` |

---

## Example: Complete Error Prevention Flow

```python
# 1. Agent makes error
agent_action = {
    'tool': 'search_web',  # Wrong tool
    'params': {'query': 'user data'},
    'expected_tool': 'query_database',
    'expected_params': {'table': 'users', 'id': 123}
}

# 2. Error detected
error = error_tracker.detect_error(agent_action)
# Returns: {'type': 'wrong_tool', 'used': 'search_web', 'expected': 'query_database'}

# 3. Error stored and analyzed
error_analyzer.record(error)
patterns = error_analyzer.find_patterns()
# Finds: "When querying user data, always use query_database, not search_web"

# 4. Solution generated
solution = {
    'rule': 'For user data queries, use query_database tool',
    'condition': 'query contains "user data"',
    'correct_tool': 'query_database',
    'correct_params': {'table': 'users'}
}

# 5. CLAUDE.md updated
claude_update = """
## Error Prevention: User Data Queries

**Mistake**: Using `search_web` tool for user data queries
**Correct**: Always use `query_database` tool with table parameter
**Example**: 
- Wrong: `search_web(query="user data")`
- Correct: `query_database(table="users", id=123)`
"""

context_updater.append_to_claude_md(claude_update)

# 6. Future prevention
# Before next agent action, query similar errors
similar_errors = vector_db.query(current_context)
# Add to prompt: "Remember: For user data, use query_database, not search_web"
```

---

## Next Steps

1. **Research SpecStory** - Find actual SpecStory implementation or similar
2. **Build Error Tracker** - Start with Sentry + custom error detection
3. **Implement Analysis** - Use Pandas + vector DB for pattern detection
4. **Create Update System** - LLM-powered CLAUDE.md updates
5. **Test & Iterate** - Validate that errors decrease over time

---

**Document Status**: Cliff Notes / Research  
**Project**: SteerAI  
**Folder**: steerai  
**Purpose**: Error analysis and prevention system design

