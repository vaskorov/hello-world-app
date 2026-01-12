# Hello World Application

A simple full-stack application with Spring Boot backend and Vue.js frontend.

## Project Structure

```
hello-world-app/
├── backend/          # Spring Boot Maven project
│   ├── src/
│   └── pom.xml
└── frontend/         # Vue.js application
    ├── src/
    ├── index.html
    └── package.json
```

## Prerequisites

- Java 17 or higher
- Maven
- Node.js and npm

## Running the Backend

1. Navigate to the backend directory:
   ```bash
   cd /home/vasiko/Workspace/hello-world-app/backend
   ```

2. Run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```

   The backend will start on http://localhost:8080

## Running the Frontend

1. Navigate to the frontend directory:
   ```bash
   cd /home/vasiko/Workspace/hello-world-app/frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

   The frontend will start on http://localhost:5173

## Testing the Application

1. Start both the backend and frontend servers
2. Open http://localhost:5173 in your browser
3. Click the "Get Message from Backend" button
4. You should see "Hello World from Spring Boot!" displayed on the page

## API Endpoints

- `GET /api/hello` - Returns a hello world message

## Notes

- The backend runs on port 8080
- The frontend runs on port 5173
- CORS is configured to allow requests from the frontend to the backend
