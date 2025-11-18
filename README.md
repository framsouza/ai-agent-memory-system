# Memory Enabled AI Agent

A demonstration of an AI agent with persistent memory capabilities using Google's AI Development Kit (ADK). The agent can store conversations and retrieve relevant information from past interactions across different sessions.

## Zero-Intervention Memory System

This implementation combines **Callback** and **PreLoad Memory Tool** for a fully automated memory system:

- **Automatic Storage**: `after_agent_callback` triggers when the agent finishes each turn
- **Automatic Retrieval**: `preload_memory` loads memories into system instructions
- **Zero Manual Intervention**: No need for manual `add_session_to_memory()` calls

**What happens automatically:**
1. Agent finishes a turn → callback triggers
2. Callback accesses memory service via `callback_context`
3. Session data → automatically transferred to memory  
4. Framework handles everything seamlessly!

## How Callbacks Work

For automatic memory storage, we use `after_agent_callback`. This function triggers every time the agent finishes a turn, then calls `add_session_to_memory()` to persist the conversation automatically.

**The Challenge**: How does our callback function actually access the memory service and current session?

**The Solution**: `callback_context` - ADK automatically passes this special parameter to callback functions, providing access to the Memory Service and other runtime components.

**How we use it**: In our callback, we access the memory service and current session to automatically save conversation data after each turn.

## Features

### Fully Automated Memory
- **Zero Manual Intervention**: Framework handles all memory operations
- **Automatic Storage**: Callbacks save conversations after each agent turn
- **Automatic Retrieval**: PreLoad memory tool provides context seamlessly
- **Cross-Session Recall**: Access memories across different conversation sessions

> **Note**: The ADK also provides a `load_memory` tool for reactive memory retrieval, where the agent decides when to search memory on-demand. This example demonstrates the proactive approach.

## Architecture

```mermaid
graph TB
    A[User Query] --> B[Runner]
    B --> C[LlmAgent]
    C --> D[preload_memory<br/>Loads memories into<br/>system instructions]
    
    G[Session Service] --> H[Current Conversation]
    I[Memory Service] --> J[Long-term Storage]
    
    C --> K[Agent Response]
    K --> L[after_agent_callback<br/>Triggers when turn finishes]
    L --> M[callback_context<br/>Provides access to<br/>memory service & session]
    M --> I
    
    D --> I
    
    subgraph "Automated Memory System"
        I
        G
        H
        J
    end
    
    style D fill:#e1f5fe
    style L fill:#e8f5e8
    style M fill:#fff3e0
```

## How It Works

### 1. **Initialize Memory Service**
```python
memory_service = InMemoryMemoryService()
```

### 2. **Auto-Save with Callbacks**
```python
async def auto_save_to_memory(callback_context):
    """Automatically save session to memory after each agent turn."""
    await callback_context._invocation_context.memory_service.add_session_to_memory(
        callback_context._invocation_context.session
    )
```

### 3. **Agent with Memory Tools**
```python
root_agent = LlmAgent(
    model=Gemini(model="gemini-2.5-flash-lite"),
    tools=[preload_memory],  # Proactive memory loading
    after_agent_callback=auto_save_to_memory,
)
```

### 4. **Runner Configuration**
```python
runner = Runner(
    agent=root_agent,
    session_service=session_service,
    memory_service=memory_service,
)
```

## Example Usage

The agent can remember information across different sessions:

**Session 1:**
```
User: I gifted a new toy to my nephew on his 1st birthday!
Agent: That's wonderful! A toy is a perfect gift for a 1-year-old.
```

**Session 2 (Different session ID):**
```
User: What did I gift my nephew?
Agent: You gifted a new toy to your nephew on his 1st birthday!
```

## Key Components

- **Memory Service**: Handles long-term storage and retrieval
- **Session Service**: Manages current conversations
- **Auto-save Callback**: Automatically stores conversations
- **Memory Tools**: Enable the agent to access stored memories
- **Cross-session Memory**: Access memories from any session

## Setup Requirements

1. Google API Key in environment variables
2. Google AI Development Kit (ADK)
3. Python 3.8+

## Running the Demo

```bash
python agent.py
```

The demo shows how the agent remembers gift information across different conversation sessions, demonstrating persistent memory