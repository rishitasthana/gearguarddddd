# 🔧 GearGuard - Enterprise Maintenance Management System

A full-stack enterprise-grade Maintenance Management System built with React, Node.js, and PostgreSQL. Manage equipment, maintenance teams, and service requests with an Odoo-style professional interface.

![GearGuard Banner](https://img.shields.io/badge/GearGuard-Maintenance%20Tracker-0c85f4?style=for-the-badge)

## ✨ Features

### 📦 Equipment Management
- Track all equipment/assets with detailed information
- Serial number, department, location, warranty tracking
- Assign equipment to maintenance teams
- Smart button showing open maintenance requests
- Filter by department, team, or status

### 👥 Maintenance Teams
- Create specialized teams (Mechanics, Electricians, IT Support)
- Assign technicians to teams
- Track equipment and requests per team
- Role-based access control

### 📋 Maintenance Requests
- **Corrective (Breakdown)**: Any user can report equipment issues
- **Preventive (Scheduled)**: Managers can schedule routine maintenance
- Full workflow: New → In Progress → Repaired/Scrap
- Priority levels (Low, Medium, High, Critical)
- Overdue tracking

### 🎯 Kanban Board
- Drag-and-drop interface
- Visual status columns
- Technician avatars
- Overdue indicators (red badges)
- Real-time stage updates

### 📅 Calendar View
- FullCalendar integration
- Preventive maintenance scheduling
- Click date to create new request
- Event details on click

### 🔐 Role-Based Access
- **User**: Create corrective requests
- **Technician**: Self-assign and work on requests
- **Manager**: Full access, schedule preventive, assign technicians

## 🛠️ Tech Stack

### Frontend
- **React 18** with Vite
- **Tailwind CSS** for styling
- **React Router** for navigation
- **@dnd-kit** for Kanban drag-and-drop
- **FullCalendar** for scheduling
- **Axios** for API calls
- **React Hot Toast** for notifications
- **Lucide React** for icons

### Backend
- **Node.js** with Express
- **Prisma ORM** for database
- **PostgreSQL** database
- **JWT** authentication
- **bcryptjs** for password hashing

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- PostgreSQL 14+
- npm or yarn

### 1. Clone and Install

```bash
# Clone the repository
cd gearguard

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 2. Database Setup

```bash
# Navigate to backend
cd backend

# Create .env file from example
copy .env.example .env    # Windows
# cp .env.example .env    # Mac/Linux

# Edit .env with your PostgreSQL credentials
# DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/gearguard?schema=public"
```

**Create the database:**
```sql
-- In PostgreSQL/psql
CREATE DATABASE gearguard;
```

### 3. Run Migrations and Seed

```bash
# In backend folder
npx prisma generate
npx prisma migrate dev --name init
node prisma/seed.js
```

### 4. Start the Servers

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

### 5. Access the Application

Open [http://localhost:5173](http://localhost:5173) in your browser.

## 🔑 Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Manager | manager@gearguard.com | password123 |
| Technician | mike@gearguard.com | password123 |
| User | user@gearguard.com | password123 |

## 📁 Project Structure

```
gearguard/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma      # Database schema
│   │   └── seed.js            # Sample data
│   ├── src/
│   │   ├── controllers/       # Request handlers
│   │   ├── middleware/        # Auth middleware
│   │   ├── routes/            # API routes
│   │   └── index.js           # Express server
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/               # API services
│   │   ├── components/        # React components
│   │   ├── context/           # Auth context
│   │   ├── pages/             # Page components
│   │   ├── App.jsx            # Main app
│   │   └── main.jsx           # Entry point
│   ├── tailwind.config.js
│   └── package.json
│
└── README.md
```

## 🔄 Business Logic

### Corrective Maintenance Flow
1. User creates request (breakdown report)
2. Equipment's maintenance team is auto-assigned
3. Stage starts as **NEW**
4. Technician assigns themselves → **IN_PROGRESS**
5. Technician logs duration and notes → **REPAIRED**

### Preventive Maintenance Flow
1. Manager creates request with scheduled date
2. Request appears in Calendar View
3. Technician sees assigned work
4. Technician completes → **REPAIRED**

### Scrap Logic
- Moving request to **SCRAP** marks equipment as `isScrapped = true`
- Scrapped equipment cannot have new maintenance requests
- System logs the scrap action

## 📊 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user

### Equipment
- `GET /api/equipment` - List equipment
- `POST /api/equipment` - Create equipment (Manager)
- `GET /api/equipment/:id` - Get equipment details
- `PUT /api/equipment/:id` - Update equipment (Manager)
- `DELETE /api/equipment/:id` - Delete equipment (Manager)

### Teams
- `GET /api/teams` - List teams
- `POST /api/teams` - Create team (Manager)
- `POST /api/teams/:id/members` - Add member (Manager)

### Requests
- `GET /api/requests` - List requests
- `GET /api/requests/kanban` - Kanban grouped data
- `GET /api/requests/calendar` - Calendar events
- `POST /api/requests` - Create request
- `PATCH /api/requests/:id/stage` - Update stage
- `PATCH /api/requests/:id/assign` - Assign technician
- `PATCH /api/requests/:id/complete` - Complete request

## 🎨 UI Features

- **Responsive Design**: Works on desktop and mobile
- **Modern Aesthetics**: Gradient accents, shadows, animations
- **Dark-mode Ready**: CSS variables for easy theming
- **Accessible**: Proper labels, focus states, ARIA

## 📝 License

MIT License - feel free to use for your projects!

---

Built with ❤️ for enterprise maintenance management
