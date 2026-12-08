# 🐳 Docker Commands — Expense Tracker API

## Lightsail deployment with ECR

The `deploy-ecr.yml` workflow builds an x86-64 image, pushes it to ECR with the commit SHA as its tag, and deploys that exact tag to a Lightsail instance. A push to `prod` starts it automatically; it can also be started manually. The `production` GitHub environment can require approval before deployment.

Before enabling the workflow:

1. Rotate exposed AWS, Cognito, OpenAI and SMTP credentials. Do not copy secrets into Git or Docker images. Supply the SMTP password through `SMTP_PASSWORD` if email is enabled.
2. Create the private ECR repository in the selected region. GitHub repository secrets `AWS_ACCESS_KEY` and `AWS_SECRET_KEY` need ECR push permissions. Set repository variables `AWS_REGION` and `ECR_REPOSITORY` if different from `us-east-1` and `expense_tracker/api`.
3. Set GitHub secrets `EC2_HOST`, `EC2_SSH_KEY`, and `LIGHTSAIL_HOST_FINGERPRINT` to the Lightsail address, private SSH key, and verified SHA256 server host-key fingerprint. Keep the SSH private key on GitHub and your computer, not on the Lightsail server. Restrict SSH access where possible.
4. Install Docker Compose and the AWS CLI on Lightsail. Configure the `ec2-user` AWS CLI credentials separately with least-privilege ECR pull permissions, including `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, and `ecr:GetDownloadUrlForLayer`. ECR login tokens expire, so the workflow logs in on every deployment. These CLI credentials are separate from GitHub Actions credentials and the API's AWS credentials.
5. Copy `docker-compose.production.yml` to `~/expense-tracker` on Lightsail and maintain a private `~/expense-tracker/.env` (mode 600). Set `DB_USER`, `DB_PASSWORD`, `AWS_REGION`, `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `FRONTEND_URL`, and, as needed, `COGNITO_CLIENT_SECRET`, `S3_EXPORT_BUCKET`, `OPENAI_API_KEY`, `EXPORT_MODE`, `EMAIL_ENABLED`, and `SMTP_PASSWORD`. Use the existing database password; changing `.env` does not change an initialized database. Use a DB password without connection-string delimiters such as semicolons. Quote values as needed for Compose dotenv syntax. Do not print or share the file.
6. Restore and verify the database first. From the same `~/expense-tracker` directory, start the existing PostgreSQL and Redis containers and verify both are healthy. The deployment starts only the API and does not recreate or erase the database. Keep backups off the instance; never run `docker compose down -v` on production data.
7. Place a properly configured HTTPS reverse proxy in front of the API, which is bound only to `127.0.0.1:8080`. Configure trusted forwarded headers in the app before using HTTPS redirection behind the proxy. The health endpoint only checks that the process responds, not that AWS services or the database work.

The API applies EF migrations automatically on startup and starts background recurring-payment and notification processing. A deployment can therefore change restored data. Test and back up first; use one API instance until background-job coordination is verified. For Lambda exports, set `EXPORT_MODE=Production` only after EventBridge, SQS, Lambda, S3, and database access are configured; `Local` still uses S3.

The workflow passes the image registry and SHA tag to Compose for deployment. On the server, commands using `docker-compose.production.yml` also require `ECR_REGISTRY` and `IMAGE_TAG` to be set explicitly; use the last successfully deployed SHA, not `latest`. For example, after setting these variables in the shell, `docker compose -f docker-compose.production.yml ps` shows service status. If the health check fails, the workflow reports failure but does not automatically roll back; diagnose the logs and consider database migrations before attempting a rollback.

### Temporary private Swagger access

Deploy the updated API image and copy the updated production Compose file to the server first. Swagger is disabled by default. To enable it, set `SWAGGER_ENABLED=true` in the server's `.env` and recreate only the API with the currently deployed image tag, not `latest`. There is no automatic expiration: when finished, set `SWAGGER_ENABLED=false` and recreate the API again.

Production Swagger is available only on container port 8081, published as `127.0.0.1:8083` on the host. Do not publicly expose that port or configure the reverse proxy to use it. It is not available on the public-facing API port 8080. Open an SSH tunnel from your computer: `ssh -i <private-key> -N -L 8083:127.0.0.1:8083 ec2-user@<lightsail-ip>`, then visit `http://localhost:8083/swagger`. Keep SSH restricted to trusted users. Swagger's Try it out operates on real production data; use care. Docker host access remains privileged, so restrict server users.

## Quick Start

```powershell
# Start everything (API + PostgreSQL + Redis)
docker-compose up --build -d
```

API: `http://localhost:80`

---

## Daily Commands

```powershell
# Start all services (background)
docker-compose up -d

# Stop all services
docker-compose down

# Restart all services
docker-compose restart
```

---

## Deploy New Code Changes (Local)

```powershell
# Rebuild API image and restart (keeps DB data)
docker-compose up --build -d
docker-compose pull api && docker-compose up -d api

```

---

## Production Deployment (AWS ECR → EC2)

### Architecture

```
[Your PC] → deploy-ecr.ps1 → [AWS ECR] → docker pull → [EC2 Instance]
                                                            ├── API (from ECR)
                                                            ├── PostgreSQL (Docker Hub)
                                                            └── Redis (Docker Hub)
```

> **Never clone source code to EC2.** The Docker image from ECR has everything built inside.

### Step 1 — Build & Push to ECR (on your PC)

**Windows:**
```powershell
.\deployment\deploy-ecr.ps1
```

**Linux/Mac:**
```sh
chmod +x deployment/deploy-ecr.sh
./deployment/deploy-ecr.sh
```

### Step 2 — Pull & Restart on EC2

