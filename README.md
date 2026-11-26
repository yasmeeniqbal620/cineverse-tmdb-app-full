# 🎬 CineVerse – Movie & TV Streaming Web Application

CineVerse is a modern and responsive movie and TV show discovery web application built with **React.js, Vite, and TMDB API**. It allows users to explore trending movies, popular TV shows, search for titles, view detailed information, and save their favorite content.

## ✨ Features

- 🏠 Home page with trending and popular content
- 🎥 Explore popular and top-rated movies
- 📺 Discover popular TV shows
- 🔍 Search movies and TV shows
- 📖 View movie and TV show details
- ⭐ Display ratings and descriptions
- 🎭 Explore cast information
- ▶️ Access trailer links
- ❤️ Add titles to favorites
- 📚 Create a personal watchlist
- 💾 Save favorites and watchlist using Local Storage
- 📱 Fully responsive design
- 🌙 Modern dark-themed user interface

## 🛠️ Technologies Used

- React.js
- Vite
- JavaScript
- CSS3
- TMDB API
- React Router
- Lucide React Icons
- Local Storage

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

bash
git clone YOUR_GITHUB_REPOSITORY_URL

### 2. Open the Project Folder

bash
cd cineverse-tmdb-app

### 3. Install Dependencies

bash
npm install

### 4. Configure TMDB API

Create a .env file in the root directory of the project.

Add your TMDB Read Access Token:

env
VITE_TMDB_TOKEN=YOUR_TMDB_READ_ACCESS_TOKEN

**Important:** Replace the placeholder with your actual TMDB API Read Access Token. Never upload your private API token to GitHub.

### 5. Start the Development Server

bash
npm run dev

Open the local URL provided by Vite in your browser.

## 🔑 API Used

This project uses the **TMDB (The Movie Database) API** to retrieve movie and television show information.

Website: https://www.themoviedb.org/

API Documentation: https://developer.themoviedb.org/

## 📁 Project Structure

cineverse-tmdb-app/
│
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
└── README.md

## 🎯 Project Purpose

CineVerse was developed as a web development learning and portfolio project to practice React.js, API integration, responsive web design, component-based architecture, and state management.

## 👩‍💻 Developer

**Developed by:** Yasmeen Iqbal

**Role:** Front-End Web Developer

## 📜 Disclaimer

This product uses the TMDB API but is not endorsed or certified by TMDB.

Movie and TV show data and images are provided by TMDB.
