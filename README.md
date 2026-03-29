# ENCRYPTILLE SCHOOL SYSTEM

A comprehensive, production-ready, multi-tenant School Management System designed for educational institutions in Cameroon (Primary, Secondary, General/Technical, University, Bilingual).

## 🚀 Features

### Core Modules
- **Student Management**: Full lifecycle from enrollment to graduation
- **Teacher Management**: Employee records, assignments, and scheduling
- **Academics**: Marks entry, grading, report cards, transcripts
- **Finance**: Fee structures, payments, mobile money integration
- **Attendance**: Daily tracking with SMS notifications
- **Library**: Book catalog, borrow/return tracking
- **Inventory**: Asset management and maintenance
- **Timetable**: Auto-generation with conflict detection
- **Announcements**: School-wide communication
- **Reports**: Comprehensive analytics and exports

### Security Features
- JWT-based authentication with refresh tokens
- OTP verification (deleted immediately after use)
- Two-factor authentication (2FA) for admins
- Role-based access control (6 user roles)
- Rate limiting and brute force protection
- Data encryption at rest

### Technical Stack

#### Frontend
- React 18+ with TypeScript
- Vite build tool
- Tailwind CSS
- shadcn/ui components
- Zustand state management
- React Query for data fetching
- React Router v6

#### Backend
- Node.js with Express
- Prisma ORM
- MySQL database
- JWT authentication
- Socket.io for real-time features
- Winston logging

## 📁 Project Structure

```
/mnt/okcomputer/output/
├── app/                    # React Frontend
│   ├── src/
│   │   ├── components/     # UI Components
│   │   ├── pages/          # Page Components
│   │   ├── services/       # API Services
│   │   ├── store/          # State Management
│   │   ├── types/          # TypeScript Types
│   │   └── utils/          # Utilities
│   └── dist/               # Build Output
├── backend/                # Node.js Backend
│   ├── src/
│   │   ├── controllers/    # Route Controllers
│   │   ├── middleware/     # Express Middleware
│   │   ├── routes/         # API Routes
│   │   └── utils/          # Utilities
│   └── prisma/
│       └── schema.prisma   # Database Schema
└── ENCRYPTILLE_USER_GUIDE.md
```

## 🛠️ Installation

### Prerequisites
- Node.js 18+
- MySQL 8+
- npm or yarn

### Frontend Setup
```bash
cd app
npm install
npm run build
```

### Backend Setup
```bash
cd backend
npm install
npx prisma generate
npx prisma migrate dev
npm run build
```

### Environment Variables

#### Frontend (.env)
```
VITE_API_URL=http://localhost:5000/api
```

#### Backend (.env)
```
DATABASE_URL="mysql://user:password@localhost:3306/encryptille"
JWT_ACCESS_SECRET="your-secret-key"
JWT_REFRESH_SECRET="your-refresh-secret"
EMAIL_HOST="smtp.gmail.com"
EMAIL_USER="your-email@gmail.com"
EMAIL_PASSWORD="your-app-password"
```

## 🚀 Deployment

### Render Deployment

1. **Create Web Service for Backend**
   - Connect GitHub repository
   - Set build command: `npm install && npx prisma generate`
   - Set start command: `npm start`
   - Add environment variables

2. **Create Static Site for Frontend**
   - Connect GitHub repository
   - Set build command: `npm install && npm run build`
   - Set publish directory: `dist`
   - Add environment variables

3. **Database**
   - Create MySQL database on Render
   - Update DATABASE_URL
   - Run migrations

### Docker Deployment

```bash
# Build images
docker-compose build

# Run containers
docker-compose up -d
```

## 👥 User Roles

| Role | Permissions |
|------|-------------|
| Super Admin | Full system access |
| School Admin | Full school access |
| Teacher | Academics and attendance |
| Accountant | Finance management |
| Student | Self-service portal |
| Parent | Child monitoring |

## 🔐 Default Credentials

**Admin Account:**
- Email: `admin@encryptille.com`
- Password: `Admin@123456`
- School Code: `DEMO-SCH-001`

## 📚 API Documentation

API documentation is available at `/api-docs` when running the backend.

### Authentication Endpoints
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/verify-otp` - OTP verification
- `POST /api/auth/refresh-token` - Token refresh
- `POST /api/auth/logout` - User logout

### Resource Endpoints
- `/api/students` - Student management
- `/api/teachers` - Teacher management
- `/api/classes` - Class management
- `/api/subjects` - Subject management
- `/api/marks` - Marks management
- `/api/fees` - Fee structures
- `/api/payments` - Payment processing
- `/api/attendance` - Attendance tracking
- `/api/library` - Library management
- `/api/inventory` - Inventory management
- `/api/timetable` - Timetable management
- `/api/announcements` - Announcements
- `/api/reports` - Reports generation

## 🧪 Testing

```bash
# Run backend tests
cd backend
npm test

# Run frontend tests
cd app
npm test
```

## 📄 License

This project is proprietary software. All rights reserved.

## 🤝 Support

- **Email**: support@encryptille.com
- **Documentation**: See ENCRYPTILLE_USER_GUIDE.md

---

**Version**: 1.0.0
**Built with**: React, Node.js, MySQL, Prisma, Tailwind CSS