# MovieSpace — Movie Search

A lightweight React movie search application using the OMDb API to display results by title.

## Features

- Search movies by title
- Display movie cards with poster and metadata
- Initial search and empty state

## Technology

React, Vite, JavaScript, CSS and OMDb.

## Getting started

```sh
git clone https://github.com/lokeshkumarrongali/moviespace.git
cd moviespace
npm ci
npm run dev
```

Configure your own OMDb API credential in the fetch configuration in `src/App.jsx` before using search. Avoid embedding or committing API keys; move any sensitive values behind a server-side integration. Run `npm run build` to create the static bundle and `npm run lint` for checks.

## Project structure

- `src/App.jsx` — search state and API call
- `src/MovieCard.jsx` — result card
- `src/App.css` — app styling

## Notes

Search requires internet access and a valid API key; this is a frontend demo, not a streaming service.
