# Secure Web Application with Authentication Project

## Overview

This project is a comprehensive Express-based web application with user authentication, authorization, password encryption, and MongoDB integration. It includes security best practices like password hashing with bcryptjs and data sanitization.

## Project Structure

```
src/
├── app.mjs          - Main Express application and routing
├── auth.mjs         - User authentication logic
├── db.mjs           - MongoDB database setup and models
├── config.mjs       - Application configuration
└── env.example      - Example environment variables

public/              - Static files, CSS, and frontend assets
views/               - HTML/Handlebars templates
```

## Features

- **User Authentication**: Secure login and registration system
- **Password Encryption**: bcryptjs for secure password hashing
- **Authorization**: Role-based access control
- **MongoDB Integration**: Persistent data storage
- **Session Management**: Express sessions for user state
- **Data Sanitization**: mongo-sanitize to prevent injection attacks
- **URL Slugs**: Automatic slug generation for URLs using mongoose-slug-plugin

## Installation

1. Clone the repository or navigate to the project directory
2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
cp src/env.example .env
```

Edit `.env` with your settings:
```env
DATABASE_URL=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
PORT=3000
MONGODB_URI=your_mongodb_uri
```

## Running the Project

### Start the Server
```bash
node src/app.mjs
```

The application will start on the port specified in your `.env` file (default: 3000).

### Access the Application
Open your browser and navigate to:
```
http://localhost:3000
```

## Dependencies

- **express** (^5.1.0): Web server framework
- **express-session** (^1.18.2): Session management
- **hbs** (^4.2.0): Handlebars templating engine
- **mongoose** (^8.19.2): MongoDB object modeling
- **bcryptjs** (^3.0.2): Password hashing and comparison
- **mongo-sanitize** (^1.1.0): Protection against NoSQL injection
- **mongoose-slug-plugin** (^2.1.0): Automatic URL slug generation
- **mongosh** (^2.5.8): MongoDB shell
- **dotenv** (^17.2.3): Environment variable management

## Security Features

- **Password Hashing**: All passwords are hashed using bcryptjs before storage
- **Input Sanitization**: User inputs are sanitized to prevent injection attacks
- **Session Security**: Secure session management with express-session
- **Environment Variables**: Sensitive configuration stored in .env

## Database Models

Models include user information with authentication credentials, session data, and application-specific entities.

## License

ISC
