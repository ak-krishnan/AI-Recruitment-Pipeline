# 👔 Recruitment Pipeline

An AI-powered recruitment system that automates candidate sourcing, screening, and evaluation. Multiple agents collaborate to find, assess, and rank candidates for open positions.

## ✨ Features

- Automated candidate sourcing
- Resume screening and analysis
- Skill matching and evaluation
- Candidate ranking and recommendations
- YAML-based configuration

## 📋 Prerequisites

- **Python** 3.10 or higher (recommended: 3.10–3.12)
- **UV** package manager ([install guide](https://docs.astral.sh/uv/getting-started/installation/)) — or use `pip`
- API keys as listed below

## 🚀 Installation

1. **Clone or download** this project:
   ```bash
   git clone <repo-url>
   cd recruitment
   ```

2. **Create environment file**:
   ```bash
   cp .env.example .env
   ```

3. **Set your API keys** in the `.env` file (see Configuration below)

4. **Install dependencies**:
   ```bash
   uv sync
   ```

## ⚙️ Configuration

Create a `.env` file with the following variables:

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | Your OpenAI API key (https://platform.openai.com/api-keys) |
| `SERPER_API_KEY` | Google Serper API key for search (optional) |

## ▶️ Usage

Run the project:
```bash
uv run python -m recruitment.main
```

## 📁 Project Structure

```
recruitment/
├── .env.example          # Environment variables template
├── pyproject.toml        # Dependencies and project config
├── README.md             # This file
└── src/
    └── recruitment/
        ├── __init__.py
        ├── main.py       # Entry point
        ├── crew.py       # Crew definition
        └── config/
            ├── agents.yaml  # Agent configurations
            └── tasks.yaml   # Task configurations
```

## 🔍 How It Works

1. **Position Definition**: Define the role requirements
2. **Candidate Sourcing**: Agents search for potential candidates
3. **Screening**: Resumes are analyzed against requirements
4. **Evaluation**: Candidates are scored and ranked
5. **Output**: Ranked list of candidates with evaluation details

## 🤖 Model

This project uses **GPT-4o** by default. You can modify the model in the configuration files.

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError` | Run `uv sync` to install dependencies |
| API key errors | Check your `.env` file has valid API keys |
| Rate limiting | Add delays or switch to a different model |
| Python version error | Use Python 3.10–3.12 |
| `uv` not found | Install UV: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

## 📄 License

This project is released under the MIT License.

---

*Built with [CrewAI](https://github.com/crewAIInc/crewAI) — Platform for Multi AI Agents Systems*
