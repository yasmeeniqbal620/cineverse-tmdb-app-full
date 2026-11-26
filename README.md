# CineVerse

A responsive movie and TV discovery app built with React, Vite, React Router and the TMDB API.

## Run locally

1. Install Node.js (LTS).
2. Open this folder in VS Code.
3. Open the terminal in this folder (the folder containing `package.json`).
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the Local URL shown by Vite, usually `http://localhost:5173/`.

## Connect TMDB

1. Create an account at https://www.themoviedb.org/.
2. Create an API Read Access Token in your account settings.
3. In the project root, make a copy of `.env.example` and name the copy `.env`.
4. Put your token after `VITE_TMDB_TOKEN=`.
5. Stop and restart Vite (`Ctrl+C`, then `npm run dev`).

Without a token, the app displays a setup message instead of a blank screen.

This is a movie/TV discovery catalogue. It does not host or stream copyrighted films.
