# Multi-User Portfolio Website

A complete full-stack multi-user portfolio website built with Node.js, Express.js, MongoDB, and vanilla JavaScript.

## Features

- **Multi-User System**: Users can sign up, log in, and manage their own portfolio
- **Authentication**: JWT-based authentication with bcrypt password hashing
- **Portfolio Management**: 
  - About section with profile image
  - Skills with proficiency levels
  - Projects with images, tech stack, GitHub and demo links
  - Contact information
- **Public Portfolio Pages**: Each user gets a unique URL (`/user/:username`)
- **Image Upload**: Multer integration for project images and profile pictures
- **Responsive Design**: Beautiful, modern UI that works on all devices
- **Protected Routes**: Dashboard routes are protected with authentication middleware

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens), bcryptjs
- **File Upload**: Multer
- **Frontend**: HTML, CSS, Vanilla JavaScript
- **Templating**: EJS

## Project Structure

```
├── config/
│   ├── database.js          # MongoDB connection
│   └── multer.js            # File upload configuration
├── controllers/
│   ├── authController.js    # Authentication logic
│   └── portfolioController.js # Portfolio CRUD operations
├── middleware/
│   └── auth.js              # JWT authentication middleware
├── models/
│   ├── User.js              # User model
│   ├── About.js             # About section model
│   ├── Skill.js             # Skill model
│   ├── Project.js           # Project model
│   └── Contact.js           # Contact model
├── routes/
│   ├── auth.js              # Authentication routes
│   └── portfolio.js         # Portfolio routes
├── views/
│   ├── partials/
│   │   ├── header.ejs       # Header partial
│   │   └── footer.ejs       # Footer partial
│   ├── index.ejs            # Home page
│   ├── login.ejs            # Login page
│   ├── register.ejs         # Registration page
│   ├── dashboard.ejs        # Dashboard page
│   └── portfolio.ejs        # Public portfolio page
├── public/
│   ├── css/
│   │   └── style.css        # Main stylesheet
│   └── js/
│       ├── main.js          # Common JavaScript
│       └── dashboard.js     # Dashboard functionality
├── uploads/                 # Uploaded images (created automatically)
├── server.js                # Main server file
├── package.json             # Dependencies
└── README.md                # This file
```

## Installation

1. **Clone or download the project**

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/portfolio_db
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   NODE_ENV=development
   ```
   
   **Important**: Change `JWT_SECRET` to a random, secure string in production!

4. **Start MongoDB**
   
   Make sure MongoDB is running on your system. If you don't have MongoDB installed:
   - Download from [mongodb.com](https://www.mongodb.com/try/download/community)
   - Or use MongoDB Atlas (cloud) and update `MONGODB_URI` in `.env`

5. **Run the application**
   ```bash
   npm start
   ```
   
   For development with auto-reload:
   ```bash
   npm run dev
   ```

6. **Access the application**
   
   Open your browser and navigate to:
   - Home: `http://localhost:3000`
   - Register: `http://localhost:3000/register`
   - Login: `http://localhost:3000/login`
   - Dashboard: `http://localhost:3000/dashboard` (requires login)

## Usage

### For Users

1. **Register**: Create a new account with username, email, and password
2. **Login**: Access your dashboard
3. **Manage Portfolio**:
   - **About**: Add your name, title, bio, location, website, and profile image
   - **Skills**: Add skills with proficiency levels (0-100%)
   - **Projects**: Add projects with title, description, tech stack, links, and images
   - **Contact**: Add your contact information and social media links
4. **Share**: Your portfolio is available at `/user/:username`

### API Endpoints

#### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user

#### Portfolio (Protected)
- `GET /api/portfolio/my-portfolio` - Get user's portfolio data
- `PUT /api/portfolio/about` - Update about section
- `POST /api/portfolio/skills` - Create skill
- `PUT /api/portfolio/skills/:id` - Update skill
- `DELETE /api/portfolio/skills/:id` - Delete skill
- `POST /api/portfolio/projects` - Create project
- `PUT /api/portfolio/projects/:id` - Update project
- `DELETE /api/portfolio/projects/:id` - Delete project
- `DELETE /api/portfolio/projects/:id/images/:imageIndex` - Delete project image
- `PUT /api/portfolio/contact` - Update contact information

#### Portfolio (Public)
- `GET /api/portfolio/user/:username` - Get public portfolio by username

## Features in Detail

### Authentication
- Passwords are hashed using bcryptjs
- JWT tokens stored in HTTP-only cookies
- Protected routes require valid authentication
- Session expires after 7 days

### Image Upload
- Profile images for about section
- Multiple images per project (up to 5)
- Images stored in `/uploads` directory
- Supported formats: JPEG, JPG, PNG, GIF, WEBP
- Maximum file size: 5MB

### Portfolio Features
- **About Section**: Personal information and bio
- **Skills**: Display with proficiency bars
- **Projects**: Showcase with images, descriptions, and links
- **Contact**: Social media and contact links
- **Responsive**: Works on desktop, tablet, and mobile

## Security Features

- Password hashing with bcrypt
- JWT token authentication
- HTTP-only cookies for token storage
- Input validation with express-validator
- Protected API routes
- File upload validation (type and size)

## Development

### Adding New Features

1. **New Model**: Create in `models/` directory
2. **New Route**: Add to `routes/` directory
3. **New Controller**: Add logic in `controllers/` directory
4. **New View**: Create EJS template in `views/` directory

### Code Structure

- **Models**: Mongoose schemas for database
- **Controllers**: Business logic and request handling
- **Routes**: API endpoint definitions
- **Middleware**: Authentication and other middleware
- **Views**: EJS templates for frontend
- **Public**: Static assets (CSS, JS, images)

## Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running
- Check `MONGODB_URI` in `.env` file
- Verify MongoDB connection string format

### Port Already in Use
- Change `PORT` in `.env` file
- Or stop the process using port 3000

### Image Upload Issues
- Check `uploads/` directory exists and is writable
- Verify file size is under 5MB
- Ensure file format is supported (JPEG, PNG, GIF, WEBP)

### Authentication Issues
- Clear browser cookies
- Check JWT_SECRET is set in `.env`
- Verify token expiration (7 days default)

## License

This project is open source and available for personal and commercial use.

## Support

For issues or questions, please check the code comments or create an issue in the repository.

