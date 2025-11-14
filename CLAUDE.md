# CLAUDE.md - PowerPow (Power BI Clone) Codebase Guide

**Last Updated:** 2025-11-14
**Project:** PowerPow - Full Stack Business Intelligence Platform
**License:** MIT

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Directory Structure](#directory-structure)
4. [Technology Stack](#technology-stack)
5. [Development Setup](#development-setup)
6. [Key Files Reference](#key-files-reference)
7. [Coding Conventions](#coding-conventions)
8. [Common Development Tasks](#common-development-tasks)
9. [API Structure](#api-structure)
10. [Database Schema](#database-schema)
11. [Security Considerations](#security-considerations)
12. [Testing Guidelines](#testing-guidelines)
13. [Important Context for AI Assistants](#important-context-for-ai-assistants)
14. [Areas Requiring Special Attention](#areas-requiring-special-attention)

---

## Project Overview

PowerPow is a comprehensive, open-source alternative to Microsoft Power BI, built as a full-stack business intelligence and data visualization platform.

### Core Capabilities
- **Interactive Dashboard Builder** - Drag-and-drop interface for creating custom dashboards
- **Advanced Visualizations** - Multiple chart types (bar, line, pie, scatter, KPI, maps, gauge, treemap, waterfall)
- **Data Integration** - Support for CSV, Excel, JSON uploads plus database and API connections
- **Real-time Features** - Live data streaming, filtering, and slicers
- **AI-Powered Insights** - Automated data analysis and recommendations
- **ETL Pipeline Builder** - Visual data transformation workflows
- **Collaboration** - Dashboard sharing with role-based permissions
- **Export Capabilities** - PDF, PNG, and CSV export functionality

### Project Purpose
Provide an enterprise-grade, self-hosted business intelligence solution with modern UX, comprehensive analytics features, and collaborative capabilities.

---

## Architecture

### High-Level Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend (React)                        │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Dashboard  │  │   Charts &   │  │   AI/ETL     │       │
│  │   Builder   │  │   Analytics  │  │   Features   │       │
│  └─────────────┘  └──────────────┘  └──────────────┘       │
│           │                │                 │               │
│           └────────────────┴─────────────────┘               │
│                           │                                  │
└───────────────────────────┼──────────────────────────────────┘
                            │ REST API (Axios)
┌───────────────────────────┼──────────────────────────────────┐
│                           ▼                                  │
│                  Backend (Express.js)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Auth    │  │Dashboard │  │  Data    │  │  Export  │   │
│  │  Routes  │  │  Routes  │  │  Routes  │  │  Routes  │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │             │              │              │          │
│  ┌────▼─────────────▼──────────────▼──────────────▼─────┐  │
│  │              Middleware Layer                        │  │
│  │  (Auth, Upload, Error Handling, Rate Limiting)       │  │
│  └────────────────────────┬──────────────────────────────┘  │
│                           ▼                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         Services (Data Processing, Business Logic)  │   │
│  └────────────────────────┬────────────────────────────┘   │
└───────────────────────────┼──────────────────────────────────┘
                            │ SQL Queries
┌───────────────────────────┼──────────────────────────────────┐
│                           ▼                                  │
│                   PostgreSQL Database                        │
│  ┌────────┐  ┌────────────┐  ┌──────────┐  ┌────────┐     │
│  │ Users  │  │ Dashboards │  │  Charts  │  │  Data  │     │
│  └────────┘  └────────────┘  └──────────┘  └────────┘     │
└──────────────────────────────────────────────────────────────┘
```

### Design Patterns
- **Backend:** MVC architecture with service layer
- **Frontend:** Component-based architecture with Context API for state management
- **Data Flow:** Unidirectional data flow (React) with server-driven data updates
- **Authentication:** JWT-based stateless authentication
- **API Design:** RESTful principles with resource-based routing

---

## Directory Structure

```
powpow/
├── .claude/                          # Claude Code configuration
│   └── settings.local.json           # Claude permissions and settings
│
├── .git/                             # Git repository
│
├── backend/                          # Node.js/Express backend
│   ├── src/
│   │   ├── controllers/              # Request handlers and business logic
│   │   │   ├── auth.js               # Authentication logic
│   │   │   ├── dashboards.js         # Dashboard CRUD operations
│   │   │   └── data.js               # Data source management
│   │   │
│   │   ├── database/                 # Database setup and migrations
│   │   │   ├── connection.js         # PostgreSQL pool configuration
│   │   │   ├── migrations.js         # Schema creation scripts
│   │   │   └── seed.js               # Sample data generation
│   │   │
│   │   ├── middleware/               # Express middleware
│   │   │   ├── auth.js               # JWT verification, role checks
│   │   │   ├── error.js              # Centralized error handling
│   │   │   └── upload.js             # Multer file upload config
│   │   │
│   │   ├── models/                   # Data models
│   │   │   ├── Chart.js              # Chart model
│   │   │   ├── Dashboard.js          # Dashboard model
│   │   │   ├── DataSource.js         # Data source model
│   │   │   └── User.js               # User model
│   │   │
│   │   ├── routes/                   # API route definitions
│   │   │   ├── auth.js               # /api/auth routes
│   │   │   ├── charts.js             # /api/charts routes
│   │   │   ├── dashboards.js         # /api/dashboards routes
│   │   │   ├── data.js               # /api/data routes
│   │   │   ├── export.js             # /api/export routes
│   │   │   └── users.js              # /api/users routes
│   │   │
│   │   ├── services/                 # Business logic services
│   │   │   └── dataProcessor.js      # Data transformation, aggregation
│   │   │
│   │   └── server.js                 # Application entry point
│   │
│   ├── .env.example                  # Environment variable template
│   └── package.json                  # Backend dependencies
│
├── frontend/                         # React/TypeScript frontend
│   ├── build/                        # Production build output
│   │
│   ├── public/                       # Static assets
│   │
│   ├── src/
│   │   ├── components/               # Reusable React components
│   │   │   ├── AI/                   # AI-powered features
│   │   │   │   └── InsightsDashboard.tsx    # AI insights (18,904 lines)
│   │   │   │
│   │   │   ├── Charts/               # Chart components
│   │   │   │   ├── GaugeChart.tsx    # Gauge visualization (7,105 lines)
│   │   │   │   ├── TreemapChart.tsx  # Treemap visualization (4,402 lines)
│   │   │   │   ├── WaterfallChart.tsx # Waterfall chart (7,148 lines)
│   │   │   │   └── index.ts          # Chart exports
│   │   │   │
│   │   │   ├── Dashboard/            # Dashboard-specific components
│   │   │   │   └── CreateDashboardModal.tsx  # Dashboard creation (16,467 lines)
│   │   │   │
│   │   │   ├── ETL/                  # ETL pipeline features
│   │   │   │   └── ETLPipelineBuilder.tsx    # Visual ETL builder (17,980 lines)
│   │   │   │
│   │   │   ├── Layout/               # Layout components
│   │   │   │   ├── Layout.tsx        # Main layout wrapper
│   │   │   │   ├── Navbar.tsx        # Top navigation bar
│   │   │   │   └── Sidebar.tsx       # Side navigation
│   │   │   │
│   │   │   └── RealTime/             # Real-time streaming features
│   │   │       └── RealTimeDashboard.tsx     # Live data (16,194 lines)
│   │   │
│   │   ├── contexts/                 # React Context providers
│   │   │   ├── AuthContext.tsx       # Authentication state
│   │   │   ├── DashboardContext.tsx  # Dashboard state (9,907 lines)
│   │   │   └── ThemeContext.tsx      # Theme management
│   │   │
│   │   ├── pages/                    # Page components (routes)
│   │   │   ├── Analytics.tsx         # Analytics page
│   │   │   ├── ChartsDemo.tsx        # Chart showcase
│   │   │   ├── Dashboard.tsx         # Main dashboard home
│   │   │   ├── DashboardBuilder.tsx  # Dashboard builder interface
│   │   │   ├── Dashboards.tsx        # Dashboard list/management
│   │   │   ├── DataSources.tsx       # Data source management
│   │   │   ├── Login.tsx             # Login page
│   │   │   ├── PublicGallery.tsx     # Public dashboard browser
│   │   │   ├── Register.tsx          # Registration page
│   │   │   ├── SharedWithMe.tsx      # Shared dashboards view
│   │   │   └── Team.tsx              # Team management
│   │   │
│   │   ├── services/                 # API clients and utilities
│   │   │   ├── aiInsights.ts         # AI analytics service
│   │   │   ├── api.ts                # Main API client (Axios)
│   │   │   ├── etlPipeline.ts        # ETL pipeline logic
│   │   │   └── realTimeStreaming.ts  # WebSocket/streaming
│   │   │
│   │   ├── types/                    # TypeScript definitions
│   │   │   └── index.ts              # Shared type definitions
│   │   │
│   │   ├── App.tsx                   # Main app component
│   │   ├── index.tsx                 # React entry point
│   │   └── setupTests.ts             # Test configuration
│   │
│   ├── package.json                  # Frontend dependencies
│   ├── postcss.config.js             # PostCSS configuration
│   ├── tailwind.config.js            # TailwindCSS configuration
│   └── tsconfig.json                 # TypeScript configuration
│
├── .gitattributes                    # Git attributes
├── .gitignore                        # Git ignore patterns
├── CLAUDE.md                         # This file
└── README.md                         # Project documentation
```

---

## Technology Stack

### Backend Technologies
| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | Latest | Runtime environment |
| Express.js | 4.18.2 | Web framework |
| PostgreSQL | 8.11.3+ | Primary database |
| JWT | 9.0.2 | Authentication tokens |
| bcryptjs | 2.4.3 | Password hashing |
| Multer | 1.4.5 | File upload handling |
| Puppeteer | 21.1.1 | PDF generation |
| Canvas | 2.11.2 | Image rendering |
| Joi | 17.9.2 | Input validation |
| XLSX | 0.18.5 | Excel file processing |
| csv-parser | 3.0.0 | CSV file processing |
| Helmet | 7.0.0 | Security headers |
| Morgan | 1.10.0 | HTTP logging |
| Nodemailer | 6.9.4 | Email sending |

### Frontend Technologies
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19.1.1 | UI framework |
| TypeScript | 4.9.5 | Type safety |
| TailwindCSS | 3.4.17 | Styling framework |
| Chart.js | 4.5.0 | Chart rendering |
| D3.js | 7.9.0 | Advanced visualizations |
| Framer Motion | 12.23.12 | Animations |
| @dnd-kit | 6.3.1 / 10.0.0 | Drag and drop |
| React Query | 5.85.5 | Data fetching/caching |
| React Router | 7.8.2 | Client-side routing |
| React Hook Form | 7.62.0 | Form management |
| Axios | 1.11.0 | HTTP client |
| Lucide React | 0.542.0 | Icon library |
| jsPDF | 3.0.2 | PDF generation |
| html2canvas | 1.4.1 | HTML to image |

### Development Tools
- **Backend:** nodemon (auto-reload), Jest + Supertest (testing)
- **Frontend:** Create React App, React Testing Library
- **Module System:** ES Modules (backend), ESNext (frontend)

---

## Development Setup

### Prerequisites
- Node.js (v16+)
- PostgreSQL (v12+)
- npm or yarn

### Initial Setup

#### 1. Backend Setup
```bash
cd backend

# Install dependencies
npm install

# Create .env file from template
cp .env.example .env

# Edit .env with your configuration
# Required: DB credentials, JWT secret, SMTP settings

# Run database migrations (creates tables)
npm run migrate

# (Optional) Seed sample data
npm run seed

# Start development server (port 5000)
npm run dev
```

#### 2. Frontend Setup
```bash
cd frontend

# Install dependencies
npm install

# Start development server (port 3000)
npm start
```

#### 3. Database Setup
```sql
-- Create database
CREATE DATABASE powerbi_clone;

-- Enable UUID extension (migrations will do this automatically)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```

### Environment Variables

#### Backend (.env)
```env
NODE_ENV=development              # development | production
PORT=5000                         # Backend server port
DB_HOST=localhost                 # PostgreSQL host
DB_PORT=5432                      # PostgreSQL port
DB_NAME=powerbi_clone             # Database name
DB_USER=postgres                  # Database user
DB_PASSWORD=your_password         # Database password
JWT_SECRET=your_jwt_secret        # JWT signing key (keep secure!)
JWT_EXPIRE=30d                    # Token expiration
EMAIL_FROM=noreply@yourapp.com    # Sender email
EMAIL_HOST=smtp.gmail.com         # SMTP server
EMAIL_PORT=587                    # SMTP port
EMAIL_USER=your_email@gmail.com   # SMTP username
EMAIL_PASS=your_app_password      # SMTP password
FRONTEND_URL=http://localhost:3000 # CORS origin
UPLOAD_PATH=./uploads             # File upload directory
MAX_FILE_SIZE=10485760            # 10MB in bytes
```

### Available Scripts

#### Backend
```bash
npm start          # Production server
npm run dev        # Development with auto-reload
npm test           # Run Jest tests
npm run migrate    # Create database tables
npm run seed       # Insert sample data
```

#### Frontend
```bash
npm start          # Development server (localhost:3000)
npm run build      # Production build
npm test           # Run tests
npm run eject      # Eject from CRA (irreversible)
```

---

## Key Files Reference

### Backend Entry Points

#### `/backend/src/server.js` (Main Application)
- Express app initialization
- Middleware stack setup (helmet, cors, compression, rate limiting)
- Route registration (6 API modules)
- Error handling middleware
- Graceful shutdown handlers
- Health check endpoint: `GET /api/health`

**Middleware Stack Order:**
1. helmet() - Security headers
2. cors() - CORS configuration
3. compression() - Response compression
4. express.json() - JSON body parsing
5. morgan() - HTTP logging
6. rateLimiter - 100 req/15min per IP
7. Routes
8. Error handler

#### `/backend/src/database/connection.js`
- PostgreSQL connection pool
- Configuration from environment variables
- Error handling and logging

#### `/backend/src/database/migrations.js`
- Database schema creation
- Table definitions (users, dashboards, data_sources, charts, dashboard_shares, data_cache)
- Indexes and constraints
- UUID extension setup

### Frontend Entry Points

#### `/frontend/src/index.tsx`
- React 19 root rendering
- StrictMode wrapper
- Web vitals monitoring

#### `/frontend/src/App.tsx`
- Provider hierarchy:
  - QueryClientProvider (React Query)
  - ThemeProvider (light/dark mode)
  - AuthProvider (authentication state)
  - DashboardProvider (dashboard state)
- React Router configuration (9 routes)
- Toast notifications (react-hot-toast)
- Protected route wrapper

### Critical Service Files

#### `/backend/src/services/dataProcessor.js`
**Purpose:** Advanced data processing and transformation
**Key Functions:**
- `processFileData(file, type)` - Parse CSV/Excel/JSON files
- `inferDataTypes(data)` - Automatic type detection
- `validateData(data, schema)` - Data validation
- `transformData(data, transformations)` - Apply transformations (uppercase, lowercase, trim, multiply, date format)
- `aggregateData(data, aggregations)` - Compute aggregations (sum, avg, count, min, max)
- `groupData(data, groupBy)` - Group and aggregate operations

#### `/frontend/src/services/api.ts`
**Purpose:** Centralized API client with Axios
**Key Exports:**
- `authService` - login, register, getProfile, updateProfile, changePassword
- `dataService` - upload, create, getAll, getById, update, delete, getData, getPublicDataSources
- `dashboardService` - create, getAll, getById, update, delete, share, duplicate, getShared, getPublic
- `chartService` - create, getAll, getById, update, delete, getData
- `exportService` - exportDashboard, exportChart

**Interceptors:**
- Request: Adds JWT token from localStorage
- Response: Redirects to /login on 401 errors

### Critical Context Files

#### `/frontend/src/contexts/AuthContext.tsx`
**State Management:**
- User authentication state
- Login/logout functionality
- Token management
- User profile data

#### `/frontend/src/contexts/DashboardContext.tsx` (9,907 lines)
**State Management:**
- Active dashboard state
- Dashboard list management
- Chart operations
- Filter management
- Real-time updates

### Large Component Files (Special Attention Required)

These files are exceptionally large and may require special handling:

- `/frontend/src/components/AI/InsightsDashboard.tsx` (18,904 lines)
- `/frontend/src/components/ETL/ETLPipelineBuilder.tsx` (17,980 lines)
- `/frontend/src/components/Dashboard/CreateDashboardModal.tsx` (16,467 lines)
- `/frontend/src/components/RealTime/RealTimeDashboard.tsx` (16,194 lines)
- `/frontend/src/contexts/DashboardContext.tsx` (9,907 lines)
- `/frontend/src/components/Charts/GaugeChart.tsx` (7,105 lines)
- `/frontend/src/components/Charts/WaterfallChart.tsx` (7,148 lines)

**Important:** When modifying these files, make targeted edits rather than rewriting entire files.

---

## Coding Conventions

### Backend Conventions

#### File Naming
- **Files:** camelCase.js (e.g., `dataProcessor.js`, `auth.js`)
- **Models:** PascalCase.js (e.g., `User.js`, `Dashboard.js`)

#### Code Style
```javascript
// Use ES Modules
import express from 'express';
import { someFunction } from './utils.js';

// Async/await for async operations
const getData = async (req, res) => {
  try {
    const result = await db.query('SELECT * FROM users');
    res.json(result.rows);
  } catch (error) {
    console.error('Error:', error);
    res.status(500).json({ error: 'Internal server error' });
  }
};

// Function naming: camelCase
// Variables: camelCase
// Constants: UPPER_SNAKE_CASE
const PORT = process.env.PORT || 5000;
```

#### Database Conventions
- **Table names:** snake_case, plural (e.g., `users`, `data_sources`)
- **Column names:** snake_case (e.g., `first_name`, `created_at`)
- **Primary keys:** `id` (UUID type)
- **Foreign keys:** `{table}_id` (e.g., `user_id`, `dashboard_id`)
- **Timestamps:** `created_at`, `updated_at`

#### API Response Format
```javascript
// Success response
{
  "data": { /* result object or array */ },
  "message": "Success message"
}

// Error response
{
  "error": "Error message",
  "details": { /* optional error details */ }
}
```

### Frontend Conventions

#### File Naming
- **Components:** PascalCase.tsx (e.g., `Dashboard.tsx`, `CreateDashboardModal.tsx`)
- **Services:** camelCase.ts (e.g., `api.ts`, `aiInsights.ts`)
- **Types:** index.ts or descriptive names

#### Code Style
```typescript
// Use TypeScript for type safety
interface User {
  id: string;
  email: string;
  firstName: string;
  lastName: string;
  role: 'admin' | 'user' | 'viewer';
}

// Functional components with TypeScript
const Dashboard: React.FC = () => {
  const [data, setData] = useState<User[]>([]);

  useEffect(() => {
    fetchData();
  }, []);

  return <div>Dashboard Content</div>;
};

// Props interface
interface ButtonProps {
  onClick: () => void;
  children: React.ReactNode;
  variant?: 'primary' | 'secondary';
}

const Button: React.FC<ButtonProps> = ({ onClick, children, variant = 'primary' }) => {
  return <button onClick={onClick}>{children}</button>;
};
```

#### Component Structure
```typescript
// 1. Imports
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';

// 2. Type definitions
interface ComponentProps { /* ... */ }

// 3. Component definition
const Component: React.FC<ComponentProps> = (props) => {
  // 4. Hooks
  const navigate = useNavigate();
  const [state, setState] = useState();

  // 5. Effects
  useEffect(() => {
    // Side effects
  }, []);

  // 6. Handlers
  const handleClick = () => {
    // Handler logic
  };

  // 7. Render
  return (
    <div>Content</div>
  );
};

// 8. Export
export default Component;
```

#### Styling Conventions
- Use TailwindCSS utility classes
- Custom colors defined in `tailwind.config.js`
- Responsive design: mobile-first approach
- Animations: Framer Motion for complex animations

```tsx
// TailwindCSS usage
<div className="flex items-center justify-between p-4 bg-gray-100 dark:bg-gray-800 rounded-lg shadow-md hover:shadow-lg transition-shadow">
  <h2 className="text-xl font-semibold text-gray-900 dark:text-white">
    Title
  </h2>
</div>
```

### General Conventions

#### Error Handling
```javascript
// Backend - Always use try-catch for async operations
try {
  const result = await someAsyncOperation();
  res.json({ data: result });
} catch (error) {
  console.error('Operation failed:', error);
  res.status(500).json({ error: 'Operation failed' });
}

// Frontend - Use try-catch or .catch() for API calls
try {
  const response = await api.getData();
  setData(response.data);
} catch (error) {
  toast.error('Failed to load data');
  console.error(error);
}
```

#### Comments
- Use JSDoc for function documentation
- Inline comments for complex logic
- TODO comments for future improvements

```javascript
/**
 * Process uploaded file data and infer column types
 * @param {Object} file - Uploaded file object
 * @param {string} type - File type (csv, excel, json)
 * @returns {Promise<Object>} Processed data with inferred types
 */
const processFileData = async (file, type) => {
  // Implementation
};
```

---

## Common Development Tasks

### Adding a New API Endpoint

1. **Create/Update Controller** (`backend/src/controllers/`)
```javascript
// backend/src/controllers/myController.js
export const myNewEndpoint = async (req, res) => {
  try {
    // Implementation
    res.json({ data: result });
  } catch (error) {
    console.error('Error:', error);
    res.status(500).json({ error: 'Error message' });
  }
};
```

2. **Add Route** (`backend/src/routes/`)
```javascript
// backend/src/routes/myRoutes.js
import express from 'express';
import { myNewEndpoint } from '../controllers/myController.js';
import { protect } from '../middleware/auth.js';

const router = express.Router();

router.get('/endpoint', protect, myNewEndpoint);

export default router;
```

3. **Register Route in Server** (`backend/src/server.js`)
```javascript
import myRoutes from './routes/myRoutes.js';
app.use('/api/my-resource', myRoutes);
```

4. **Add Frontend Service** (`frontend/src/services/api.ts`)
```typescript
export const myService = {
  getData: () => api.get('/my-resource/endpoint'),
  // ... other methods
};
```

### Adding a New Database Table

1. **Update Migrations** (`backend/src/database/migrations.js`)
```javascript
await client.query(`
  CREATE TABLE IF NOT EXISTS my_new_table (
    id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  )
`);

// Add indexes
await client.query(`
  CREATE INDEX IF NOT EXISTS idx_my_table_user_id ON my_new_table(user_id)
`);
```

2. **Create Model** (`backend/src/models/MyModel.js`)
```javascript
import db from '../database/connection.js';

class MyModel {
  static async create(data) {
    const query = 'INSERT INTO my_new_table (name, user_id) VALUES ($1, $2) RETURNING *';
    const result = await db.query(query, [data.name, data.userId]);
    return result.rows[0];
  }

  static async findById(id) {
    const query = 'SELECT * FROM my_new_table WHERE id = $1';
    const result = await db.query(query, [id]);
    return result.rows[0];
  }
}

export default MyModel;
```

3. **Run Migration**
```bash
npm run migrate
```

### Adding a New React Component

1. **Create Component File** (`frontend/src/components/MyComponent.tsx`)
```typescript
import React from 'react';

interface MyComponentProps {
  title: string;
  onAction: () => void;
}

const MyComponent: React.FC<MyComponentProps> = ({ title, onAction }) => {
  return (
    <div className="p-4 bg-white rounded-lg shadow">
      <h2 className="text-xl font-semibold">{title}</h2>
      <button onClick={onAction} className="mt-4 px-4 py-2 bg-blue-500 text-white rounded">
        Action
      </button>
    </div>
  );
};

export default MyComponent;
```

2. **Use Component in Page**
```typescript
import MyComponent from '../components/MyComponent';

const MyPage: React.FC = () => {
  const handleAction = () => {
    console.log('Action triggered');
  };

  return (
    <div>
      <MyComponent title="My Title" onAction={handleAction} />
    </div>
  );
};
```

### Adding a New Chart Type

1. **Create Chart Component** (`frontend/src/components/Charts/MyChart.tsx`)
2. **Export from Index** (`frontend/src/components/Charts/index.ts`)
3. **Update Chart Type Definitions** (`frontend/src/types/index.ts`)
4. **Add to Dashboard Builder** (`frontend/src/pages/DashboardBuilder.tsx`)
5. **Add Backend Chart Data Processing** if needed

### Running Tests

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test

# Run specific test file
npm test -- MyComponent.test.tsx
```

---

## API Structure

### Base URL
- **Development:** `http://localhost:5000/api`
- **Production:** Configure via environment variable

### Authentication
All protected endpoints require JWT token in Authorization header:
```
Authorization: Bearer <token>
```

### Endpoints Overview

#### Authentication (`/api/auth`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/register` | No | Register new user |
| POST | `/login` | No | Login and get token |
| GET | `/profile` | Yes | Get user profile |
| PUT | `/profile` | Yes | Update user profile |
| PUT | `/change-password` | Yes | Change password |

#### Users (`/api/users`)
| Method | Endpoint | Auth | Role | Description |
|--------|----------|------|------|-------------|
| GET | `/` | Yes | Admin | Get all users |
| GET | `/:id` | Yes | Admin | Get user by ID |
| PUT | `/:id` | Yes | Admin | Update user |
| DELETE | `/:id` | Yes | Admin | Delete user |

#### Dashboards (`/api/dashboards`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/` | Yes | Create dashboard |
| GET | `/` | Yes | Get user's dashboards |
| GET | `/shared` | Yes | Get dashboards shared with user |
| GET | `/public` | No | Get public dashboards |
| GET | `/:id` | Yes/No | Get dashboard by ID |
| PUT | `/:id` | Yes | Update dashboard |
| DELETE | `/:id` | Yes | Delete dashboard |
| POST | `/:id/share` | Yes | Share dashboard |
| POST | `/:id/duplicate` | Yes | Duplicate dashboard |

#### Data Sources (`/api/data`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/upload` | Yes | Upload CSV/Excel file |
| POST | `/` | Yes | Create data source |
| GET | `/` | Yes | Get user's data sources |
| GET | `/public` | No | Get public data sources |
| GET | `/:id` | Yes | Get data source by ID |
| GET | `/:id/data` | Yes | Get data from source |
| PUT | `/:id` | Yes | Update data source |
| DELETE | `/:id` | Yes | Delete data source |

#### Charts (`/api/charts`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/` | Yes | Create chart |
| GET | `/dashboard/:dashboardId` | Yes | Get charts for dashboard |
| GET | `/:id` | Yes | Get chart by ID |
| GET | `/:id/data` | Yes | Get chart data with filters |
| PUT | `/:id` | Yes | Update chart |
| DELETE | `/:id` | Yes | Delete chart |

#### Export (`/api/export`)
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/dashboard/:id/pdf` | Yes | Export dashboard as PDF |
| POST | `/dashboard/:id/png` | Yes | Export dashboard as PNG |
| POST | `/chart/:id/csv` | Yes | Export chart data as CSV |

### Request/Response Examples

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "firstName": "John",
  "lastName": "Doe"
}

Response: 201 Created
{
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "user"
  },
  "token": "jwt-token-here"
}
```

#### Create Dashboard
```http
POST /api/dashboards
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Sales Dashboard",
  "description": "Q4 2025 Sales Analysis",
  "layout": {},
  "filters": {},
  "isPublic": false
}

Response: 201 Created
{
  "data": {
    "id": "uuid",
    "title": "Sales Dashboard",
    "description": "Q4 2025 Sales Analysis",
    "ownerId": "user-uuid",
    "layout": {},
    "filters": {},
    "isPublic": false,
    "createdAt": "2025-11-14T...",
    "updatedAt": "2025-11-14T..."
  }
}
```

#### Get Chart Data with Filters
```http
GET /api/charts/:id/data?filters={"category":"Electronics","dateRange":{"start":"2025-01-01","end":"2025-12-31"}}
Authorization: Bearer <token>

Response: 200 OK
{
  "data": [
    { "label": "Q1", "value": 15000 },
    { "label": "Q2", "value": 18000 },
    { "label": "Q3", "value": 22000 },
    { "label": "Q4", "value": 25000 }
  ]
}
```

---

## Database Schema

### Tables Overview

#### `users`
```sql
CREATE TABLE users (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  role VARCHAR(20) DEFAULT 'user',  -- admin, user, viewer
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

#### `dashboards`
```sql
CREATE TABLE dashboards (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  owner_id UUID REFERENCES users(id) ON DELETE CASCADE,
  layout JSONB,                      -- Flexible layout configuration
  filters JSONB,                     -- Dashboard-level filters
  is_public BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_dashboards_owner ON dashboards(owner_id);
CREATE INDEX idx_dashboards_public ON dashboards(is_public);
```

#### `data_sources`
```sql
CREATE TABLE data_sources (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  type VARCHAR(50) NOT NULL,         -- file, database, api
  config JSONB,                      -- Connection configuration
  file_path VARCHAR(500),            -- For uploaded files
  metadata JSONB,                    -- Columns, row count, types
  owner_id UUID REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_data_sources_owner ON data_sources(owner_id);
CREATE INDEX idx_data_sources_type ON data_sources(type);
```

#### `charts`
```sql
CREATE TABLE charts (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  dashboard_id UUID REFERENCES dashboards(id) ON DELETE CASCADE,
  data_source_id UUID REFERENCES data_sources(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  type VARCHAR(50) NOT NULL,         -- bar, line, pie, scatter, kpi, map, gauge, treemap, waterfall
  config JSONB,                      -- Chart configuration (axes, colors, aggregations)
  position JSONB,                    -- Position on dashboard (x, y, width, height)
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_charts_dashboard ON charts(dashboard_id);
CREATE INDEX idx_charts_data_source ON charts(data_source_id);
```

#### `dashboard_shares`
```sql
CREATE TABLE dashboard_shares (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  dashboard_id UUID REFERENCES dashboards(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  permission VARCHAR(20) DEFAULT 'view',  -- view, edit
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(dashboard_id, user_id)
);

CREATE INDEX idx_shares_dashboard ON dashboard_shares(dashboard_id);
CREATE INDEX idx_shares_user ON dashboard_shares(user_id);
```

#### `data_cache`
```sql
CREATE TABLE data_cache (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  cache_key VARCHAR(255) UNIQUE NOT NULL,
  data JSONB NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_cache_key ON data_cache(cache_key);
CREATE INDEX idx_cache_expires ON data_cache(expires_at);
```

### Relationships
```
users (1) ──────< (many) dashboards
users (1) ──────< (many) data_sources
users (many) >──< (many) dashboards (via dashboard_shares)
dashboards (1) ──< (many) charts
data_sources (1) ─< (many) charts
```

### JSONB Field Structures

#### `dashboards.layout` Example
```json
{
  "grid": {
    "columns": 12,
    "rowHeight": 100
  },
  "widgets": [
    {
      "id": "chart-uuid",
      "x": 0,
      "y": 0,
      "width": 6,
      "height": 4
    }
  ]
}
```

#### `charts.config` Example
```json
{
  "xAxis": "date",
  "yAxis": "sales",
  "aggregation": "sum",
  "colors": ["#3B82F6", "#10B981"],
  "legend": true,
  "tooltips": true
}
```

#### `data_sources.metadata` Example
```json
{
  "columns": [
    { "name": "date", "type": "date" },
    { "name": "sales", "type": "number" },
    { "name": "category", "type": "string" }
  ],
  "rowCount": 1500,
  "fileSize": 45000
}
```

---

## Security Considerations

### Authentication & Authorization

#### JWT Token Management
- **Token Storage:** Frontend stores JWT in localStorage
- **Token Expiration:** Configurable via `JWT_EXPIRE` (default: 30 days)
- **Token Validation:** All protected routes use `protect` middleware
- **Role-Based Access:** `authorize(['admin'])` middleware for admin-only routes

#### Password Security
- **Hashing:** bcryptjs with salt rounds
- **Validation:** Minimum length requirements (implement in validation)
- **Password Change:** Requires current password verification

### Input Validation

#### Backend Validation (Joi)
```javascript
import Joi from 'joi';

const schema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(8).required(),
  firstName: Joi.string().max(100),
  lastName: Joi.string().max(100)
});

const { error, value } = schema.validate(req.body);
```

#### Frontend Validation (React Hook Form + Joi)
```typescript
import { useForm } from 'react-hook-form';
import { joiResolver } from '@hookform/resolvers/joi';
import Joi from 'joi';

const schema = Joi.object({
  email: Joi.string().email({ tlds: false }).required(),
  password: Joi.string().min(8).required()
});

const { register, handleSubmit } = useForm({
  resolver: joiResolver(schema)
});
```

### SQL Injection Prevention
- **Parameterized Queries:** Always use `$1, $2` placeholders
- **Never concatenate user input** into SQL strings

```javascript
// SAFE ✅
const result = await db.query('SELECT * FROM users WHERE email = $1', [email]);

// UNSAFE ❌ - Never do this
const result = await db.query(`SELECT * FROM users WHERE email = '${email}'`);
```

### File Upload Security

#### Current Configuration (`backend/src/middleware/upload.js`)
- **Max file size:** 10MB (configurable via `MAX_FILE_SIZE`)
- **Allowed types:** CSV, Excel, JSON
- **File naming:** Unique filenames to prevent collisions
- **Storage location:** Configurable via `UPLOAD_PATH`

#### Important Considerations
- Validate file content, not just extension
- Scan uploaded files for malware (not currently implemented)
- Limit storage quota per user (not currently implemented)
- Clean up orphaned files periodically

### CORS Configuration
```javascript
// backend/src/server.js
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:3000',
  credentials: true
}));
```

### Rate Limiting
```javascript
// backend/src/server.js
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 100,                   // 100 requests per window
  message: 'Too many requests from this IP'
});
```

### Security Headers (Helmet)
```javascript
app.use(helmet());
```
Sets various HTTP headers:
- X-Content-Type-Options
- X-Frame-Options
- X-XSS-Protection
- Strict-Transport-Security

### Environment Variables
- **Never commit `.env` files** to version control
- **Always use `.env.example`** as template
- **Rotate secrets regularly** (JWT_SECRET, database passwords)
- **Use strong secrets** (minimum 32 characters, random)

### XSS Prevention
- **Frontend:** React automatically escapes JSX content
- **Backend:** Validate and sanitize user input
- **Content Security Policy:** Consider implementing CSP headers

### Important Security TODOs
1. Implement CSRF protection for state-changing operations
2. Add input sanitization library (e.g., DOMPurify for frontend)
3. Implement account lockout after failed login attempts
4. Add email verification for new accounts
5. Implement 2FA (Two-Factor Authentication)
6. Add audit logging for sensitive operations
7. Implement file scanning for uploads
8. Add HTTPS redirect in production
9. Implement session management (refresh tokens)
10. Add database query logging for security monitoring

---

## Testing Guidelines

### Backend Testing (Jest + Supertest)

#### Test File Structure
```
backend/src/
├── controllers/
│   └── auth.js
└── __tests__/
    └── auth.test.js
```

#### Example Test
```javascript
// backend/src/__tests__/auth.test.js
import request from 'supertest';
import app from '../server.js';

describe('Auth API', () => {
  describe('POST /api/auth/register', () => {
    it('should register a new user', async () => {
      const res = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'test@example.com',
          password: 'Test1234!',
          firstName: 'Test',
          lastName: 'User'
        });

      expect(res.status).toBe(201);
      expect(res.body).toHaveProperty('token');
      expect(res.body.data.email).toBe('test@example.com');
    });

    it('should return 400 for invalid email', async () => {
      const res = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'invalid-email',
          password: 'Test1234!'
        });

      expect(res.status).toBe(400);
    });
  });
});
```

### Frontend Testing (React Testing Library + Jest)

#### Test File Structure
```
frontend/src/
├── components/
│   └── Dashboard.tsx
└── __tests__/
    └── Dashboard.test.tsx
```

#### Example Test
```typescript
// frontend/src/__tests__/Dashboard.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import Dashboard from '../components/Dashboard';

describe('Dashboard Component', () => {
  it('renders dashboard title', () => {
    render(<Dashboard />);
    expect(screen.getByText(/Dashboard/i)).toBeInTheDocument();
  });

  it('handles button click', () => {
    const handleClick = jest.fn();
    render(<Dashboard onAction={handleClick} />);

    fireEvent.click(screen.getByRole('button', { name: /action/i }));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### Testing Best Practices

#### What to Test
1. **Backend:**
   - API endpoint responses (status codes, data structure)
   - Authentication and authorization
   - Input validation
   - Error handling
   - Database operations (use test database)
   - Business logic in services

2. **Frontend:**
   - Component rendering
   - User interactions (clicks, form submissions)
   - State changes
   - API integration (mock axios)
   - Conditional rendering
   - Error states

#### What NOT to Test
- External library functionality (React, Express, etc.)
- Exact styling/CSS (fragile and low value)
- Implementation details (test behavior, not internals)

#### Mocking

##### Backend - Mock Database
```javascript
jest.mock('../database/connection.js', () => ({
  query: jest.fn()
}));

import db from '../database/connection.js';

db.query.mockResolvedValue({ rows: [{ id: '1', name: 'Test' }] });
```

##### Frontend - Mock API
```typescript
jest.mock('../services/api', () => ({
  authService: {
    login: jest.fn()
  }
}));

import { authService } from '../services/api';

(authService.login as jest.Mock).mockResolvedValue({
  data: { token: 'fake-token' }
});
```

### Running Tests

```bash
# Backend
cd backend
npm test                    # Run all tests
npm test -- --watch        # Watch mode
npm test -- auth.test.js   # Specific file
npm test -- --coverage     # Coverage report

# Frontend
cd frontend
npm test                    # Interactive watch mode
npm test -- --coverage     # Coverage report
npm test -- --watchAll=false  # Run once
```

### Test Coverage Goals
- **Minimum:** 70% coverage for critical paths
- **Target:** 80%+ coverage
- **Focus areas:**
  - Authentication logic
  - Data processing
  - Authorization checks
  - Business logic in services

---

## Important Context for AI Assistants

### Project Characteristics

#### Monorepo Structure
This is a **full-stack monorepo** with separate frontend and backend directories. When making changes:
- Always consider both frontend and backend impacts
- Database changes require migration updates
- API changes require updating both backend routes and frontend API service
- Type changes should be reflected in TypeScript definitions

#### Large Component Files
Several components exceed 15,000 lines:
- These are likely generated or contain extensive configuration
- **Prefer targeted edits** over full file rewrites
- Use `Edit` tool with specific `old_string` matches
- Read relevant sections before editing (use `offset` and `limit` parameters)
- Consider breaking down into smaller components if refactoring

#### State Management
- **Backend:** Stateless (JWT-based authentication)
- **Frontend:** Context API + React Query
  - `AuthContext` - Authentication state (global)
  - `DashboardContext` - Dashboard state (global, 9,907 lines)
  - `ThemeContext` - UI theme (global)
  - React Query - Server state caching and synchronization

#### Database
- **Type:** PostgreSQL with UUID primary keys
- **Migrations:** Run via `npm run migrate` in backend
- **Schema changes:** Update `backend/src/database/migrations.js`
- **Model pattern:** Static methods for database operations

### Common Pitfalls to Avoid

#### 1. Module System Mismatch
- Backend uses ES Modules (`"type": "module"` in package.json)
- Always use `import`/`export`, never `require`/`module.exports`
- Include `.js` extensions in backend imports: `import x from './file.js'`

```javascript
// CORRECT ✅
import express from 'express';
import { myFunction } from './utils.js';

// WRONG ❌
const express = require('express');
```

#### 2. Database Column Naming
- Database uses `snake_case` (e.g., `first_name`, `created_at`)
- JavaScript uses `camelCase` (e.g., `firstName`, `createdAt`)
- **Transform between conventions** when reading/writing database

```javascript
// Reading from database
const user = result.rows[0];
const userData = {
  id: user.id,
  firstName: user.first_name,  // Transform snake_case to camelCase
  lastName: user.last_name,
  createdAt: user.created_at
};

// Writing to database
const query = 'INSERT INTO users (first_name, last_name) VALUES ($1, $2)';
await db.query(query, [userData.firstName, userData.lastName]);
```

#### 3. Authentication Flow
- Frontend stores JWT in `localStorage.getItem('token')`
- Axios interceptor adds token to requests automatically
- Backend middleware extracts token from `Authorization: Bearer <token>`
- 401 responses redirect to `/login`

#### 4. CORS Issues
- Backend CORS origin is configured via `FRONTEND_URL` env var
- Default: `http://localhost:3000`
- In production, update to actual frontend domain

#### 5. File Upload Path
- Uploaded files stored in `UPLOAD_PATH` (default: `./uploads`)
- Ensure directory exists and has write permissions
- File paths stored in database for retrieval

### When Making Changes

#### API Endpoint Changes
1. Update backend route/controller
2. Update frontend API service (`frontend/src/services/api.ts`)
3. Update TypeScript types if needed (`frontend/src/types/index.ts`)
4. Test both frontend and backend
5. Update this documentation if adding new patterns

#### Database Schema Changes
1. Update `backend/src/database/migrations.js`
2. Run `npm run migrate` to apply changes
3. Update relevant model files
4. Update frontend TypeScript types
5. Update seed data if needed (`backend/src/database/seed.js`)

#### Component Changes
1. Read the component first to understand structure
2. For large files (>1000 lines), use targeted edits
3. Maintain TypeScript type safety
4. Keep TailwindCSS styling patterns consistent
5. Test responsive design (mobile, tablet, desktop)

#### Adding Dependencies
```bash
# Backend
cd backend
npm install <package-name>

# Frontend
cd frontend
npm install <package-name>
```

### Performance Considerations

#### Backend
- Use database indexes for frequently queried columns
- Implement pagination for large datasets
- Use data caching (`data_cache` table) for expensive queries
- Enable compression middleware (already configured)

#### Frontend
- Lazy load routes with React.lazy() (not currently implemented)
- Optimize large chart components
- Use React Query caching effectively
- Implement virtualization for long lists (react-window/react-virtual)
- Optimize bundle size with code splitting

### Debugging Tips

#### Backend Debugging
```javascript
// Add logging
console.log('Data:', data);

// Use Morgan for HTTP logging (already configured)
// Logs appear in terminal: "GET /api/dashboards 200 45ms"

// Database query debugging
const result = await db.query(query, params);
console.log('Query result:', result.rows);
```

#### Frontend Debugging
```typescript
// React DevTools - Inspect component state and props
// Redux DevTools - Not used (using Context API)

// Console logging
console.log('State:', state);

// React Query DevTools (can be added)
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
```

#### Common Error Messages
- **"Cannot find module"** - Check import path and file extension (.js for backend)
- **"CORS error"** - Check FRONTEND_URL in backend .env
- **"401 Unauthorized"** - Token missing or expired, check Authorization header
- **"relation does not exist"** - Database table not created, run migrations
- **"Cannot read property of undefined"** - Null/undefined check missing
- **"JWT malformed"** - Invalid token format, check localStorage

---

## Areas Requiring Special Attention

### Critical Files (Do Not Break!)

#### 1. `/backend/src/server.js`
- **Why Critical:** Main application entry point, if broken, entire backend fails
- **Common Changes:** Adding routes, middleware
- **Caution:** Middleware order matters, error handler must be last

#### 2. `/backend/src/database/connection.js`
- **Why Critical:** Database connectivity for entire application
- **Common Changes:** Pool configuration
- **Caution:** Connection pool leaks can crash the application

#### 3. `/backend/src/middleware/auth.js`
- **Why Critical:** Security boundary for all protected routes
- **Common Changes:** Adding authorization rules
- **Caution:** Breaking this breaks authentication for entire app

#### 4. `/frontend/src/services/api.ts`
- **Why Critical:** All API communication goes through this
- **Common Changes:** Adding new service methods
- **Caution:** Axios interceptor changes affect all requests

#### 5. `/frontend/src/contexts/AuthContext.tsx`
- **Why Critical:** Authentication state for entire frontend
- **Common Changes:** Adding user data fields
- **Caution:** Breaking this logs out all users

### Sensitive Operations

#### 1. Database Migrations
- **Never delete data** without explicit user confirmation
- **Test migrations** on a development database first
- **Backup production data** before running migrations
- **Write rollback scripts** for destructive changes

#### 2. Password Changes
- **Always require current password** for changes
- **Hash before storage** (never store plaintext)
- **Invalidate sessions** after password change (not currently implemented)

#### 3. User Deletion
- **Cascade deletes** are configured (ON DELETE CASCADE)
- **Warning:** Deleting user deletes all their dashboards, data sources, charts
- **Consider:** Soft delete (is_active flag) instead of hard delete

#### 4. File Uploads
- **Validate file type** and size
- **Prevent path traversal** attacks (../../../etc/passwd)
- **Clean up orphaned files** when data sources are deleted

### Known Limitations & TODOs

#### Backend
1. **No email verification** - Accounts active immediately after registration
2. **No rate limiting per user** - Only per IP address
3. **No file malware scanning** - Uploaded files not scanned
4. **No query result pagination** - Large datasets load all rows
5. **No WebSocket implementation** - Real-time features use polling (inefficient)
6. **No database connection pooling limits** - Could exhaust connections
7. **No request body size limit** - Could be exploited for DoS
8. **No API versioning** - Breaking changes affect all clients

#### Frontend
1. **No offline support** - Requires network connection
2. **No service worker** - No PWA capabilities
3. **No code splitting** - Large bundle size
4. **No internationalization (i18n)** - English only
5. **No accessibility audit** - WCAG compliance unknown
6. **No error boundaries** - Crashes may break entire app
7. **Large component files** - Should be broken down
8. **No loading skeletons** - Uses generic loading states

#### Security
1. **No CSRF protection** - Vulnerable to cross-site request forgery
2. **No account lockout** - Brute force attacks possible
3. **No 2FA support** - Single authentication factor
4. **No password complexity rules** - Weak passwords allowed
5. **No session management** - Tokens valid until expiration (no revocation)
6. **No audit logging** - Security events not tracked
7. **No input sanitization library** - Potential XSS vulnerabilities

#### Database
1. **No data encryption at rest** - Sensitive data stored in plaintext
2. **No query performance monitoring** - Slow queries unknown
3. **No automated backups** - Manual backup required
4. **No connection retry logic** - Database outage breaks app
5. **No read replicas** - All queries hit primary database

### Scalability Considerations

#### Current Limitations
- **Single server architecture** - No horizontal scaling
- **No caching layer** (Redis) - Database hit for every request
- **No CDN** - Static assets served from origin
- **No load balancing** - Single point of failure
- **File storage on disk** - Not suitable for multi-server deployment

#### Recommended Improvements for Scale
1. **Implement Redis** for session and data caching
2. **Use object storage** (S3) for file uploads
3. **Add read replicas** for database
4. **Implement horizontal scaling** with load balancer
5. **Add CDN** for static assets
6. **Implement message queue** (RabbitMQ/Redis) for async tasks
7. **Add application monitoring** (New Relic/DataDog)
8. **Implement circuit breakers** for external services

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-11-14 | Initial CLAUDE.md creation |

---

## Contributing Guidelines

When contributing to this codebase:

1. **Follow existing patterns** - Consistency is key
2. **Update this document** - Keep CLAUDE.md current with changes
3. **Write tests** - Test coverage for new features
4. **Document complex logic** - Add comments and JSDoc
5. **Security first** - Consider security implications
6. **Type safety** - Maintain TypeScript types
7. **Mobile responsive** - Test on multiple screen sizes
8. **Error handling** - Always handle errors gracefully
9. **Accessibility** - Follow WCAG guidelines
10. **Performance** - Consider impact on load times

---

## Questions & Support

### Documentation
- **README.md** - Project overview and getting started
- **CLAUDE.md** - This file (detailed codebase guide)
- **Code comments** - Inline documentation

### Common Questions

**Q: How do I add a new user role?**
A: Update the role column definition in migrations.js, update auth middleware authorization logic, and update frontend TypeScript types.

**Q: How do I change the JWT expiration time?**
A: Update the `JWT_EXPIRE` environment variable in backend .env (e.g., "7d", "24h", "30d")

**Q: How do I add a new chart type?**
A: Create component in frontend/src/components/Charts/, export from index.ts, update type definitions, add to DashboardBuilder chart type selector, and update backend chart type validation if needed.

**Q: How do I enable HTTPS?**
A: In production, use a reverse proxy (nginx/Apache) with SSL certificates, or deploy to a platform with built-in SSL (Heroku, Vercel, etc.)

**Q: How do I deploy this application?**
A: Backend can deploy to any Node.js hosting (Heroku, DigitalOcean, AWS). Frontend build output (npm run build) can deploy to static hosting (Netlify, Vercel, S3+CloudFront). Ensure environment variables are configured correctly.

---

**End of CLAUDE.md**
