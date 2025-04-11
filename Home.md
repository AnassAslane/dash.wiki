# IoT Dashboard 🌡️📊

[![MERN Stack](https://img.shields.io/badge/Stack-MERN-61DAFB?logo=react&logoColor=white)](https://mern.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Open Issues](https://img.shields.io/github/issues-raw/yourusername/iot-dashboard)](https://github.com/yourusername/iot-dashboard/issues)
[![Contributors](https://img.shields.io/github/contributors/yourusername/iot-dashboard)](https://github.com/yourusername/iot-dashboard/graphs/contributors)

A real-time IoT monitoring dashboard with user authentication, sensor data visualization, and alert systems.

![Dashboard Demo](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExbDg0d3V0bnl1ZXl2Y2J4YjR0d3d4eHh4bHh1eG5kZ2l6d3V6b2R5biZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3ohzdTxZEnQZg8K6FW/giphy.gif)

## Table of Contents 📚
- [Features](#features-)
- [Tech Stack](#tech-stack-)
- [Architecture](#architecture-)
- [Installation](#installation-)
- [Configuration](#configuration-)
- [API Reference](#api-reference-)
- [Development](#development-)
- [Contributing](#contributing-)
- [License](#license-)

## Features ✨

### Core Functionality
- **Real-time Monitoring**  
  Live WebSocket updates for temperature and humidity data
- **User Authentication**  
  JWT-based secure login/registration system
- **Threshold Alerts**  
  Customizable temperature/humidity limits with visual/audio notifications
- **Device Management**  
  CRUD operations for IoT devices with location tracking

### Visualization & UI
- Interactive time-series charts with Chart.js
- Dark/Light theme support
- Responsive design for all screen sizes
- Animated transitions and hover effects

## Tech Stack 🛠️

### Frontend
| Technology | Purpose |
|------------|---------|
| React | UI Framework |
| Chart.js | Data Visualization |
| React Icons | UI Icons |
| Framer Motion | Animations |
| React Toastify | Notifications |

### Backend
| Technology | Purpose |
|------------|---------|
| Node.js | Runtime Environment |
| Express | API Framework |
| Socket.io | Real-time Communication |
| MongoDB | Primary Database |
| Mongoose | ODM |

### Security
| Technology | Purpose |
|------------|---------|
| JWT | Authentication |
| Bcrypt | Password Hashing |
| express-rate-limit | API Protection |

## Architecture 🏗️

### System Overview
```mermaid
graph TD
    A[Web Browser] -->|HTTP/WS| B[Express API]
    B --> C[(MongoDB)]
    D[Python Simulator] -->|POST /api/data| B
    B -->|Change Streams| C
    C -->|WebSocket Updates| A
    E[Mobile App] -->|HTTPS| B
```

### Data Flow
```mermaid
sequenceDiagram
    participant Sensor
    participant API
    participant DB
    participant Client
    
    Sensor->>API: POST sensor data
    API->>DB: Store data
    DB-->>API: Change Stream
    API->>Client: WS Update
    Client->>API: GET historical data
    API->>DB: Query data
    DB-->>API: Return data
    API-->>Client: JSON response
```

## Installation ⚙️

### Prerequisites
- Node.js 18.x+
- MongoDB 6.x+
- Python 3.10+ (for simulator)

### Backend Setup
```bash
git clone https://github.com/yourusername/iot-dashboard.git
cd iot-dashboard/server

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your values

# Start development server
npm run dev

# Run production
npm start
```

### Frontend Setup
```bash
cd iot-dashboard/client

# Install dependencies
npm install

# Start development server
npm start
```

## Configuration ⚙️

### Environment Variables
```ini
# Server/.env
JWT_SECRET=your_jwt_secret_key
MONGODB_URI=mongodb://localhost:27017/iot-dashboard
PORT=5000
```

### Feature Flags
```javascript
// Enable debug mode
DEBUG_MODE=true // Shows raw sensor values and API endpoints
```

## API Reference 📡

### Authentication
**POST /api/auth/login**
```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "securePassword123"
}
```

### Device Management
**POST /api/devices**
```http
POST /api/devices
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Greenhouse Sensor",
  "type": "humidity",
  "location": "Sector 5-G"
}
```

### Data Endpoints
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/data/current` | GET | Latest sensor readings |
| `/api/data/historical` | GET | Time-series data |
| `/api/data` | POST | Submit new sensor data |

[View Full API Documentation](API.md)

## Development 🧑💻

### Branch Strategy
```mermaid
gitGraph
    commit
    branch dev
    checkout dev
    commit
    branch feature/auth
    commit
    checkout dev
    merge feature/auth
    checkout main
    merge dev
```

### Testing
```bash
# Run backend tests
npm test

# Frontend component tests
npm run test:ui
```

## Contributing 🤝

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct.

## License 📄

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## Acknowledgments 🎓

- IoT device icons by [Font Awesome](https://fontawesome.com)
- Chart styling inspired by [Chart.js Samples](https://www.chartjs.org/docs/latest/samples/)
- Authentication flow based on [JWT Best Practices](https://curity.io/resources/learn/jwt-best-practices/)