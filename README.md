# EmpowerNest - Women's Health & Wellness Platform

A comprehensive web application designed to support women throughout their complete health journey - from preconception through pregnancy, postpartum recovery, and parental support. EmpowerNest provides personalized health tracking, insights, and resources to empower informed healthcare decisions.

## Overview

EmpowerNest addresses the significant gap in integrated women's health technology by providing a unified platform for tracking multiple aspects of reproductive and maternal health. The application combines period tracking, pregnancy monitoring, postpartum recovery support, and parenting resources in a single, intuitive interface. With AI-powered health assessments and personalized insights, users gain actionable guidance for their health journey.

## Problem Statement

Women's health involves complex, interconnected health factors spanning years. Current solutions are fragmented:
- Period tracking apps lack pregnancy integration
- Pregnancy resources don't extend to postpartum care
- Parenting apps don't consider maternal recovery
- Limited personalized health insights based on individual data
- Lack of centralized health records and progression tracking

EmpowerNest solves this by providing an integrated platform that follows users through their complete health journey with continuous support and personalized guidance.

## Features

### Period & Cycle Tracking
- Log menstrual cycle data with symptoms and flow details
- Automatic cycle length and period duration calculation
- Ovulation prediction and fertile window detection
- Cycle regularity analysis and statistics
- Symptom tracking and pattern recognition

### Pregnancy Monitoring
- Pregnancy tracking from conception date
- Automatic trimester and week-by-week calculation
- Health metrics logging (weight, blood pressure, glucose levels)
- Pregnancy milestones and trimester-specific guidance
- Medical appointment and checkup history
- Pregnancy week-specific information and recommendations

### Postpartum Support
- Recovery progress tracking
- Physical and mental health monitoring
- Wellness resource library
- Support resources for common postpartum concerns
- Guidance on when to seek medical help

### Baby Care & Parenting Support
- Vaccination schedule tracking with due date reminders
- Baby growth and development milestone tracking
- Baby measurements and growth charts
- Age-appropriate parenting resources
- Guidance on common childcare concerns

### Health Risk Assessment
- Personalized health risk evaluation based on user data
- AI-powered health insights and recommendations
- Risk factor identification
- Evidence-based guidance and prevention strategies
- Integration with user's health history

### Mental Health & Wellness
- Mental health resource library
- Postpartum depression and anxiety information
- Wellness tips and self-care resources
- Professional support resource recommendations
- Work-life balance guidance

## Tech Stack

| Category | Technology |
|----------|-----------|
| **Frontend** | React 18.3 + TypeScript + Vite |
| **Styling** | Tailwind CSS + Shadcn/ui Components |
| **State Management** | TanStack React Query + Context API |
| **Forms** | React Hook Form + Zod Validation |
| **Visualization** | Recharts + Chart.js |
| **Animations** | Framer Motion |
| **Backend** | Node.js + Express.js |
| **Database** | MySQL 8.0 |
| **Authentication** | JWT (JSON Web Tokens) + Bcryptjs |
| **Testing** | Vitest + Playwright |
| **Deployment** | Vercel (Frontend) |

## Architecture

### High-Level System Design

```
Frontend (React)
    |
    | HTTP/REST API (Bearer Token Auth)
    |
Backend (Express.js)
    |
    | SQL Queries
    |
MySQL Database
```

### Frontend Architecture
- **Page-based routing** using React Router v6
- **Component-based UI** using Shadcn/ui and Tailwind CSS
- **State management** with TanStack React Query for server state and Context API for local state
- **Protected routes** requiring JWT authentication
- **Responsive design** optimized for mobile-first approach
- **Offline fallback** using localStorage for offline mode

### Backend Architecture
- **REST API** with Express.js server
- **Controller-based** request handling with clear separation of concerns
- **Middleware** for authentication, logging, and error handling
- **Sequelize ORM** for database abstraction and query building
- **JWT authentication** with Bearer tokens for API protection
- **Database connection pooling** for performance

