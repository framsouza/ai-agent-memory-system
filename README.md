# Memory Enabled AI Agent

A demonstration of an AI agent with persistent memory capabilities using Google's AI Development Kit (ADK). The agent can store conversations and retrieve relevant information from past interactions across different sessions.

## Zero-Intervention Memory System

This implementation combines **Callback** and **PreLoad Memory Tool** for a fully automated memory system:

- **Automatic Storage**: `after_agent_callback` saves conversations after every response
- **Automatic Retrieval**: `preload_memory` loads memories into system instructions
- **Zero Manual Intervention**: No need for manual `add_session_to_memory()` calls

**What happens automatically:**
1. After every agent response → callback triggers
2. Session data → transferred to memory  
3. Framework handles everything seamlessly!

## Features

### 🤖 Fully Automated Memory
- **Zero Manual Intervention**: Framework handles all memory operations
- **Automatic Storage**: Callbacks save conversations after each response
- **Automatic Retrieval**: PreLoad memory tool provides context seamlessly
- **Cross-Session Recall**: Access memories across different conversation sessions

> **Note**: The ADK also provides a `load_memory` tool for reactive memory retrieval, where the agent decides when to search memory on-demand. This example demonstrates the proactive approach.

## Architecture

```mermaid
graph TB
    A[User Query] --> B[Runner]
    B --> C[LlmAgent]
    C --> D[preload_memory<br/>Proactive Memory]
    
    G[Session Service] --> H[Current Conversation]
    I[Memory Service] --> J[Long-term Storage]
    
    C --> K[Response]
    K --> L[auto_save_callback]
    L --> I
    
    D --> I
    
    subgraph "Memory Integration"
        I
        G
        H
        J
    end
    
    style D fill:#e1f5fe
    style L fill:#e8f5e8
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