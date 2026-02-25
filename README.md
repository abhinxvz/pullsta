# Pullsta

An intelligent coding assistant powered by AI that streamlines code modifications and PR workflows. Simply describe what you need in natural language, and Pullsta handles the rest—analyzing your repository, planning changes, implementing code, and submitting pull requests automatically.

## Tech Stack

- [Next.js](https://nextjs.org/) – React framework for web applications
- [LangGraph](https://langchain.com/langgraph) – Framework for building stateful, multi-actor applications with LLMs
- [Vercel AI SDK](https://sdk.vercel.ai/) – an open-source library for building AI-powered user interfaces
- [Better Auth](https://better-auth.dev/) – Authentication for Next.js
- [Tailwind CSS](https://tailwindcss.com/) – Utility-first CSS framework
- [Drizzle ORM](https://orm.drizzle.team/) – TypeScript ORM
- [PostgreSQL](https://www.postgresql.org/) – SQL database
- [Redis](https://redis.io/) – In-memory data store
- [Qdrant](httpsd://qdrant.tech/) - Vector database

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/en/) (v22 or higher)
- [pnpm](https://pnpm.io/)
- [Docker](https://www.docker.com/)

### 1. Clone the repository

```bash
git clone https://github.com/abhinxvz/pullsta.git
cd pullsta
```

### 2. Create a GitHub App

Running Pullsta locally requires setting up a GitHub App with these permissions:

- **Repository permissions:**
  - Contents: `Read & write`
  - Pull requests: `Read & write`

Once created, generate a private key and collect the App ID, Client ID, Client Secret, and Private Key. You'll add these to your `.env` configuration file.

### 3. Configure environment variables

Duplicate the `.env.example` file as `.env` and populate it with your configuration values.

```bash
cp .env.example .env
```

### 4. Install dependencies

```bash
pnpm install
```

### 5. Launch the development environment

First, spin up the database and supporting services using Docker:

```bash
docker-compose up -d
```

After the containers are up, launch the Next.js development server:

```bash
pnpm dev
```

Access the application at `http://localhost:3000`.

## Usage

1.  Open `http://localhost:3000` in your browser
2.  Authenticate using your GitHub credentials
3.  Choose a repository from your installations
4.  Explain the modifications you need in plain language
5.  Pullsta generates and submits a pull request with your changes

## Contributing

We welcome contributions! Feel free to open an issue for discussion or submit a pull request with improvements.
