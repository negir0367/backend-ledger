# Backend Ledger

A Node.js backend application with Express, MongoDB, and authentication.

## Setup Instructions

### 1. Install Dependencies
```bash
npm install
```

### 2. Environment Configuration
Copy the example environment file and configure your settings:
```bash
cp .env.example .env
```

Update the `.env` file with your actual configuration:
- `MONGO_URI`: Your MongoDB connection string
- `JWT_SECRET`: A secure secret key for JWT tokens
- Email settings for nodemailer (if using email features)

### 3. Database Setup
Make sure MongoDB is running on your system or update the `MONGO_URI` to point to your MongoDB instance.

### 4. Start the Application
```bash
# Development mode with nodemon
npm run dev

# Production mode
npm start
```

The server will run on port 3000 by default.

## Security Status
✅ All npm vulnerabilities have been resolved.

## Project Structure
- `src/app.js` - Main Express application
- `src/config/db.js` - Database connection configuration
- `src/controllers/` - Route controllers
- `src/models/` - Mongoose models
- `src/routes/` - API routes
- `src/middleware/` - Custom middleware
- `src/services/` - Business logic services
