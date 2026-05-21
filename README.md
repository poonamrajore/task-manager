# 🚀 Task Manager DevOps Project

A simple Python Flask application transformed into a DevOps project using Docker and AWS EC2.

---

## 📌 Features

- Python Flask web application
- Docker containerization
- Git & GitHub integration
- AWS EC2 deployment
- Beginner-friendly DevOps project

---

## 🛠️ Tech Stack

- Python
- Flask
- Docker
- GitHub
- AWS EC2
- Linux

---

## 📂 Project Structure

```bash
task-manager/
│
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## ▶️ Run Application Locally

### Clone Repository

```bash
git clone https://github.com/poonamrajore/task-manager.git
```

### Go to Project Directory

```bash
cd task-manager
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Flask Application

```bash
python app.py
```

Application runs on:

```bash
http://127.0.0.1:5000
```

---

## 🐳 Docker Setup

### Build Docker Image

```bash
docker build -t task-manager .
```

### Run Docker Container

```bash
docker run -p 5000:5000 task-manager
```

---

## ☁️ AWS EC2 Deployment

This application is deployed on an AWS EC2 Ubuntu instance using Docker.

---

## 🚧 Future Improvements

- Jenkins CI/CD Pipeline
- Kubernetes Deployment
- Nginx Reverse Proxy
- SonarQube Integration
- Terraform Automation

---

## 👩‍💻 Author

### Poonam Chauhan

Learning and building DevOps projects 🚀
