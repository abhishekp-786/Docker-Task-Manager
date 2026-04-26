# Docker Task Manager Application

## 📌 Project Overview
This project demonstrates containerizing a web application using Docker and Docker Compose.

The application is a Task Manager Web App where users can:
- Add tasks
- View tasks
- Delete tasks

---

## 🛠 Technologies Used
- Python
- Flask
- Docker
- Docker Compose

---

## 🐳 Run Using Docker

### Build Image
docker build -t task-manager .

### Run Container
docker run -p 5000:5000 task-manager

Open browser:
http://localhost:5000

---

## 🐳 Run Using Docker Compose

docker compose up --build

---

## 📸 Screenshots

### 1️⃣ Docker Image Build
![Build](screenshots/image.png)

### 2️⃣ Running Container
![Run](screenshots/dkrrun.png)

### 3️⃣ Docker PS Output
![PS](screenshots/dkrps.png)

### 4️⃣ Docker Compose Run
![Compose](screenshots/ymlconf.png)

### 4️⃣ Docker Browser Run
![Browser](screenshots/browser.png)

### 4️⃣ Docker Desktop Run
![Desktop](screenshots/dkrdp1.png)


## 👨‍💻 Author
Abhishek Kumar Prajapati