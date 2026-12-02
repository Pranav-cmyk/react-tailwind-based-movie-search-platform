# Movie Discovery App

A responsive movie discovery and search web application built with **React**, **Vite**, **Tailwind CSS v4**, and **The Movie Database (TMDB) API**.

## Features

- **Discover Popular Movies**: Automatically loads trending/popular movies sorted by popularity on initial load.
- **Debounced Search**: Real-time movie search with a 500ms debounce using `react-use` (`useDebounce`) to avoid unnecessary API calls while typing.
- **Movie Cards**: Displays each movie's poster (with a fallback image when unavailable), title, TMDB rating, original language, and release year.
- **Loading & Error States**: Clean loading spinner (`Spinner`) and user-friendly error feedback during API requests.
- **Responsive Dark UI**: Styled with Tailwind CSS v4 (`@theme`, custom utilities, and Google Fonts).

## Tech Stack

- **Framework**: React 19
- **Build Tool**: Vite 8
- **Styling**: Tailwind CSS 4 (`@tailwindcss/vite`)
- **Utilities**: `react-use`
- **API**: [TMDB API v3](https://developer.themoviedb.org/docs)
- **Linting**: ESLint

## Project Structure

```text
my-first-react-app/
├── public/                 # Static assets (hero images, icons, fallback poster)
├── src/
│   ├── components/
│   │   ├── movieCard.jsx   # Movie poster, title, rating, language, and year card
│   │   ├── search.jsx      # Controlled search input component
│   │   └── spinner.jsx     # Loading spinner SVG component
│   ├── App.jsx             # Main app logic, TMDB fetching, and debounced search
│   ├── index.css           # Tailwind CSS v4 configuration and custom styles
│   └── main.jsx            # React DOM entry point
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended) and `npm`
- A free [TMDB](https://www.themoviedb.org/) account and **API Read Access Token** (v4 auth Bearer token)

### Installation

1. **Clone or open the project directory:**

   ```bash
   cd my-first-react-app
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Configure environment variables:**

   Create a `.env.local` file in the project root and add your TMDB API Read Access Token:

   ```env
   VITE_TMDB_API_KEY=your_tmdb_read_access_token_here
   ```

   > **Note:** `*.local` files are ignored by Git (`.gitignore`), so your token will not be committed. Restart the Vite dev server if you create or modify `.env.local` while it is running.

4. **Start the development server:**

   ```bash
   npm run dev
   ```

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server with HMR |
| `npm run build` | Builds the production bundle into `dist/` |
| `npm run preview` | Locally previews the production build |
| `npm run lint` | Runs ESLint across the project |
