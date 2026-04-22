🌐 **Languages:** [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎯 Soc Ops

### **Break the Ice. Win the Game. Make Connections.**

An interactive social bingo experience designed to turn awkward mixers into memorable networking events. Get people talking, mingling, and making real connections.

[🎮 **Play Now**](#-quick-start) • [📖 **Learn**](#-workshop--lab-guide) • [🛠️ **Build**](#-development)

</div>

---

## 🎮 What is Soc Ops?

Imagine a bingo card—but instead of numbers, it has fun prompts like _"Find someone who's been to 3+ countries"_ or _"Chat with someone who loves the same hobby as you."_ Players mingle with others at the event to find people matching each question. First to get **5 in a row**? They win! 

Perfect for:
- **Corporate team-building events** 🏢
- **Conference networking** 🎤
- **University mixers & freshers events** 🎓
- **Meetup icebreakers** 👥
- **Weddings & celebrations** 🎉

---

## ✨ Features

- 🎲 **Randomly generated bingo cards** – unique experience every game
- 📱 **Mobile-first design** – play on any device
- ⚡ **Real-time gameplay** – instant win detection
- 🎨 **Customizable prompts** – tailor questions to your event
- 🚀 **Lightweight & fast** – built with FastAPI & vanilla JavaScript
- 📝 **Easy to customize** – modify questions in `data.py`

---

## 🚀 Quick Start

### Prerequisites
- Python 3.13+
- `uv` package manager (or `pip`)

### 1️⃣ Install Dependencies
```bash
# Using uv (recommended)
uv sync

# Or with pip
pip install -e .
```

### 2️⃣ Run the Game
```bash
uv run soc-ops
```

The game will start at **`http://localhost:8000`** 🎮

---

## 🛠️ Development

### Project Structure
```
app/
├── main.py              # FastAPI application
├── game_logic.py        # Core bingo game logic
├── game_service.py      # Session management
├── data.py              # Bingo prompts & questions
├── models.py            # Data models
├── templates/           # HTML templates (Jinja2)
└── static/              # CSS, JavaScript, assets
tests/                   # Pytest test suite
```

### Tech Stack
- **Backend:** FastAPI, Uvicorn
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Templating:** Jinja2
- **Session Management:** Starlette middleware

### Running Tests
```bash
uv run pytest
```

### Code Quality
```bash
# Format & lint with Ruff
uv run ruff check app/ tests/
uv run ruff format app/ tests/
```

---

## 📖 Workshop & Lab Guide

Learning by building? We have a comprehensive lab guide walking you through creating this project with **GitHub Copilot**.

| Part | Topic | Duration |
|------|-------|----------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | Setup |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | ~30 min |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | ~45 min |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master Agent | ~40 min |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | ~45 min |

📝 **[Start with Part 00 →](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)**

*All lab guides are also available offline in the [`workshop/`](workshop/) folder.*

---

## 🎨 Customization

### Change the Bingo Prompts

Edit `app/data.py` to add your own questions:

```python
QUESTIONS = [
    "Find someone who's been to 3+ countries",
    "Chat with someone who shares your favorite hobby",
    "Find someone born in a different month than you",
    # Add more questions here!
]
```

### Style & Branding

CSS is in `app/static/css/app.css`. Customize colors, fonts, and layout to match your brand.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🤝 Contributing

We love contributions! Check out [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Have ideas? Found a bug? Open an [issue](https://github.com/ajiths11/my-soc-ops-python/issues) or submit a [pull request](https://github.com/ajiths11/my-soc-ops-python/pulls).

---

## 💬 Questions? Need Help?

- 📖 See [SUPPORT.md](SUPPORT.md) for common issues
- 🔒 Security concerns? Check [SECURITY.md](SECURITY.md)
- 📋 Our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) applies to all interactions

---

<div align="center">

**Made with ❤️ to help people connect** • [Star us on GitHub!](https://github.com/ajiths11/my-soc-ops-python) ⭐

</div>
