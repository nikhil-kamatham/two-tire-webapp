# Two-Tier Flask App — DevOps Project

A fully automated CI/CD pipeline to deploy a two-tier Flask application (Flask + MySQL) on AWS EC2 using Jenkins, Docker, and Docker Compose.

## Architecture

```
Developer → GitHub → Jenkins (AWS EC2)
                          ↓
                   Docker Compose
                   ┌─────────────┐
                   │ Flask App   │ :5000
                   └──────┬──────┘
                          │
                   ┌──────▼──────┐
                   │   MySQL     │ :3306
                   └─────────────┘
```

## Tech Stack
- **Flask** — Python web framework
- **MySQL** — Database
- **Docker & Docker Compose** — Containerization
- **Jenkins** — CI/CD pipeline
- **AWS EC2** — Hosting

## Quick Start (Local)

```bash
# Clone the repo
git clone https://github.com/your-username/two-tier-flask-app.git
cd two-tier-flask-app

# Run with Docker Compose
docker compose up -d --build

# Visit the app
http://localhost:5000
```

## Project Structure

```
two-tier-flask-app/
├── app.py                  # Flask application
├── templates/
│   └── index.html          # Frontend UI
├── requirements.txt        # Python dependencies
├── Dockerfile              # Flask container definition
├── docker-compose.yml      # Multi-container orchestration
├── Jenkinsfile             # CI/CD pipeline definition
└── README.md
```

## Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET, POST | Main page — view and submit messages |
| `/health` | GET | Health check endpoint |
| `/insert_sql` | GET | Insert a test message via SQL |

## Jenkins CI/CD Setup

1. Launch AWS EC2 (Ubuntu), install Jenkins and Docker
2. Create a Jenkins pipeline job
3. Set **Pipeline script from SCM** → Git → your repo URL
4. Set Script Path to `Jenkinsfile`
5. Click **Build Now** to trigger the pipeline
6. App will be live at `http://<EC2-PUBLIC-IP>:5000`

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MYSQL_HOST` | `mysql` | MySQL container hostname |
| `MYSQL_USER` | `root` | MySQL username |
| `MYSQL_PASSWORD` | `root` | MySQL password |
| `MYSQL_DB` | `devops` | Database name |
