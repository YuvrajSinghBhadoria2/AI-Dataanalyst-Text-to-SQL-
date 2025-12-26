# AI Data Analyst - Text-to-SQL

AI Data Analyst is an intelligent application that converts natural language queries into SQL queries and executes them against a database. It leverages large language models (LLMs) to understand user questions and generate appropriate SQL commands.

## Features

- Natural language to SQL conversion
- Interactive Streamlit frontend
- Database schema inspection
- Fast mock responses for development
- Integration with Ollama for AI processing

## Tech Stack

- Python
- SQLAlchemy (for database operations)
- Streamlit (for the web interface)
- LangChain (for LLM integration)
- Ollama (for local LLM inference)

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   uv sync
   ```
3. Make sure you have Ollama installed and running with the `deepseek-r1:8b` model:
   ```bash
   ollama pull deepseek-r1:8b
   ```

## Usage

1. Start the Streamlit app:
   ```bash
   streamlit run frontend.py
   ```
2. Open your browser to the provided URL
3. Enter your natural language query in the text area
4. Click "Analyze" to get the results

## Project Structure

- `main.py` - Core logic for schema extraction and SQL generation
- `frontend.py` - Streamlit interface
- `pyproject.toml` - Project dependencies

## How It Works

1. The application inspects the database schema using SQLAlchemy
2. User enters a natural language query
3. The query is processed by an LLM to generate appropriate SQL
4. The SQL is executed against the database
5. Results are returned to the user

## Mock Mode

For faster development and testing, the application can run in mock mode without requiring the LLM, providing instant responses.