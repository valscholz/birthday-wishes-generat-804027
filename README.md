# Joe Rogan–Style Birthday Message Agent (Parody/AI-Generated)

Users want a personalized, entertaining birthday message written in the recognizable style of Joe Rogan that incorporates a user-provided topic. The agent must deliver a high-quality, tailored message quickly, while clearly disclosing that it is an AI-generated parody and not an actual message from Joe Rogan.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
