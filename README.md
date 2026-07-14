# Minto-Math-expert-agent

Minto is a friendly conversational Math expert agent built with LangChain and Groq's `llama-3.3-70b-versatile` model. It remembers conversation history per session and answers math queries in a concise, friendly tone — politely declining anything outside math.

## Features

- Conversational memory using `RunnableWithMessageHistory` (per-session chat history)
- Powered by Groq's `llama-3.3-70b-versatile` LLM
- Friendly intro on first interaction
- Answers only math-related queries; politely refuses everything else

## Tech Stack

- Python 3.11
- LangChain
- Groq API (`langchain-groq`)

## Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/MuhammadSuffian/Minto-Math-expert-agent.git
   cd Minto-Math-expert-agent
   ```

2. Install dependencies:
   ```bash
   pip install langchain langchain-groq
   ```

3. Set your Groq API key as an environment variable:
   ```bash
   export GROQ_API_KEY="your_api_key_here"   # On Windows: set GROQ_API_KEY=your_api_key_here
   ```

4. Open and run `Minto-Math-expert-agent.ipynb` in Jupyter Notebook / JupyterLab.

## Usage

```python
response = conversation.invoke(
    {"input": "What is 5*545-454/465+"},
    config={"configurable": {"session_id": "user1"}}
)
print(response.content)
```

## License

MIT
