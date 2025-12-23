# LangGraph Demo

A chatbot that intelligently routes user messages to specialized agents using LangGraph.

## How it works

The system classifies incoming messages as either **emotional** or **logical**, then routes them to the appropriate agent:

- **Therapist Agent**: Provides empathetic, emotional support for personal problems and feelings
- **Logical Agent**: Delivers factual, evidence-based responses for informational queries

## Usage

```bash
python main.py
```

Type your message and press Enter. Type `exit` to quit.

## Architecture

Built with LangGraph's StateGraph, featuring:

- Message classification using structured LLM output
- Conditional routing based on message type
- Two specialized agent nodes (therapist and logical)
