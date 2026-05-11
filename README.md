# Deploying a FastAPI + React Application to Hostinger VPS with a GoDaddy Domain

## A Complete Step-by-Step Guide for Beginners

---

## Table of Contents

1. [Introduction & Overview](#introduction--overview)
2. [Prerequisites](#prerequisites)
3. [Step-by-Step Deployment](#step-by-step-deployment)
   - [Step 1 — Prepare Your Project Locally](#step-1--prepare-your-project-locally)
   - [Step 2 — Push Your Project to GitHub](#step-2--push-your-project-to-github)
   - [Step 3 — Connect to Your Hostinger VPS](#step-3--connect-to-your-hostinger-vps)
   - [Step 4 — Set Up the VPS Environment](#step-4--set-up-the-vps-environment)
   - [Step 5 — Clone Your Project on the VPS](#step-5--clone-your-project-on-the-vps)
   - [Step 6 — Set Up Python Virtual Environment & Install Dependencies](#step-6--set-up-python-virtual-environment--install-dependencies)
   - [Step 7 — Build the React Frontend](#step-7--build-the-react-frontend)
   - [Step 8 — Test the FastAPI Backend](#step-8--test-the-fastapi-backend)
   - [Step 9 — Create a Systemd Service for FastAPI](#step-9--create-a-systemd-service-for-fastapi)
   - [Step 10 — Configure Nginx](#step-10--configure-nginx)
   - [Step 11 — Point Your GoDaddy Domain to Hostinger](#step-11--point-your-godaddy-domain-to-hostinger)
   - [Step 12 — Install SSL Certificate (HTTPS)](#step-12--install-ssl-certificate-https)
4. [Verification & Testing](#verification--testing)
5. [Troubleshooting Common Issues](#troubleshooting-common-issues)
6. [Best Practices & Tips](#best-practices--tips)
7. [Quick Reference Commands](#quick-reference-commands)

---

## Introduction & Overview

This guide walks you through deploying a full-stack web application with a **FastAPI backend** and a **React.js frontend** to a **Hostinger VPS**, using a custom domain purchased from **GoDaddy**.

By the end of this guide, your application will be:
- Accessible at your custom domain (e.g. `https://yourdomain.com`)
- Secured with a free SSL certificate (HTTPS)
- Automatically restarted if the server reboots or crashes
- Served efficiently through Nginx as a reverse proxy

### How It All Works Together

```
User Browser
     │
     ▼
GoDaddy DNS (points yourdomain.com → VPS IP)
     │
     ▼
Hostinger VPS (Ubuntu)
     │
     ├── Nginx (port 80/443)
     │       ├── / → serves React build folder (frontend)
     │       └── /api/ → proxies to FastAPI (backend)
     │
     └── FastAPI via Gunicorn (port 8000, internal only)
```

---

## Prerequisites

Before you begin, make sure you have the following ready:

### Accounts & Services
- A **Hostinger VPS** plan (KVM 1 or higher) — shared hosting will NOT work
- A domain name registered on **GoDaddy**
- A **GitHub** account with your project pushed to a repository

### Local Machine Requirements
- **Node.js** and **npm** installed
- **Python 3** and **pip** installed
- **Git** installed
- A terminal (Command Prompt, PowerShell, or any terminal on Mac/Linux)

### Project Requirements
- Your FastAPI app must have a `requirements.txt` file
- Your React app must be set up with `npm run build` support
- Know the name of your FastAPI entry file (e.g. `main.py`, `server.py`, `app.py`)
- Know the name of your FastAPI app variable (usually `app` as in `app = FastAPI()`)

> 💡 **Tip:** Your FastAPI entry point and variable name determine the Gunicorn start command. For example, if your file is `server.py` and your variable is `app`, the command will be `server:app`.

---

## Step-by-Step Deployment

---

### Step 1 — Prepare Your Project Locally

Before pushing to GitHub, you need to prepare both the frontend and backend for production.

#### 1a. Build the React Frontend

Navigate to your frontend folder and create a production build:

```bash
cd your-project-folder
npm run build
```

This creates a `/build` folder containing optimized static files that will be served by Nginx.

> ⚠️ **Common Issue:** If you get `'craco' is not recognized`, install it first:
> ```bash
> npm install @craco/craco --save-dev --legacy-peer-deps
> npm run build
> ```

> ⚠️ **Dependency Conflicts:** If you see `ERESOLVE unable to resolve dependency tree`, use:
> ```bash
> npm install --legacy-peer-deps
> npm run build
> ```

#### 1b. Freeze Python Dependencies

Navigate to your backend folder and generate the requirements file:

```bash
cd backend
pip freeze > requirements.txt
```

This saves all your Python package versions so the exact same packages can be installed on the server.

#### 1c. Create a `.gitignore` File

In your project root, create a `.gitignore` file to avoid pushing unnecessary files:

```
node_modules/
venv/
.env
__pycache__/
*.pyc
*.pyo
.DS_Store
```

> ⚠️ **Warning:** Never push your `.env` file to GitHub. It contains sensitive credentials like database passwords and API keys.

---

### Step 2 — Push Your Project to GitHub

#### 2a. Initialize Git and Push

```bash
git init
git add .
git commit -m "initial commit"
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

> 💡 **Tip:** If your branch is named `master` instead of `main`, use:
> ```bash
> git branch -M main
> git push -u origin main
> ```

#### 2b. Verify on GitHub

Go to your GitHub repository in the browser and confirm all your project files are there, including:
- `backend/` folder with `requirements.txt`
- `src/`, `public/`, `package.json` (frontend files)

> ⚠️ **Warning:** If your backend folder is missing from GitHub, explicitly add it:
> ```bash
> git add backend/
> git commit -m "add backend folder"
> git push origin main
> ```

---

### Step 3 — Connect to Your Hostinger VPS

#### 3a. Find Your VPS IP Address

1. Log in to [hpanel.hostinger.com](https://hpanel.hostinger.com)
2. Go to **VPS** in the left sidebar
3. Click on your VPS
4. Copy the **IPv4 address** (e.g. `82.29.162.65`)

#### 3b. SSH Into Your Server

Open your terminal and run:

```bash
ssh root@YOUR_VPS_IP
```

Replace `YOUR_VPS_IP` with your actual IP address.

The first time you connect, you will see:

```
The authenticity of host 'xx.xx.xx.xx' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and press Enter. Then enter your root password (sent to your email by Hostinger when the VPS was created).

Once logged in, your terminal prompt will change to:

```
root@srv:~#
```

> 💡 **Tip:** This means you are now "inside" your server. Every command you type from here runs on the Hostinger VPS, not your local machine. Type `exit` to return to your local machine anytime.

---

### Step 4 — Set Up the VPS Environment

Update the system and install required packages:

```bash
apt update && apt upgrade -y
```

Install Python, Nginx, and Git:

```bash
apt install -y python3 python3-pip python3-venv nginx git
```

> ⚠️ **Node.js & npm Issue:** If your VPS already has Node.js installed via NodeSource, installing npm via apt may cause conflicts. Instead, install npm like this:
> ```bash
> corepack enable
> npm --version
> ```
> If that does not work, try:
> ```bash
> curl -qL https://www.npmjs.com/install.sh | sh
> ```

Verify all tools are installed:

```bash
python3 --version
node --version
npm --version
nginx -v
git --version
```

---

### Step 5 — Clone Your Project on the VPS

Navigate to the web directory and clone your repository:

```bash
cd /var/www
git clone https://github.com/yourusername/your-repo.git myapp
cd myapp
```

Replace `your-repo.git` with your actual GitHub repo URL and `myapp` with a name of your choice.

> 💡 **Tip:** Whatever name you use here (e.g. `myapp`) becomes your project folder path: `/var/www/myapp`. Use this path consistently in all future commands.

> ⚠️ **Divergent Branches Error:** If you get `fatal: refusing to merge unrelated histories`, run:
> ```bash
> git pull origin main --allow-unrelated-histories
> ```

---

### Step 6 — Set Up Python Virtual Environment & Install Dependencies

A virtual environment keeps your Python packages isolated from the rest of the system.

#### 6a. Create the Virtual Environment

```bash
cd /var/www/myapp
python3 -m venv venv
```

#### 6b. Activate the Virtual Environment

```bash
source venv/bin/activate
```

Your terminal prompt will change to show `(venv)` at the beginning — this confirms the virtual environment is active.

#### 6c. Install Project Dependencies

```bash
cd backend
pip install -r requirements.txt
```

#### 6d. Install Gunicorn and Uvicorn

These are needed to run FastAPI in production:

```bash
pip install gunicorn uvicorn
```

> 💡 **Tip:** Gunicorn is the production-grade process manager. Uvicorn is the ASGI server that FastAPI runs on. Together they handle multiple simultaneous users efficiently.

---

### Step 7 — Build the React Frontend

Navigate back to the project root and build the React app:

```bash
cd /var/www/myapp
npm install --legacy-peer-deps
npm run build
```

This creates a `/var/www/myapp/build` folder with your compiled React app.

> ⚠️ **Missing Module Errors:** If you see `Cannot find module '@babel/core'` or similar errors, run a clean reinstall:
> ```bash
> rm -rf node_modules package-lock.json
> npm install --legacy-peer-deps
> npm install ajv@^8 --legacy-peer-deps
> npm run build
> ```

> 💡 **Alternative:** If npm build keeps failing on the server, build locally and upload the build folder:
> ```bash
> # On your local machine:
> npm run build
> scp -r build/ root@YOUR_VPS_IP:/var/www/myapp/
> ```

---

### Step 8 — Test the FastAPI Backend

Before setting up the service, test that FastAPI runs correctly:

```bash
cd /var/www/myapp/backend
source ../venv/bin/activate
uvicorn server:app --host 0.0.0.0 --port 8000
```

> 💡 **Tip:** Replace `server:app` with your actual filename and variable. The format is `FILENAME_WITHOUT_PY:FASTAPI_VARIABLE`. For example:
> - File is `main.py`, variable is `app` → `main:app`
> - File is `server.py`, variable is `app` → `server:app`
> - File is `app.py`, variable is `app` → `app:app`

You should see:

```
INFO: Uvicorn running on http://0.0.0.0:8000
INFO: Application startup complete.
```

Press `Ctrl+C` to stop it after confirming it works.

---

### Step 9 — Create a Systemd Service for FastAPI

A systemd service keeps FastAPI running in the background and automatically restarts it if the server reboots or crashes.

#### 9a. Create the Service File

```bash
nano /etc/systemd/system/myapp.service
```

Paste the following content (replace `server:app` with your actual entry point, and `myapp` with your project folder name):

```ini
[Unit]
Description=My FastAPI Application
After=network.target

[Service]
User=root
WorkingDirectory=/var/www/myapp/backend
ExecStart=/var/www/myapp/venv/bin/gunicorn server:app \
    -k uvicorn.workers.UvicornWorker \
    --workers 2 \
    --bind 127.0.0.1:8000
Restart=always

[Install]
WantedBy=multi-user.target
```

Save and exit: Press `Ctrl+X`, then `Y`, then `Enter`.

#### 9b. Enable and Start the Service

```bash
systemctl daemon-reload
systemctl enable myapp
systemctl start myapp
systemctl status myapp
```

You should see **`active (running)`** in green.

> 💡 **Tip:** `systemctl enable myapp` makes the service start automatically every time the server reboots. Without this, you would need to manually start FastAPI after every reboot.

> ⚠️ **If you see `ModuleNotFoundError`** in the status output, double-check:
> 1. Your `WorkingDirectory` path is correct
> 2. The `ExecStart` uses the correct filename (e.g. `server:app` not `app:app`)
> 3. The venv path is correct

---

### Step 10 — Configure Nginx

Nginx acts as a reverse proxy — it receives all incoming web traffic and routes it to the right place: React files for the frontend, and FastAPI for API calls.

#### 10a. Create the Nginx Configuration File

```bash
nano /etc/nginx/sites-available/myapp
```

Paste the following (replace `yourdomain.com` with your actual domain):

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    # Serve React frontend
    root /var/www/myapp/build;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy API calls to FastAPI backend
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Save and exit: Press `Ctrl+X`, then `Y`, then `Enter`.

> 💡 **Important:** Make sure all your React API calls use relative paths like `/api/endpoint` instead of `http://localhost:8000/endpoint`. This ensures Nginx can route them correctly in production.

#### 10b. Enable the Configuration

```bash
ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
```

#### 10c. Test and Restart Nginx

```bash
nginx -t
systemctl restart nginx
```

You should see:

```
nginx: the configuration file syntax is ok
nginx: configuration file test is successful
```

---

### Step 11 — Point Your GoDaddy Domain to Hostinger

This step tells the internet that your domain name should lead to your Hostinger VPS.

#### 11a. Verify Your Domain's WHOIS Status

> ⚠️ **Important:** If your domain was recently registered, GoDaddy requires WHOIS email verification before you can edit DNS records. Log in to GoDaddy, look for a yellow warning banner, and click **Validate** to verify your email. Without this, DNS edit buttons will be disabled.

#### 11b. Update DNS Records in GoDaddy

1. Log in to [godaddy.com](https://godaddy.com)
2. Go to **My Products** → find your domain → click **DNS** or **Manage Domain**
3. Click the **DNS** tab
4. Find the **A record** where Name = `@` and edit it:

| Type | Name | Data | TTL |
|------|------|------|-----|
| A | `@` | `YOUR_VPS_IP` | 600 seconds |
| A | `www` | `YOUR_VPS_IP` | 600 seconds |

- If the A record shows `Parked`, delete it and add a new one with your VPS IP
- Add a second A record for `www` pointing to the same IP

> 💡 **Pro Tip:** Set TTL to `600` seconds (10 minutes) before making changes. This means DNS servers around the world will check for updates every 10 minutes. After everything is stable, you can increase it to `3600` (1 hour).

#### 11c. Check DNS Propagation

DNS changes take 15 minutes to 48 hours to propagate worldwide. Monitor progress at:

```
https://dnschecker.org
```

Enter your domain name and wait until you see your VPS IP address appearing next to locations around the world.

---

### Step 12 — Install SSL Certificate (HTTPS)

A free SSL certificate from Let's Encrypt makes your site secure (HTTPS) and builds user trust.

#### 12a. Install Certbot

```bash
apt install certbot python3-certbot-nginx -y
```

#### 12b. Obtain and Install the Certificate

```bash
certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Certbot will ask for:
- Your email address (for renewal reminders)
- Agreement to terms of service — type `Y`

If successful, you will see:

```
Successfully received certificate.
Congratulations! You have successfully enabled HTTPS on https://yourdomain.com
```

> 💡 **Tip:** Certbot automatically sets up a scheduled task to renew your certificate before it expires (every 90 days). You don't need to do anything manually.

> ⚠️ **If certbot fails for `www`:** DNS for `www` may not have propagated yet. Run certbot for just the main domain first:
> ```bash
> certbot --nginx -d yourdomain.com
> ```
> Then once `www` propagates, expand the certificate:
> ```bash
> certbot --nginx -d yourdomain.com -d www.yourdomain.com
> ```
> When asked, choose `(E)xpand` to add `www` to the existing certificate.

---

## Verification & Testing

After completing all steps, verify your deployment is working correctly.

### Check All Services Are Running

```bash
# FastAPI backend
systemctl status myapp

# Nginx web server
systemctl status nginx

# SSL certificate
certbot certificates
```

### Test in Your Browser

Open your browser and visit:
- `https://yourdomain.com` — should show your React frontend
- `https://www.yourdomain.com` — should also work
- `https://yourdomain.com/api/` — should return a response from FastAPI

### Test the API Directly

```bash
curl https://yourdomain.com/api/
```

### Check Nginx Logs if Something Looks Wrong

```bash
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log
```

---

## Troubleshooting Common Issues

### Frontend shows blank page or 404

**Cause:** React build folder path is wrong in Nginx config.

**Fix:** Verify the build folder exists and the path in Nginx matches:
```bash
ls /var/www/myapp/build
```
Make sure the `root` in your Nginx config points to this exact path.

---

### API calls return 502 Bad Gateway

**Cause:** FastAPI is not running or crashed.

**Fix:**
```bash
systemctl status myapp
journalctl -u myapp -f
systemctl restart myapp
```

---

### `ModuleNotFoundError` in systemd service

**Cause:** Wrong entry point filename or virtual environment path in the service file.

**Fix:** Edit the service file and correct `ExecStart`:
```bash
nano /etc/systemd/system/myapp.service
systemctl daemon-reload
systemctl restart myapp
```

---

### Certbot fails with `unauthorized` error

**Cause:** DNS has not propagated yet, or A records are incorrect.

**Fix:**
1. Check dnschecker.org to confirm your domain points to your VPS IP
2. Wait for propagation and retry
3. Run for main domain only first: `certbot --nginx -d yourdomain.com`

---

### Git pull shows `refusing to merge unrelated histories`

**Cause:** The local and remote repositories have different commit histories.

**Fix:**
```bash
git pull origin main --allow-unrelated-histories
```

---

### npm install fails with dependency conflicts

**Cause:** Package version incompatibilities.

**Fix:** Always use `--legacy-peer-deps`:
```bash
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
```

---

### GoDaddy DNS edit button is disabled

**Cause:** WHOIS email verification is pending, or domain is newly registered.

**Fix:**
1. Check for a yellow warning banner on the GoDaddy domain page
2. Click **Validate** and verify your email address
3. Wait a few minutes and refresh the page
4. If still disabled, contact GoDaddy human support and ask them to update the A record

---

## Best Practices & Tips

### Security

- 🔒 **Never store secrets in your code.** Use a `.env` file for API keys, database credentials, and other sensitive data. Load them using `python-dotenv` in FastAPI.
- 🔒 **Keep your `.env` file in `.gitignore`** so it never gets pushed to GitHub.
- 🔒 **Regularly update your packages** on the server: `apt update && apt upgrade -y`
- 🔒 **Disable root SSH login** after initial setup and create a non-root user for better security.

### Performance

- ⚡ **Adjust Gunicorn workers** based on your VPS CPU cores. A good rule: `workers = (2 × CPU cores) + 1`. For a 1-core VPS, 2-3 workers is ideal.
- ⚡ **Enable Nginx gzip compression** to speed up frontend delivery.
- ⚡ **Use a CDN** like Cloudflare for even faster global delivery (free tier available).

### Deployment Workflow

- 🔄 **After every code update**, pull and restart:
  ```bash
  cd /var/www/myapp
  git pull origin main
  # If frontend changed:
  npm run build --legacy-peer-deps
  # If backend changed:
  systemctl restart myapp
  systemctl reload nginx
  ```

- 📦 **Always update `requirements.txt`** when adding new Python packages locally:
  ```bash
  pip freeze > requirements.txt
  git add requirements.txt
  git commit -m "update requirements"
  git push
  ```

### Monitoring

- 📊 **Check FastAPI logs regularly:**
  ```bash
  journalctl -u myapp -f
  ```
- 📊 **Watch Nginx access logs** to monitor traffic:
  ```bash
  tail -f /var/log/nginx/access.log
  ```

---

## Quick Reference Commands

| Task | Command |
|------|---------|
| SSH into VPS | `ssh root@YOUR_VPS_IP` |
| Check FastAPI status | `systemctl status myapp` |
| Start FastAPI | `systemctl start myapp` |
| Stop FastAPI | `systemctl stop myapp` |
| Restart FastAPI | `systemctl restart myapp` |
| View FastAPI logs | `journalctl -u myapp -f` |
| Restart Nginx | `systemctl restart nginx` |
| Reload Nginx config | `systemctl reload nginx` |
| Test Nginx config | `nginx -t` |
| Pull latest code | `cd /var/www/myapp && git pull origin main` |
| Rebuild React | `cd /var/www/myapp && npm run build --legacy-peer-deps` |
| Renew SSL manually | `certbot renew` |
| Check SSL certificates | `certbot certificates` |
| Activate virtualenv | `source /var/www/myapp/venv/bin/activate` |

---

*Documentation generated from a real deployment session. All commands have been tested on Ubuntu 24 with Node.js 20, Python 3.12, Nginx 1.24, and FastAPI.*
