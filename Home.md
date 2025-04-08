# IoT Dashboard 🚀

[![MERN Stack](https://img.shields.io/badge/Stack-MERN-61DAFB?logo=react&logoColor=white)](https://mern.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A real-time IoT monitoring dashboard with user authentication, sensor data visualization, and alert systems.

![Dashboard Preview](https://via.placeholder.com/800x400.png?text=IoT+Dashboard+Preview) <!-- Add actual screenshot later -->

## Features ✨

- **Real-time Monitoring**  
  Live updates of temperature and humidity data
- **User Authentication**  
  Secure JWT-based login/registration system
- **Custom Alerts**  
  Set thresholds for temperature and humidity
- **Data Visualization**  
  Interactive charts using Chart.js
- **Sensor Simulator**  
  Python script to generate mock sensor data
- **Responsive Design**  
  Works on desktop and mobile devices

## Technologies Used 🛠️

**Frontend**  
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chart.js&logoColor=white)

**Backend**  
![Express](https://img.shields.io/badge/Express.js-404D59?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

**Tools**  
![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socket.io)
![Bcrypt](https://img.shields.io/badge/Bcrypt-525252?logo=bcrypt)

## Installation 📦

### Prerequisites
- Node.js ≥14.x
- Python ≥3.8
- MongoDB ≥4.4

### Backend Setup
```bash
# Clone repository
git clone https://github.com/yourusername/iot-dashboard.git
cd iot-dashboard/server

# Install dependencies
npm install

# Create .env file
echo "JWT_SECRET=your_secure_secret" >> .env
echo "MONGODB_URI=mongodb://localhost:27017/iot_data" >> .env

# Start server
npm start
```
## IoT Dashboard Documentation

### System Architecture

#### Component Diagram
```mermaid
graph TD
    A[React Frontend] -->|WebSocket| B(Express API)
    B --> C[(MongoDB)]
    D[Python Simulator] -->|HTTP POST| B
    B -->|Change Streams| C
    C -->|WebSocket Updates| A
```
## Technology Stack
| Layer        | Technologies Used                     |
|--------------|---------------------------------------|
| Frontend     | React, Chart.js, React Icons          |
| Backend      | Node.js, Express, Socket.io           |
| Database     | MongoDB, Mongoose                     |
| Security     | JWT, bcrypt, express-rate-limit       |
## API Documentation
### Authentication
``` http
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```
#### Device Management
``` http
POST /api/devices
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Living Room Sensor",
  "type": "temperature"
}
```
### Core Features
#### Feature Matrix
| Feature           | Description                      |
|-------------------|----------------------------------|
| Real-Time Monitoring | Live data visualization        |
| Alert System      | Threshold-based notifications   |
| Device Management | Register/manage IoT devices     |
### System Requirements
#### Hardware
| Component | Minimum Specs |
|-----------|---------------|
| RAM       | 2GB           |
| Storage   | 500MB         |
### Configuration
#### Environment Variables
``` ini
JWT_SECRET=your_secure_secret
MONGODB_URI=mongodb://localhost:27017/iot_data
```
### Troubleshooting
#### Common Issues
| Error              | Solution                  |
|--------------------|---------------------------|
| Connection refused | Check MongoDB service     |
| Invalid credentials| Verify password hashing   |

### Development Workflow
#### Branch Strategy

```` mermaid

gitGraph
    commit
    branch feature
    checkout feature
    commit
    checkout main
    merge feature
```