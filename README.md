# MoviePulse

Feel the pulse of cinema. A modern movie discovery app built with React and powered by TMDB — search thousands of movies, browse trending titles, and find your next watch.

## Features

- Search thousands of movies in real-time with debounced input
- Browse trending movies curated by popularity
- Responsive, clean UI built with Tailwind CSS
- Persistent search tracking via Appwrite

## Tech Stack

- **React 18** with Vite
- **Tailwind CSS 4** for styling
- **TMDB API** for movie data
- **Appwrite** for backend services

## Getting Started

### Prerequisites

- Node.js (v18+)
- A [TMDB API](https://www.themoviedb.org/settings/api) key
- An [Appwrite](https://appwrite.io/) project (optional, for search tracking)

### Installation

```bash
git clone https://github.com/your-username/moviepulse.git
cd moviepulse
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
VITE_TMDB_API_KEY=your_tmdb_api_key
VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
VITE_APPWRITE_DATABASE_ID=your_appwrite_database_id
VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id
```

### Run the App

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## License

MIT
