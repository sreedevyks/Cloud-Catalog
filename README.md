
# Enterprise Cloud Service Catalog

## Project Description

This project is a web application developed using Node.js and Express.js. It provides an interactive cloud service catalog and two JSON API endpoints to display cloud services and check application health.

## Port Configuration: Local vs Vercel

Locally, the application uses port 8080 as its default port. When the server starts on a developer's computer, process.env.PORT is usually undefined, so the application falls back to port 8080. Users can access it through http://localhost:8080. In production, Vercel manages the application runtime and provides the required port through its environment configuration. The application reads this value using process.env.PORT instead of relying on a fixed port. This allows the same code to work in both local development and cloud deployment without manually changing the port.

## Technologies Used

- Node.js
- Express.js
- HTML
- CSS
- Git and GitHub
- Vercel

## API Endpoints

- /api/services - Returns cloud service information.
- /api/status - Returns application health information.

## Run Locally

1. Install dependencies using npm install.
2. Start the application using npm start.
3. Open http://localhost:8080.
