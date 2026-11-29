# Week 5 – LLM chat with CI/CD

Linux course week 5. A Flask chat where you can talk to a language model
(qwen2.5:1.5b) running on my own cPouta server with Ollama. Messages are saved
to MariaDB. GitHub Actions tests the code and deploys it on every push to main.

- Chat: http://195.148.21.19/viikko5/
- Documentation: http://195.148.21.19/viikko5/docs

Based on the course material (villemajava.com/linuxcicd/ollama).

## Files

- `app.py`, `db.py` – Flask app and database code
- `test_app.py` – tests (Ollama and database are mocked)
- `templates/`, `static/` – chat page and docs page
- `deploy/` – Nginx snippet, systemd service, database schema
- `scripts/server-setup.sh` – run once on the server
- `scripts/deploy.sh` – GitHub Actions runs this on the server
- `.github/workflows/ci-cd.yml` – the pipeline

## Setup

You need an Ubuntu server where the `ubuntu` user has sudo (default in
cPouta) and ports 22 and 80 are open, and the GitHub CLI (`gh`) on your own
computer. Fork or clone this repository first.

1. Copy the setup script to the server and run it as ubuntu (not with sudo):
   ```
   scp scripts/server-setup.sh ubuntu@<server-ip>:~
   ssh ubuntu@<server-ip>
   bash server-setup.sh qwen2.5:1.5b
   ```
   It installs Ollama and the model, creates the `chatapp` user and database
   and writes the database password to `/etc/chatapp/chatapp.env`.

2. Add the snippet to the existing Nginx site (only once):
   ```
   sudo cp /etc/nginx/sites-available/default ~/default.bak
   sudo nano /etc/nginx/sites-available/default
   # add inside the server { } block:  include snippets/chatapp.conf;
   sudo nginx -t && sudo systemctl reload nginx
   ```

3. Make a separate SSH key for GitHub Actions on your own computer:
   ```
   ssh-keygen -t ed25519 -f ~/.ssh/cpouta_deploy -N "" -C "github-actions-deploy"
   ssh-copy-id -f -i ~/.ssh/cpouta_deploy.pub ubuntu@<server-ip>
   ssh -i ~/.ssh/cpouta_deploy -o IdentitiesOnly=yes ubuntu@<server-ip> "echo works"
   ```

4. Add the repository secrets:
   ```
   gh secret set CPOUTA_HOST --body "<server-ip>"
   gh secret set CPOUTA_USER --body "ubuntu"
   gh secret set CPOUTA_SSH_KEY < ~/.ssh/cpouta_deploy
   ssh-keygen -F <server-ip> | grep -v '^#' | gh secret set CPOUTA_KNOWN_HOSTS
   ```

5. Push to main. GitHub Actions runs the tests and deploys the app to
   `/opt/chatapp/app`. Open `http://<server-ip>/viikko5/`.

## Deploy

Push to main. The pipeline runs ruff and pytest first. If they pass it copies
the code to the server with rsync, runs `deploy.sh` and checks that
`/viikko5/health` shows the new commit SHA. Pull requests only run the tests.

## Run locally

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
ruff check .
pytest
flask --app app run --debug
```

The chat needs Ollama to answer, but the pages open without it.
