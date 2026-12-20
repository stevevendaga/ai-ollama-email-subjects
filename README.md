# Local AI email subject generator with Ollama

Llama drafts multiple subject lines from a campaign brief through Ollama's OpenAI-compatible endpoint.

[Read the notebook](main.ipynb)

## Try it

Replace the sample brief with a workshop invitation. Check that each suggestion retains the audience and avoids invented discounts.

## Setup

Start Ollama and run `ollama pull llama3.2`. The client expects port 11434.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```