```sh
# SSH into EC2
ssh -i your-key.pem ec2-user@your-ec2-ip

# Go to project directory
cd ~/expensetracker

# Login to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 908027401522.dkr.ecr.us-east-1.amazonaws.com

# Pull latest API image & restart (DB + Redis untouched)
docker-compose pull api
docker-compose up -d api
```

### When to Restart What

| Change | Command on EC2 |
|---|---|
| API code change | `docker-compose pull api && docker-compose up -d api` |
| `.env` change | `docker-compose up -d api` |
| DB password change | `docker-compose up -d` |
| First time setup | `docker-compose up -d` |
| Nuclear reset | `docker-compose down -v && docker-compose up -d` |

### Production Logs (on EC2)

```sh
# API logs
docker-compose logs -f api

# All logs
docker-compose logs -f

# Last 100 lines
docker-compose logs --tail=100 api
```

---

## Deployment Files

```
deployment/
├── .env.example              # Environment variables template → copy to .env
├── deploy-ecr.ps1            # Push to ECR (Windows)
├── deploy-ecr.sh             # Push to ECR (Linux)

.github/workflows/
└── deploy-ecr.yml            # CI/CD: auto build → ECR → approve → deploy EC2

docker-compose.yml            # Used on both local & EC2
Dockerfile                    # Multi-stage build
```

---

## Logs

```powershell
# All logs (follow)
docker-compose logs -f

# API logs only
docker-compose logs -f api

# PostgreSQL logs only
docker-compose logs -f postgres

# Redis logs only
docker-compose logs -f redis

# Last 100 lines of API logs
docker-compose logs --tail=100 api
```

---

## Container Status

```powershell
# List running containers
docker-compose ps

# Health check
curl http://localhost:8080/health
```

---

## Database

```powershell
# Connect to PostgreSQL CLI
docker exec -it expense-tracker-db psql -U postgres -d ExpenseTracker

# Show all tables
docker exec -it expense-tracker-db psql -U postgres -d ExpenseTracker -c "\dt"

# Show table columns
docker exec -it expense-tracker-db psql -U postgres -d ExpenseTracker -c "\d member_profiles"

# Run a query
docker exec -it expense-tracker-db psql -U postgres -d ExpenseTracker -c "SELECT * FROM member_profiles LIMIT 5;"

# Count rows
docker exec -it expense-tracker-db psql -U postgres -d ExpenseTracker -c "SELECT COUNT(*) FROM transactions;"

# Backup database
docker exec expense-tracker-db pg_dump -U postgres ExpenseTracker > backup.sql

# Restore database
docker exec -i expense-tracker-db psql -U postgres -d ExpenseTracker < backup.sql
```

### Useful psql commands (inside CLI)

| Command | Description |
|---------|-------------|
| `\dt` | List all tables |
| `\d table_name` | Show table columns |
| `\di` | List all indexes |
| `\du` | List users/roles |
| `\l` | List databases |
| `\q` | Quit |

---

## Redis

```powershell
# Connect to Redis CLI
docker exec -it expense-tracker-redis redis-cli -a your_redis_password

#redis command
AUTH your_redis_password
KEY *

# Flush all Redis cache
docker exec expense-tracker-redis redis-cli -a your_redis_password FLUSHALL
```

---

## Clean Up

```powershell
# Stop and remove containers (keeps data volumes)
docker-compose down

# Stop and remove containers + delete all data (DB + Redis)
docker-compose down -v

# Remove unused images
docker image prune -f

# Full clean rebuild (no cache)
docker-compose build --no-cache
docker-compose up -d
```

---

## Services

| Service | Container | Local Port | Prod Port | Internal Host |
|---------|-----------|-----------|-----------|---------------|
| API | `expense-tracker-api` | `8080` | `80` | `api:8080` |
| PostgreSQL | `expense-tracker-db` | `5432` | `5432` | `postgres:5432` |
| Redis | `expense-tracker-redis` | `6379` | `6379` | `redis:6379` |
| RedisInsight | `expense-tracker-redisinsight` | — | `5540` | — |

---

## Environment Variables (Override)

```powershell
# Optional: static IAM user keys (omit both to use the SDK default chain instead)
docker-compose up -d -e AWS__AccessKey=xxx -e AWS__SecretKey=xxx

# Or edit docker-compose.yml → api → environment section
```

**Without access keys:** leave `AWS__AccessKey` and `AWS__SecretKey` unset (or empty in `appsettings`). The API uses the [AWS default credential provider chain](https://docs.aws.amazon.com/sdk-for-net/v3/developer-guide/creds-assign.html): e.g. **IAM instance profile** on EC2, **task role** on ECS/Fargate, or credentials from `~/.aws/credentials` when developing locally. Attach an IAM role/policy that allows Cognito, S3 (exports), and EventBridge as needed.

### Key environment variables for API:

| Variable | Default | Description |
|----------|---------|-------------|
| `ASPNETCORE_ENVIRONMENT` | `Production` | Environment |
| `ConnectionStrings__DefaultConnection` | `Host=postgres;...` | PostgreSQL |
| `ConnectionStrings__Redis` | `redis:6379,...` | Redis |
| `AWS__Region` | — | AWS region |
| `AWS__AccessKey` | *(optional)* | Static key; omit with `AWS__SecretKey` to use IAM role / default chain |
| `AWS__SecretKey` | *(optional)* | Static secret; omit with `AWS__AccessKey` to use IAM role / default chain |
| `AWS__Cognito__UserPoolId` | — | Cognito pool |
| `AWS__Cognito__ClientId` | — | Cognito client |
| `CorsSettings__AllowedOrigins__0` | — | Frontend URL |


## Update DockerCompose

```update api
# api only
docker-compose up -d --force-recreate api

# update all services
docker-compose up -d --force-recreate
```
