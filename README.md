<div align="center">

  <img src="https://img.shields.io/badge/Production%20Ready-Ready%20to%20Deploy-8B5CF6?style=for-the-badge&logo=rocket&logoColor=white" alt="Production Ready" />

  <h1>AITutor</h1>

  <p><strong>AI-Powered Tutor for Indian Students</strong></p>

  <p>
    Enter <strong>any topic</strong> → Receive a crystal-clear explanation → Take a smart 10-question mock test grounded in what you just learned.
  </p>

  <img src="https://api.pikwy.com/web/69a2a331decb0d637029bd48.png" alt="AITutor Preview" width="920" />

  <p>
    <img src="https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 14" />
    <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  </p>

</div>

## How It Works

1. **Choose any topic** you want to study.
2. **Read a structured explanation** tailored for clarity and quick revision.
3. **Take a 10-question mock test** grounded in the explanation to check retention.

## Tech Stack

- **Frontend:** Next.js 14, TypeScript, Tailwind CSS
- **Backend:** FastAPI, Python 3.12
- **Deployment:** Docker

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Shubham-Mohite7/AI-Tutor-prototype.git
   cd AI-Tutor-prototype
   ```
2. Install dependencies for the frontend/backend services and configure your environment variables as needed.
3. Start the development server(s) and open the local URL in your browser.

## Contributing

Issues and pull requests are welcome! If you find AITutor helpful, consider starring the repository.

## License

Licensed under the [MIT License](LICENSE).


## Local quickstart

Copy the example environment file and replace the placeholder values with your own local values. Never commit a real `.env` file or a real API key.

```bash
cp .env.example .env
```

The names listed in [`.env.example`](.env.example) are `OPENROUTER_API_KEY`, `NEXT_PUBLIC_API_URL`, `NODE_ENV`, `DATABASE_URL` and `JWT_SECRET`. For local development, `NEXT_PUBLIC_API_URL` should point to the backend, for example `http://localhost:8000`. The database and JWT entries are marked in the example file for future use.

Start the backend from the repository root:

```bash
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

Then, in a second terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser. See the [backend README](backend/README.md) for backend endpoints and the [contributing guide](CONTRIBUTING.md) before opening a pull request.