### Database Schema
- **Users Table** - User credentials and profile information
- **Cycle Entries** - Menstrual cycle tracking data
- **Pregnancy Entries** - Pregnancy tracking and health metrics
- **Vaccinations** - Vaccination schedule and status tracking
- **Sleep Logs** - Sleep quality and duration tracking
- **Daily Logs** - Daily health and wellness logging

## AI Integration & Recommendation Logic

### Health Risk Assessment
The health risk assessment module analyzes user data to provide personalized health insights:
- **Risk Score Calculation**: Evaluates multiple health factors (cycle irregularity, pregnancy complications, previous medical conditions)
- **Pattern Recognition**: Identifies trends in user data (symptom patterns, health metrics progression)
- **Evidence-Based Recommendations**: Provides guidance based on clinical best practices and user-specific factors
- **Alert System**: Identifies concerning patterns that warrant medical consultation

### Cycle Predictions
- **Ovulation Prediction**: Calculates fertile window based on cycle history and length
- **Next Period Prediction**: Estimates when next menstruation will occur
- **Cycle Regularity Analysis**: Determines if cycles are regular and predicts deviations

### Pregnancy Insights
- **Trimester-Specific Guidance**: Provides week-by-week information tailored to current pregnancy stage
- **Health Metrics Analysis**: Tracks weight gain, blood pressure trends, and other vital metrics
- **Milestone Tracking**: Monitors pregnancy progression with key milestones

## Project Workflow

### User Flow

1. **Authentication**
   - User signs up with email and password
   - System creates secure account with password hashing (bcryptjs)
   - User receives JWT token for API authentication

2. **Dashboard**
   - User accesses main dashboard with health overview
   - Quick access to all tracking modules
   - Visual representation of health metrics

3. **Cycle Tracking**
   - User logs menstrual cycle data
   - System calculates statistics and predictions
   - User views insights about their cycle

4. **Pregnancy Tracking** (if applicable)
   - User enters pregnancy due date
   - System automatically calculates week and trimester
   - User logs health metrics and receives guidance

5. **Health Assessment**
   - User answers health questionnaire
   - System analyzes responses and generates risk assessment
   - User receives personalized recommendations

6. **Resource Access**
   - User browses maternal health resources
   - Accesses baby care information
   - Views mental health and wellness resources

### Data Flow

```
User Input
    |
    v
Frontend Component
    |
    v
API Request (with JWT)
    |
    v
Backend Controller
    |
    v
Database Query (Sequelize)
    |
    v
MySQL Database
    |
    v
Response with Data
    |
    v
Frontend Display (React Query + UI Update)
```

## Folder Structure

```
EmpowerNest/
│
├── src/                          # Frontend (React + TypeScript)
│   ├── pages/                   # Page components (Login, Signup, etc.)
│   ├── components/              # Reusable UI components
│   │   ├── ui/                 # Shadcn/ui component library
│   │   ├── cycle-*.tsx         # Cycle tracking components
│   │   ├── pregnancy-*.tsx     # Pregnancy tracking components
│   │   └── ...                 # Other feature components
│   ├── services/               # API and authentication services
│   │   ├── api.ts             # Backend API integration
│   │   └── authLocal.ts       # Local authentication fallback
│   ├── types/                  # TypeScript type definitions
│   ├── hooks/                  # Custom React hooks
│   ├── contexts/               # React Context providers
│   ├── constants/              # Application constants
│   ├── lib/                    # Utility functions
│   ├── App.tsx                 # Main app component
│   └── main.tsx                # Application entry point
│
├── backend/                     # Backend (Node.js + Express)
│   ├── controllers/            # Request handlers
│   │   ├── authController.js  # Authentication logic
│   │   ├── cycleController.js # Cycle tracking logic
│   │   ├── pregnancyController.js # Pregnancy logic
│   │   └── healthRiskController.js # Health assessment logic
│   ├── routes/                 # API endpoint definitions
│   │   ├── userRoutes.js
│   │   ├── cycleRoutes.js
│   │   ├── pregnancyRoutes.js
│   │   └── healthRiskRoutes.js
│   ├── models/                 # Sequelize models and queries
│   ├── middleware/             # Authentication and utilities
│   ├── config/                 # Database configuration
│   │   ├── database.js        # MySQL connection
│   │   ├── database.sql       # SQL schema
│   │   └── sequelize.js       # Sequelize configuration
│   ├── server.js              # Express application setup
│   ├── package.json           # Backend dependencies
│   └── .env                   # Backend environment variables
│
├── public/                     # Static assets
├── e2e/                        # End-to-end tests
├── .env.example               # Environment variables template
├── vite.config.ts             # Vite configuration
├── tsconfig.json              # TypeScript configuration
├── package.json               # Frontend dependencies
└── README.md                  # This file
```

