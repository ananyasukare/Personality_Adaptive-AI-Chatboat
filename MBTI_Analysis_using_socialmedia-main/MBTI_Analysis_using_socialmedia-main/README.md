# Personality Adaptive AI Chatboat

Lightweight Flask app that analyzes social-media text to provide MBTI-style personality insights and an adaptive chat UI.

**Demo Preview**

![App Preview](flask_model_app/static/preview.png)

If you don't have the image, here's a quick textual preview:

```
+-------------------------------
| MBTI Adaptive AI Chat (UI)   |
| ---------------------------  |
| [Chat area]                  |
| [User input]  [Send]         |
| ---------------------------  |
| Personality: INFP             |
-------------------------------
```

**Project layout**

- `flask_model_app/` — Flask app and templates
- `flask_model_app/templates/` — HTML templates (`index.html`, `quiz.html`, etc.)
- `flask_model_app/static/` — CSS and static assets
- `flask_model_app/.env.example` — example environment variables (already added)

**Quick start (Windows / PowerShell)**

1. Create a virtual environment and activate it:

```powershell
cd flask_model_app
python -m venv .venv
. .venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirement.txt
```

3. Create a local `.env` file in `flask_model_app/` with the variables from `.env.example`:

```text
HF_TOKEN=your_huggingface_token_here
```

4. Run the app (example; the project contains `app.py` / `main.py` — use whichever starts the server):

```powershell
python main.py
# or
python app.py
```

5. Open the browser at `http://127.0.0.1:5000/`.

**Deployment notes**

- Do NOT commit `.env` or secrets — use the repository `.gitignore` and `flask_model_app/.env.example`.
- Configure real environment variables in your deployment platform (Heroku, Render, Railway, Azure, etc.) rather than committing them.
- If you use GitHub Actions, add tokens to `Settings → Secrets and variables → Actions` and reference them in workflows.

**Security**

- If a secret was ever pushed, rotate it immediately (regenerate tokens). The repo was cleaned to remove a leaked HF token — ensure you've regenerated any exposed tokens.

**Contributing**

- Feel free to open issues or PRs. If you add new environment variables, update `flask_model_app/.env.example`.

**License**

Add license information here if applicable.
