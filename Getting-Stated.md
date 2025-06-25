# Getting Started
Welcome to the **AI-Powered Collaborative Research Assistant**! This guide will help you quickly set up the project locally and start exploring its features.

### Prerequisites
- **Git** installed on your system
- Docker and Docker Compose for containerized setup
- An account with OpenAI to obtain API keys
- AWS credentials if you want to use cloud features (optional)

## Step 1: Clone the Repository
```bash
git clone https://github.com/Aridex390/CRA-AI.git
cd CAR-AI
```
> [!IMPORTANT]
> In cd should the way to the destination of the copied project!

## Step 2: Configure Environment Variables
> [!NOTE]
> will come in the future

## Step 3: Start the application with docker
Build and run the container
```bash
docker-compose up --build
```
This will start the backend, frontend and other required services like the database.

## Step 4: Access the Application
- Frontend UI: [http://localhost:3000/](http://localhost:3000/)

- Backend API: [http://localhost:8000/api](http://localhost:3000/)

## Step 5: Explore and Collaborate
- Create a new research project
- Upload documents or paste URLs for AI-powered summarization
- Collaborate with team members in real-time via live editing and annotations
- Visualize extracted insights using interactive knowledge graphs

For detailed developer instructions, API references, and contribution guidelines, please check the Wiki and the docs/ folder.

If you encounter any issues or have questions, feel free to open an issue in the repository.