## Installation

### Prerequisites
- Node.js v16 or higher (v18 recommended)
- npm, yarn, or bun package manager
- MySQL 8.0 (via Docker or local installation)
- Git

### Frontend Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Ridhimaaaa29/EmpowerNest.git
   cd EmpowerNest
   ```

2. **Install Dependencies**
   ```bash
   npm install
   # or using bun
   bun install
   ```

3. **Create Environment File**
   ```bash
   cp .env.example .env.local
   ```

4. **Run Development Server**
   ```bash
   npm run dev
   # Frontend will be available at http://localhost:5173
   ```

### Backend Setup

1. **Navigate to Backend Directory**
   ```bash
   cd backend
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Set Up Database**
   ```bash
   # Option 1: Using Docker
   docker-compose up -d
   
   # Option 2: Using local MySQL
   # Create database and import database.sql schema
   mysql -u root -p empowerNest < config/database.sql
   ```

4. **Configure Environment Variables**
   ```bash
   # Create .env file in backend directory
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_password
   DB_NAME=empowerNest
   DB_PORT=3307          # 3307 for Docker, 3306 for local
   PORT=5000
   JWT_SECRET=your_secret_key_here
   NODE_ENV=development
   ALLOWED_ORIGINS=http://localhost:5173
   ```

5. **Initialize Database**
   ```bash
   npm run init-db
   ```

6. **Start Backend Server**
   ```bash
   npm run dev
   # Backend will be available at http://localhost:5000
   ```

## Environment Variables

### Frontend (.env.local)
```
VITE_API_URL=http://localhost:5000
```

### Backend (.env)
```
# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_secure_password
DB_NAME=empowerNest
DB_PORT=3307

# Server Configuration
PORT=5000
NODE_ENV=development

# Security
JWT_SECRET=your_secret_key_minimum_32_characters
ALLOWED_ORIGINS=http://localhost:5173

# Optional: Third-party integrations
# SENDGRID_API_KEY=your_sendgrid_key
# TWILIO_AUTH_TOKEN=your_twilio_token
```

Never commit `.env` files. Use `.env.example` as template.

## API Endpoints

### Authentication
- `POST /api/users/signup` - User registration
- `POST /api/users/login` - User login
- `GET /api/users/profile` - Get user profile (Protected)
- `PUT /api/users/profile` - Update user profile (Protected)
- `POST /api/users/change-password` - Change password (Protected)

### Cycle Tracking
- `POST /api/cycles` - Create cycle entry (Protected)
- `GET /api/cycles` - Get all cycle entries (Protected)
- `GET /api/cycles/latest` - Get latest cycle entry (Protected)
- `GET /api/cycles/predictions` - Get cycle predictions (Protected)
- `GET /api/cycles/statistics` - Get cycle statistics (Protected)
- `GET /api/cycles/:id` - Get specific entry (Protected)
- `PUT /api/cycles/:id` - Update cycle entry (Protected)
- `DELETE /api/cycles/:id` - Delete cycle entry (Protected)

### Pregnancy Tracking
- `POST /api/pregnancy` - Create pregnancy entry (Protected)
- `GET /api/pregnancy` - Get all pregnancy entries (Protected)
- `GET /api/pregnancy/latest` - Get latest pregnancy entry (Protected)
- `GET /api/pregnancy/:id` - Get specific entry (Protected)
- `PUT /api/pregnancy/:id` - Update pregnancy entry (Protected)
- `DELETE /api/pregnancy/:id` - Delete pregnancy entry (Protected)

