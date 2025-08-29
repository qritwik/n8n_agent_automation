# n8n Docker Setup Guide

## 🚀 Steps to Run

### 1. Create a folder for n8n data

```bash
mkdir -p /Users/ritwik/Desktop/n8n_data
```

### 2. Start n8n

From the same directory, run:

```bash
docker-compose up -d
```

### 3. Access n8n

Open your browser and go to:

```
http://localhost:5678
```

### 4. Login

Use the following credentials:

```
Username: admin
Password: yourpassword
```

## 📦 Services Used

- **n8n** – Workflow automation tool
- **PostgreSQL** – Database backend for persistence

## ⚡ Notes

- Workflows and credentials are stored persistently in: `/Users/ritwik/Desktop/n8n_data`
- Update authentication credentials in `docker-compose.yml` before deploying to production

## 🛠️ Common Commands

### Stop n8n services
```bash
docker-compose down
```

### View logs
```bash
docker-compose logs -f n8n
```

### Restart services
```bash
docker-compose restart
```

### Update to latest version
```bash
docker-compose pull
docker-compose up -d
```