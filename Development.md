This page provides an overview and guidelines for developing the **AI-Powered Collaborative Research Assistant** project. It covers the tech stack, setup instructions, coding standards, and best practices to ensure smooth collaboration and maintainability

## Tech Stack Overview
- **Frontend**: React with Next.js (SSR/SSG), TypeScript, Tailwind CSS, D3.js for data visualization
- **Backend**: Node.js with Express.js or Python with FastAPI/Django, WebSockets (Socket.IO) for real-time communication, OpenAI API integration, LangChain for LLM workflows, Celery/RabbitMQ for asynchronous tasks
- **Databases**: PostgreSQL (structured data), MongoDB (flexible storage for notes and AI summaries)
- **Cloud**: AWS services including EC2, S3, Lambda, and optionally DynamoDB
- **DevOps**: Docker for containerization, GitHub Actions for CI/CD pipelines

## Local Development Setup
1. Clone Git-Repository
```bash
git clone https://github.com/Aridex390/CRA-AI.git
cd CAR-AI
```
2. Configure the enviroment\
Copy ```.env.example``` to ```.env``` and fill in all required credentials (OpenAI API keys, database URIs, AWS credentials).

3. Start the docker compose
```bash
docker-compose up --build
```

4. Access the application
  + Frontend: http://localhost:3000
  + Backend API: http://localhost:8000/api

## Branching and workflow
- Use feature branches for new development or bug fixes.
- Branch naming convention: feature/<feature-name>, bugfix/<issue-number>, or hotfix/<description>.
- Open Pull Requests (PRs) for code review before merging into the main branch.
- Ensure PRs include updates to documentation when applicable.

## Coding Standards
- Frontend: Follow React and TypeScript best practices, use Tailwind CSS classes consistently.
- Backend: Write clean, modular code with proper error handling and logging.
- Include meaningful comments and maintain up-to-date API documentation.
- Write unit and integration tests where appropriate.

## Testing
- Run tests locally before pushing changes.
- Use automated CI pipelines (GitHub Actions) to run tests on PRs.
- Aim for good test coverage, especially for critical AI workflows and real-time collaboration features.

## Documentation
- Update relevant documentation in the /docs folder and Wiki with any architectural or API changes.
- Document complex features or workflows clearly for future maintainers.

## Issue Tracking and Communication
- Use GitHub Issues to track bugs, feature requests, and technical discussions.
- Reference issue numbers in commits and PRs.
- Discuss major architectural decisions openly in Issues or dedicated Wiki pages.

For questions or help, reach out via the repository’s Issues.