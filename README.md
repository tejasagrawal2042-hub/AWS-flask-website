# Full-Stack Flask & Express Deployment on AWS EC2 with Jenkins CI/CD

This repository contains a full-stack web application featuring a **Node.js/Express frontend** (Port `3000`) and a **Python/Flask backend** (Port `5000`), deployed on a single **Amazon EC2** instance using **PM2** and automated via **Jenkins CI/CD pipelines**.

---

## Repository Structure

```text
AWS-flask-website/
├── backend/
│   ├── app.py                  
│   ├── requirements.txt        
│   └── Jenkinsfile             
├── frontend/
│   ├── server.js                
│   ├── package.json            
│   ├── public/                 
│   └── Jenkinsfile             
└── README.md                   
```

---

## Architecture Overview

1. **Express Frontend (Port 3000):** Serves the static user interface (`index.html`, `success.html`) and proxies `POST /submit` form requests internally to the Flask API (`http://localhost:5000/submit`).
2. **Flask Backend (Port 5000):** Runs inside a Python virtual environment (`myenv`), binds to `0.0.0.0:5000`, and handles API endpoints (`/health`, `/submit`).
3. **PM2 Process Manager:** Keeps both Node.js and Python processes running continuously in the background and restarts them automatically on code updates.
4. **Jenkins & GitHub Webhooks (Port 8080):** Listens for `push` events on the `main` branch and triggers independent pipelines (`Express-Deployment` and `Flask-Deployment`).

---

## Part 1: EC2 Provisioning & Manual Setup

### 1. Launch EC2 & Configure Security Group
* Launch an **Amazon Linux** EC2 instance.
* Configure **Inbound Security Group Rules** to allow TCP traffic on:
  * **Port `22`:** SSH access
  * **Port `3000`:** Express frontend
  * **Port `5000`:** Flask backend
  * **Port `8080`:** Jenkins web interface

### 2. Install Server Dependencies
Connect to the EC2 instance via SSH and install Git, Python, Node.js, and PM2:
```bash
sudo dnf update -y
sudo dnf install -y git python3 python3-pip nodejs npm
sudo npm install -g pm2
```

### 3. Clone & Configure Applications
```bash
git clone https://github.com
cd AWS-flask-website

# Setup Flask Backend
cd backend
python3 -m venv myenv
source myenv/bin/activate
pip install -r requirements.txt
deactivate

# Setup Express Frontend
cd ../frontend
npm install
```

---

## Part 2: CI/CD Pipeline Setup with Jenkins

### 1. Install & Start Jenkins
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://jenkins.io
sudo rpm --import https://jenkins.io
sudo dnf install -y java-17-amazon-corretto jenkins
sudo systemctl enable --now jenkins
```
Access Jenkins at `http://13.233.86.56/:8080`, unlock it using `/var/lib/jenkins/secrets/initialAdminPassword`, and install the suggested plugins.

### 2. Configure Jenkins Pipeline Jobs
Create two **Pipeline** jobs in Jenkins pointing to `https://github.com` (Branch: `*/main`) with **GitHub hook trigger for GITScm polling** enabled:

| Jenkins Job Name | Script Path | Managed Process | Port |
| :--- | :--- | :--- | :--- |
| `Flask-Deployment` | `backend/Jenkinsfile` | `pm2` (`flask`) | `5000` |
| `Express-Deployment` | `frontend/Jenkinsfile` | `pm2` (`express`) | `3000` |

### 3. Configure GitHub Webhook
1. Open the GitHub repository **Settings → Webhooks → Add webhook**.
2. Set **Payload URL** to `http://13.233.86.56:8080/github-webhook/`.
3. Set **Content type** to `application/json` and select **Just the push event**.
4. Save the webhook. Every `git push` to `main` now automatically pulls the latest code, installs dependencies, and restarts both services via PM2.
