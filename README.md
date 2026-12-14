# React Application Deployment on Ubuntu VM using Nginx

## Overview

This project demonstrates how to deploy a React application on an Ubuntu Linux server and serve it using Nginx.

The project was completed as part of a Linux and DevOps practical assignment and covers the complete deployment lifecycle from application setup to production deployment.

---

## Technologies Used

- React
- Node.js
- npm
- Ubuntu Linux
- Nginx
- Git
- GitHub
- VirtualBox

---

## Project Objectives

- Install and configure Node.js and npm
- Install and configure Nginx
- Build a React application
- Deploy the production build to Nginx
- Configure React routing
- Troubleshoot deployment issues
- Verify application accessibility

---

## Environment

| Component | Version |
|------------|-----------|
| Ubuntu | 24.04 LTS |
| Node.js | Installed via apt |
| npm | Installed via apt |
| Nginx | Installed via apt |
| Virtual Machine | VirtualBox |

---

## Deployment Steps

### 1. Install Node.js

```bash
sudo apt update
sudo apt install -y nodejs npm
node -v
npm -v
```

### 2. Install Nginx

```bash
sudo apt install -y nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

### 3. Clone Application

```bash
git clone https://github.com/pravinmishraaws/my-react-app.git
cd my-react-app
```

### 4. Personalise Application

Updated:

```html
<h2>Deployed by: <strong>Gilbert Kipkirui Cheruiyot</strong></h2>
<p>Date: <strong>14/12/2026</strong></p>
```

### 5. Build Application

```bash
npm install
npm run build
```

### 6. Deploy to Nginx

```bash
sudo rm -rf /var/www/html/*
sudo cp -r build/* /var/www/html/
```

### 7. Configure Nginx

```nginx
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    error_page 404 /index.html;
}
```

---

## Challenges and Troubleshooting

### Issue 1: react-scripts not found

Error:

```text
react-scripts: not found
```

Resolution:

```bash
npm uninstall react-scripts
npm install react-scripts@5.0.1 --save
```

---

### Issue 2: React App Not Displaying

Performed verification:

```bash
curl http://localhost
sudo ss -tlnp | grep :80
```

Confirmed:

- Nginx running
- React build deployed
- Port 80 listening

---

## Skills Demonstrated

- Linux Administration
- Package Management
- Nginx Configuration
- React Deployment
- Application Troubleshooting
- Git & GitHub
- Virtual Machine Administration

---

## Screenshots

### Application Build

<img width="940" height="575" alt="image" src="https://github.com/user-attachments/assets/38a204e3-12f1-4285-8678-8b6a713341a6" />


### Nginx Verification

<img width="931" height="144" alt="image" src="https://github.com/user-attachments/assets/8b3eee6b-9cd0-439d-a192-80a207f984e5" />


### React Application

<img width="941" height="457" alt="image" src="https://github.com/user-attachments/assets/8c19b8a4-07bc-4156-aaa8-b4aff5e68b66" />


---

## Author

Gilbert Kipkirui Cheruiyot

Internal Audit Manager | Audit Analytics | Python | Linux | AWS Learning Journey
