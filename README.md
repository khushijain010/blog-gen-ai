# AI Blog Generator

AI Blog Generator is an advanced, multi-agent system for generating professional, well-researched blog posts using the [Agno framework](https://github.com/agno-agi/agno). It supports leading LLM providers including **OpenAI**, **Gemini**, **Claude**, and **Grok**.

## Features

- **Multi-Agent Workflow:** Orchestrates research, content extraction, and writing using specialized agents.
- **Provider Flexibility:** Easily switch between OpenAI, Gemini, Claude, and Grok models.
- **Research Driven Content:** Finds, evaluates, and cites authoritative sources.
- **Content Scraping:** Extracts and summarizes article content for reference.
- **Gradio UI:** Simple web interface for generating and viewing blog posts.

## Getting Started

### 1. Clone the Repository

```sh
git clone https://github.com/khushijain010/blog-gen-ai.git
cd blog-gen-ai
```

### 2. Install Dependencies

```sh
uv venv --python 3.12
source .venv/bin/activate
uv sync
```

### 3. Run the App

```sh
uv run app.py
```

The Gradio interface will launch in your browser.

## Usage

1. Select your preferred LLM provider and model.
2. Enter your API key.
3. Choose an example topic or enter your own.
4. Click Generate Blog to create a post.

## Example Prompts

- How Generative AI is Changing the Way We Work
- The Science Behind Why Pizza Tastes Better at 2 AM
- How Rubber Ducks Revolutionized Software Development

## Project Structure

```
.
├── app.py                # Gradio web app
├── src/
│   ├── agents.py         # Agent definitions
│   ├── generator.py      # Blog post generation workflow
│   ├── model.py          # LLM model (OpenAI, Gemini, Claude, Grok)
│   ├── response_model.py # Pydantic models for responses
│   └── utils.py          # Utilities 
├── pyproject.toml
├── README.md
└── ...
```
## Newsletter

<div align="left">

[![Subscribe to AwesomeNeuron Newsletter](https://raw.githubusercontent.com/analyticalrohit/analyticalrohit/5ab83e498b11eefe57c91bc4f4cac10414276920/assets/subscribe_button.svg)](https://awesomeneuron.substack.com/)

</div>

<div style="text-align: left;">
📌 Join 1500+ ML enthusiasts and professionals from 90 countries.<br>
✅ Learn AI for FREE with visuals, easy-to-follow insights.<br>
✅ Get cutting-edge topics like GenAI, RAGs, and LLMs in your inbox every week.
</div>
<br>
<div style="text-align: left;">
    <a href="https://awesomeneuron.substack.com/">
        <img src="https://raw.githubusercontent.com/analyticalrohit/analyticalrohit/refs/heads/main/assets/awesomeneuron_logo.png" alt="AwesomeNeuron Newsletter">
</div>
<p align="center">
  <a href="https://awesomeneuron.substack.com/">
    <img src="https://raw.githubusercontent.com/analyticalrohit/analyticalrohit/refs/heads/main/assets/awesomeneuron_blog.gif" alt="AwesomeNeuron Newsletter">
  </a>
</p>
