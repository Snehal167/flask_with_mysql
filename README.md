# ☁️ CloudLab – Flask & MariaDB Web Application Deployment

## 📌 1. Project Overview

CloudLab is a Python Flask-based web application deployed on an AWS EC2 instance using MariaDB as the database.

The application provides user registration, login authentication, password management, user dashboard, and an administrator portal to monitor registered users.

This project was developed as part of the Cloud Computing & DevOps Practical Assignment.

## 🛠️ 2. Technologies Used 

| Technology | Purpose |
|:---|:---|
| AWS EC2 | Application Hosting |
| Python | Backend Programming |
| Flask | Web Framework |
| MariaDB | Relational Database |
| PyMySQL | Database Connectivity |
| HTML, CSS, JavaScript | Frontend Development |
| Werkzeug | Password Hashing |
| Python-dotenv | Environment Configuration |
| Linux | Server Administration |
| Gunicorn | WSGI Application Server |

## 🏗️ 3. AWS Deployment Architecture

The Flask application and MariaDB database are deployed on a single AWS EC2 instance.

```text
              User Browser
                   |
                   |
             AWS EC2 Instance
                   |
            Flask Application
               Port 5000
                   |
                PyMySQL
                   |
             MariaDB Server
              Port 3306
                   |
              cloud_test_db
                   |
                 users
```

**Connection Flow:** Browser → Flask Application → PyMySQL → MariaDB

## 🌐 4. Website Deployment Steps on AWS EC2

1. **Launch EC2 Instance:** Launch an EC2 instance and connect through SSH.
2. **Configure Security Group:** Allow inbound TCP traffic on port 5000.

![Security Group Configuration]<img width="1123" height="289" alt="Screenshot 2026-12-01 190435" src="https://github.com/user-attachments/assets/ce704bcf-83ca-42f5-8cff-699b16bc608a" />


3. **Clone Project:** Clone the project repository from GitHub.
4. **Setup Python Environment:** Create and activate a Python virtual environment.
5. **Install Dependencies:** Install required packages using requirements.txt.
6. **Configure Environment:** Create the `.env` file with database credentials and Flask secret key.
7. **Install Gunicorn:** Install Gunicorn to run the Flask application.
8. **Start Application:** Run the Flask application using Gunicorn on `0.0.0.0:5000`.
9. **Verify Deployment:** Access the website using the EC2 Public IP.

### 💻 Website Deployment Commands

```bash
# Clone GitHub repository
git clone YOUR_GITHUB_REPOSITORY_URL

# Navigate to project directory
cd flask_with_mysql

# Create and activate virtual environment
python3 -m venv myenv
source myenv/bin/activate

# Install project dependencies
pip install -r requirements.txt

# Install Gunicorn
pip install gunicorn

# Create environment configuration file
nano .env

# Generate Flask secret key
python -c "import secrets; print(secrets.token_hex(32))"

# starts the Flask application using Gunicorn on port 5000, listens on all network interfaces (0.0.0.0), and runs the application in the background using --daemon
gunicorn --bind 0.0.0.0:5000 app:app --daemon

# Check application logs
tail -f app.log
```

### 🔐 Environment Configuration

Application configuration is maintained using a `.env` file.

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_database_password
MYSQL_DB=cloud_test_db

SECRET_KEY=your_generated_secret_key
PORT=5000

9. Install Gunicorn: Install Gunicorn to run the Flask application.
10. Start Application: Run the Flask application using Gunicorn on 0.0.0.0:5000.
11. Verify Deployment: Access the website using the EC2 Public IP.

### 4 Website Deployment on AWS EC2

The Flask application is deployed on AWS EC2 using Gunicorn as the WSGI application server.

```bash
# 1. Clone GitHub repository
git clone YOUR_GITHUB_REPOSITORY_URL

# 2. Navigate to project directory
cd flask_with_mysql

# 3. Create virtual environment
python3 -m venv myenv

# 4. Activate virtual environment
source myenv/bin/activate

# 5. Install project dependencies
pip install -r requirements.txt

# 6. Install Gunicorn
pip install gunicorn

# 7. Create environment configuration file
sudo nano .env

# 8. Generate Flask secret key
python -c "import secrets; print(secrets.token_hex(32))"

# 9. Start Flask application using Gunicorn
gunicorn --bind 0.0.0.0:5000 app:app

# 11. Check application logs
tail -f app.log
```

## 🗄️ **Database Setup Steps (MariaDB)**

1. Install MariaDB: Install MariaDB Server on the AWS EC2 instance.
2. Start Database Service: Start and enable the MariaDB service.
3. Create Database: Create a database named cloud_test_db.
4. Create Users Table: Create the users table with required columns, constraints, and roles.
5. Create Admin Account: Insert the default administrator account with username admin and hashed password.
6. Configure Database Credentials: Set MySQL host, port, username, password, and database name in the .env file.
7. Install PyMySQL: Install PyMySQL to establish connectivity between Flask and MariaDB.
8. Connect Flask with Database: Configure the application to connect to MariaDB using PyMySQL.
9. Verify Database Records: Check user and admin records using SQL queries.

![Database Records](https://github.com/user-attachments/assets/71cc067e-78bd-4e32-9f48-49b0af8127e8)

## 🖥️ **User Interface Screenshots**

### 👑 **1) Admin Panel**

The administrator dashboard displays user registration statistics and the registered user directory.

![Admin Panel]<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f3be9a01-cbbe-41c5-9000-c0ead6e9ff24" />

### 👤 **3) User Panel**

New users can create an account using their username, email, and password.

![User Panel]<img width="1366" height="768" alt="Screenshot 2026-12-01 182300" src="https://github.com/user-attachments/assets/9c652901-10c4-45e4-b975-5ee353847c01" />
U

