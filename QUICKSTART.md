# Quick Start Guide

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

## Setup Steps

### 1. Install Dependencies
```bash
npm install
```

### 2. Create .env File
Create a `.env` file in the root directory with:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/portfolio_db
JWT_SECRET=change_this_to_a_random_secret_string
NODE_ENV=development
```

### 3. Start MongoDB
Make sure MongoDB is running. If using MongoDB Atlas, update the `MONGODB_URI` in `.env`.

### 4. Run the Application
```bash
npm start
```

Or for development with auto-reload:
```bash
npm run dev
```

### 5. Access the Application
Open your browser and go to: `http://localhost:3000`

## First Steps

1. **Register** a new account at `/register`
2. **Login** at `/login`
3. **Access Dashboard** at `/dashboard` (requires login)
4. **Fill in your portfolio**:
   - Add About information
   - Add Skills
   - Add Projects
   - Add Contact information
5. **View your portfolio** at `/user/yourusername`

## Default Routes

- `/` - Home page
- `/register` - Registration page
- `/login` - Login page
- `/dashboard` - User dashboard (protected)
- `/user/:username` - Public portfolio page

## API Endpoints

All API endpoints are prefixed with `/api`:
- `/api/auth/*` - Authentication endpoints
- `/api/portfolio/*` - Portfolio management endpoints

## Notes

- The `uploads/` directory will be created automatically
- JWT tokens expire after 7 days
- Maximum image file size: 5MB
- Supported image formats: JPEG, JPG, PNG, GIF, WEBP

