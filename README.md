# productivityApp
# 🚀 Gamified Productivity Tracker

A full-stack web application that helps users track daily tasks, measure progress, and earn rewards through gamification.

## Features

### Core Features
- ✅ User Authentication (Sign up, Login, Logout)
- ✅ Task Management (Create, Edit, Delete, Complete tasks)
- ✅ Daily Progress Tracking with percentage visualization
- ✅ Gamification System (Points, Levels, Badges)
- ✅ Streak Tracking
- ✅ Analytics Dashboard with charts

### Gamification Elements
- **Points System**: Earn points based on task priority
  - Low priority: 5 points
  - Medium priority: 10 points
  - High priority: 20 points
- **Level System**:
  - Level 1: 0-100 points
  - Level 2: 101-300 points
  - Level 3: 301+ points
- **Badges**:
  - 🐦 Early Bird: Complete all tasks before noon
  - 👑 Consistency King: Maintain a 7-day streak
  - 🏆 Task Master: Complete 50 tasks
- **Streak System**: Track consecutive days with task completion

## Tech Stack

### Backend
- **Spring Boot 3.2.0** - Java framework
- **Spring Security** - Authentication & Authorization
- **JWT** - Token-based authentication
- **Spring Data JPA** - Database access
- **MySQL** - Database
- **Maven** - Dependency management

### Frontend
- **React 18** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Chart.js** - Analytics charts
- **React Router** - Navigation
- **Axios** - HTTP client

## Project Structure

```
productivityApp/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/productivity/
│   │   │   │   ├── entity/          # Database entities
│   │   │   │   ├── repository/      # Data access layer
│   │   │   │   ├── service/         # Business logic
│   │   │   │   ├── controller/       # REST controllers
│   │   │   │   ├── dto/             # Data transfer objects
│   │   │   │   ├── security/        # JWT & Security config
│   │   │   │   └── exception/       # Exception handling
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── pom.xml
│   └── README.md
├── frontend/
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── pages/           # Page components
│   │   ├── context/         # React context (Auth)
│   │   ├── services/        # API services
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
├── API_ENDPOINTS.md         # API documentation
├── DATABASE_SCHEMA.md       # Database schema
└── README.md
```

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js 16+ and npm
- MySQL 8.0+
- Maven 3.6+

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Configure Database**
   - Update `src/main/resources/application.properties`
   - Set your MySQL username and password:
     ```properties
     spring.datasource.username=your_username
     spring.datasource.password=your_password
     ```

3. **Build and Run**
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```
   Backend will run on `http://localhost:8080`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Run Development Server**
   ```bash
   npm run dev
   ```
   Frontend will run on `http://localhost:3000`

## How Reward Calculation Works

### Points Award System
When a user completes a task:
1. Points are calculated based on task priority:
   - LOW priority → 5 points
   - MEDIUM priority → 10 points
   - HIGH priority → 20 points
2. Points are added to user's `totalPoints`
3. User level is automatically updated based on total points

### Level Calculation
```java
if (totalPoints >= 301) {
    level = 3;
} else if (totalPoints >= 101) {
    level = 2;
} else {
    level = 1;
}
```

### Badge Award Logic
Badges are checked and awarded when a task is completed:

1. **Early Bird Badge**:
   - Triggered if task is completed before 12:00 PM
   - Awarded if all tasks for the day are completed before noon

2. **Consistency King Badge**:
   - Awarded when user reaches a 7-day streak
   - Checked on each task completion

3. **Task Master Badge**:
   - Awarded when user completes 50 total tasks
   - Checked on each task completion

### Streak Calculation
- Streak increments by 1 if user completes a task on a consecutive day
- Streak resets to 1 if there's a gap (no task completed for a day)
- Tracked using `lastTaskCompletionDate` and current date comparison

## API Endpoints

See [API_ENDPOINTS.md](./API_ENDPOINTS.md) for complete API documentation.

### Key Endpoints:
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/tasks` - Get all tasks
- `POST /api/tasks` - Create task
- `POST /api/tasks/{id}/complete` - Complete task (awards points)
- `GET /api/progress/today` - Get today's progress
- `GET /api/stats` - Get user stats (points, level, streak, badges)
- `GET /api/analytics` - Get analytics data

## Database Schema

See [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) for complete database schema documentation.

## Testing

### Sample User Credentials
After registration, you can test with:
- Username: `testuser`
- Password: `password123`

### Sample Tasks
Create tasks with different priorities to test the points system:
- Low priority task → 5 points
- Medium priority task → 10 points
- High priority task → 20 points

## Features in Detail

### Daily Progress Tracking
- Automatically tracks total, completed, and pending tasks for each day
- Progress resets daily at midnight
- Displays progress as a percentage

### Analytics Dashboard
- Weekly task completion graph (Line & Bar charts)
- Monthly productivity summary
- Best performing day of the week analysis

## Development Notes

### Code Quality
- Clean layered architecture (Controller → Service → Repository)
- Proper input validation
- Global exception handling
- Meaningful variable names
- Comments for beginners

### Security
- JWT-based authentication
- Password encryption with BCrypt
- CORS configuration for frontend
- Input validation on all endpoints

## Future Enhancements
- Email notifications
- Task categories/tags
- Task templates
- Social features (leaderboards)
- Mobile app support
- Dark mode

## License
This project is open source and available for educational purposes.

## Author
Built as a full-stack productivity tracking application with gamification features.
