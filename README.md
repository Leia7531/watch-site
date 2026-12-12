# Watch Site

A web-based movie and TV show browsing and tracking application built with React and Node.js.

## Overview

Watch Site is a full-stack web application that allows users to explore movies and TV shows, manage their personal watchlists, and keep track of the content they are currently watching or have already watched.

The application also includes authentication features and an administration interface for managing movies and TV shows.

## Features

- Browse movies and TV shows.
- View detailed information about movies and series.
- User registration and login.
- Secure password hashing.
- Add and remove movies and TV shows from personal watchlists.
- Organize content into current and watched lists.
- Browse content by categories.
- Admin panel for adding, editing, and deleting movies and TV shows.
- Upload and display movie and TV show images.

## Technologies Used

### Frontend

- React.js
- JavaScript
- Material UI (MUI)
- React Router
- React Icons
- React Slick

### Backend

- Node.js
- Express.js
- MySQL
- Multer
- bcrypt
- CORS

## Project Structure

```text
watch-site/
├── public/
├── src/
│   ├── assets/
│   ├── auth/
│   ├── c/
│   ├── data/
│   ├── pages/
│   └── styles/
├── server/
│   ├── config/
│   ├── images/
│   ├── routes/
│   ├── server.js
│   └── package.json
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MySQL

### Frontend Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Leia7531/watch-site.git
   ```

2. Navigate to the project directory:

   ```bash
   cd watch-site
   ```

3. Install frontend dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

The frontend will be available at `http://localhost:3000`.

### Backend Setup

1. Open a second terminal.

2. Navigate to the server directory:

   ```bash
   cd server
   ```

3. Install backend dependencies:

   ```bash
   npm install
   ```

4. Configure your MySQL database connection in `server/config/db.js`.

5. Create the required database and tables before starting the backend.

6. Start the backend:

   ```bash
   npm start
   ```

The backend runs on port `5000`.

### Database

The application uses MySQL to store user accounts, movies, TV shows, categories, and watchlist information.

The database name is `watch_movietv_tracker`.

**Note:** The SQL database schema is not included in this repository. The required database and tables must be created separately before running the application.
Note: The SQL database schema is not included in this repository. The required database and tables must be created separately before running the application.
