# Troubleshooting

This guide covers common problems when running AITutor locally, with its Next.js frontend and FastAPI backend.

## The frontend cannot reach the backend

- Start the backend first and confirm that it is listening on port 8000.
- Check that NEXT_PUBLIC_API_URL in your .env file points to the backend, for example http://localhost:8000 for local development.
- Restart the frontend after changing .env so Next.js picks up the new value.

## Explanations or mock tests do not generate

- Confirm that OPENROUTER_API_KEY is set in .env and has not expired.
- Read the backend terminal output for the first error and fix that error before retrying.
- Try a short topic first to rule out a problem with one long request.

## The app does not start

- Copy .env.example to .env and replace the placeholder values with your own local values.
- Install backend dependencies with pip install -r requirements.txt from the backend directory.
- Install frontend dependencies with npm install from the frontend directory, then run npm run dev and open http://localhost:3000.

## Still stuck

Open an issue with your operating system, browser, the steps you took and the relevant frontend and backend error messages. Do not include API keys or other secrets.
