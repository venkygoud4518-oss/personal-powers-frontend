# Personal Powers — Front End

A React application for exploring and organising personal and professional strengths. The interface guides a user through sign-up/sign-in, an introduction screen, and an interactive seven-slot Powers Card.

## Project links

- Front-end repository: https://github.com/venkygoud4518-oss/personal-powers-frontend
- Back-end repository: https://github.com/venkygoud4518-oss/personal-powers-backend

## Features in the current code

- Sign-up and sign-in forms connected to the Personal Powers API
- Introductory screen explaining the Personal Powers concept
- Personal and Professional Powers modes
- Interactive seven-slot card, from Unstoppable through to Danger/Kryptonite
- Power categories and choices loaded from the backend
- Save and reload a user's selected powers
- Motion effects using Framer Motion
- Responsive layouts built with React and CSS

> Note: The current “Forgot Password” interaction displays an on-screen message; a complete password-reset flow is not implemented in the code reviewed.

## Technology

- React 19
- Vite
- JavaScript (ES modules / JSX)
- CSS
- Framer Motion
- Oxlint

## Run locally

Prerequisites: Node.js and npm.

1. Clone the repository:

   ```bash
   git clone https://github.com/venkygoud4518-oss/personal-powers-frontend.git
   cd personal-powers-frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the Vite development server:

   ```bash
   npm run dev
   ```

4. Open the local URL printed in the terminal (Vite normally uses http://localhost:5173).

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

## API connection

The current front-end source calls the deployed API at:

`https://personal-powers-backend.onrender.com`

For local backend development, update the API base URLs in the source to match your local server (default port `5001`), or refactor them into a Vite environment variable such as `VITE_API_BASE_URL`.

## Repository structure

```text
.
├── public/          # Static public assets
├── src/
│   ├── assets/      # Source assets
│   ├── App.jsx      # Main application and UI flows
│   ├── App.css      # App-specific styles
│   ├── index.css    # Global styles
│   └── main.jsx     # React entry point
├── index.html
├── package.json
└── vite.config.js
```

## Notes

This README describes the repository source inspected on 1 December 2026. Before presenting the application as production-ready, review authentication/session handling, input validation, error handling, API configuration, and the password-reset flow. Only publish branding, screenshots, user data, or internship/client materials that you have permission to share.