### Health Risk Assessment
- `POST /api/health-risk/assessment` - Create health assessment (Protected)
- `GET /api/health-risk/assessment` - Get user assessments (Protected)
- `POST /api/health-risk/analyze` - Analyze health data (Protected)

### Health Check
- `GET /api/health` - Health check endpoint

## Testing

### Frontend Tests
```bash
# Run unit tests
npm run test

# Run tests with UI
npm run test:ui

# Run tests with coverage
npm run test:coverage

# Run E2E tests
npm run e2e

# Run E2E tests in UI mode
npm run e2e:ui
```

### Backend Tests
```bash
cd backend
npm run test
npm run test:watch
npm run test:coverage
```

## Building & Deployment

### Build Frontend
```bash
npm run build
# Output: dist/

# Preview build locally
npm run preview
```

### Deploy to Vercel (Frontend)
```bash
npm install -g vercel
vercel
```

See [VERCEL_DEPLOYMENT_GUIDE.md](VERCEL_DEPLOYMENT_GUIDE.md) for detailed instructions.

## Running Full Stack Locally

```bash
# Terminal 1: Frontend
npm run dev

# Terminal 2: Backend
cd backend && npm run dev
```

Or use the combined script:
```bash
npm run dev:all
```

## Current Limitations

- **AI Insights**: Currently rule-based and pattern-based (not machine learning)
- **Real-Time Updates**: Using polling instead of WebSocket
- **Mobile App**: Web-only, no native iOS/Android apps
- **Data Export**: CSV export only, no PDF reports yet
- **Multi-User Sharing**: No partner or care provider sharing features
- **Offline Mode**: Limited offline functionality
- **Localization**: English only
- **Healthcare Integration**: No EHR/EMR integration

## Future Scope

### Phase 2 - Enhanced Analytics
- Advanced ML-based health predictions
- Personalized nutrition recommendations
- Sleep quality analysis and recommendations
- Integration with wearable devices (Apple Watch, Fitbit)

### Phase 3 - Community & Collaboration
- Support group forums by health stage
- Doctor and midwife consultation booking
- Partner/care provider sharing features
- Community health challenges and gamification

### Phase 4 - Enterprise & Healthcare
- Integration with hospital management systems
- HIPAA compliance certification
- Healthcare provider dashboard
- Aggregate health data for research

### Phase 5 - Global Expansion
- Multi-language support
- Localized health resources
- Integration with regional healthcare systems
- Cultural health practices database

## Scalability Considerations

### Current Implementation
- Single MySQL database on port 3307 or 3306
- Frontend deployed on Vercel
- Backend ready for cloud deployment

### Scaling Strategy
1. **Database**: Implement read replicas, database sharding
2. **Caching**: Redis for session and frequent query caching
3. **API**: Implement API rate limiting and request queuing
4. **Infrastructure**: Containerize with Docker, deploy on Kubernetes
5. **Storage**: Cloud storage (S3) for file uploads and exports
6. **Monitoring**: Implement APM (Application Performance Monitoring)

## Security Features

- **Password Hashing**: Bcryptjs with 10 rounds
- **JWT Authentication**: 7-day token expiration
- **CORS Protection**: Configurable allowed origins
- **SQL Injection Prevention**: Parameterized queries via Sequelize
- **XSS Protection**: Input validation and sanitization
- **Environment Variable Security**: No hardcoded credentials
- **Database Foreign Keys**: Data integrity constraints

## Contributors

- **Ridhima** - Frontend Development & AI Integration
- **Aditya** - Backend Development & Database Architecture

## License

MIT License - See LICENSE file for details

## Contact & Support

For issues, questions, or contributions:
- GitHub Issues: [Project Repository Issues](https://github.com/Ridhimaaaa29/EmpowerNest/issues)
- Email: support@empowernest.com

## Acknowledgments

- Shadcn/ui for beautiful React components
- Tailwind CSS for utility-first styling
- React Query for server state management
- Sequelize for database ORM
- The open-source community for invaluable tools and libraries  


