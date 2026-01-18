# Project Management GraphQL Application

## Overview

A full-stack web application for managing projects and clients using GraphQL, React, Node.js, and MongoDB. This end-to-end solution provides a modern interface for organizing, tracking, and managing project portfolios and client information with a robust GraphQL API backend.

## Features

- **Project Management**: Create, read, update, and delete projects with detailed information
- **Client Management**: Maintain a comprehensive client database with contact information
- **GraphQL API**: RESTful alternative with GraphQL endpoint for efficient data querying
- **Real-time UI**: React-based frontend with Apollo Client for seamless data fetching
- **Responsive Design**: Mobile-friendly interface with modern UI components
- **Docker Support**: Containerized deployment for development and production environments
- **Database Persistence**: MongoDB integration for reliable data storage

## Technology Stack

### Frontend
- **React** 18.1.0 - UI library for building interactive interfaces
- **Apollo Client** 3.6.6 - GraphQL client for data management
- **React Router** 6.3.0 - Client-side routing
- **React Icons** 4.4.0 - Icon library for UI components

### Backend
- **Node.js** - JavaScript runtime environment
- **Express** 4.18.1 - Web framework for REST and GraphQL endpoints
- **GraphQL** 15.8.0 - Query language and runtime
- **Mongoose** 6.3.5+ - MongoDB object modeling and validation
- **CORS** 2.8.5 - Cross-Origin Resource Sharing middleware

### Database
- **MongoDB** 4.2.0 - NoSQL database for data persistence

### Development Tools
- **Docker** & **Docker Compose** - Container orchestration and multi-service setup
- **Nodemon** 2.0.16 - Development server auto-reload
- **dotenv** 16.0.1 - Environment variable management

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher)
- **npm** (v6 or higher)
- **MongoDB** (v4.2 or higher) - or Docker for containerized setup
- **Git** (for version control)
- **Docker** & **Docker Compose** (optional, for containerized deployment)

## Installation & Setup

### Option 1: Docker (Recommended)

The easiest way to run the complete application with all services:

```bash
# Clone the repository
git clone https://github.com/yourusername/project-mgmt-graphql.git
cd project-mgmt-graphql-main

# Start all services (frontend, backend, MongoDB)
docker-compose up --build

# The application will be available at:
# Frontend: http://localhost:3000
# GraphQL Playground: http://localhost:5000/graphql
```

### Option 2: Local Development Setup

#### Backend Setup

```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# Create a .env file in the server directory
cat > .env << EOF
MONGODB_URI=mongodb://localhost:27017/project_mgmt
PORT=5000
NODE_ENV=development
EOF

# Start MongoDB (ensure it's running on your system)
# On Windows: mongod
# On macOS/Linux: brew services start mongodb-community

# Start the server in development mode
npm run dev

# Or for production
npm start
```

The GraphQL server will be available at `http://localhost:5000/graphql`

#### Frontend Setup

```bash
# In a new terminal, navigate to client directory
cd client

# Install dependencies
npm install

# Start the development server
npm start

# The application will open at http://localhost:3000
```

## Project Structure

```
project-mgmt-graphql/
├── client/                          # React frontend application
│   ├── public/                      # Static assets
│   ├── src/
│   │   ├── components/              # Reusable React components
│   │   │   ├── Header.jsx
│   │   │   ├── Projects.jsx
│   │   │   ├── Clients.jsx
│   │   │   ├── ProjectCard.jsx
│   │   │   ├── ClientRow.jsx
│   │   │   ├── AddProjectModal.jsx
│   │   │   ├── AddClientModal.jsx
│   │   │   ├── EditProjectForm.jsx
│   │   │   ├── DeleteProjectButton.jsx
│   │   │   └── Spinner.jsx
│   │   ├── mutations/               # GraphQL mutations
│   │   │   ├── clientMutations.js
│   │   │   └── projectMutations.js
│   │   ├── queries/                 # GraphQL queries
│   │   │   ├── clientQueries.js
│   │   │   └── projectQueries.js
│   │   ├── pages/                   # Page components
│   │   │   ├── Home.jsx
│   │   │   ├── Project.jsx
│   │   │   └── NotFound.jsx
│   │   ├── App.js
│   │   ├── index.js
│   │   └── setupTests.js
│   └── package.json
│
├── server/                          # Express GraphQL backend
│   ├── config/
│   │   └── db.js                    # MongoDB connection configuration
│   ├── models/                      # Mongoose schemas
│   │   ├── Client.js
│   │   └── Project.js
│   ├── schema/
│   │   └── schema.js                # GraphQL schema definition
│   ├── index.js                     # Server entry point
│   ├── sampleData.js                # Initial sample data
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml               # Multi-container configuration
├── package.json                     # Root package configuration
└── README.md                        # This file
```

## API Documentation

### GraphQL Endpoint

**URL**: `http://localhost:5000/graphql`

### Queries

#### Get All Projects
```graphql
query {
  projects {
    id
    name
    description
    status
    client {
      id
      name
      email
      phone
    }
  }
}
```

#### Get Single Project
```graphql
query {
  project(id: "PROJECT_ID") {
    id
    name
    description
    status
    client {
      id
      name
      email
    }
  }
}
```

#### Get All Clients
```graphql
query {
  clients {
    id
    name
    email
    phone
  }
}
```

#### Get Single Client
```graphql
query {
  client(id: "CLIENT_ID") {
    id
    name
    email
    phone
  }
}
```

### Mutations

#### Add Client
```graphql
mutation {
  addClient(name: "John Doe", email: "john@example.com", phone: "555-1234") {
    id
    name
    email
    phone
  }
}
```

#### Add Project
```graphql
mutation {
  addProject(name: "Website Redesign", description: "Complete redesign of company website", status: "In Progress", clientId: "CLIENT_ID") {
    id
    name
    description
    status
    client {
      id
      name
    }
  }
}
```

#### Update Project
```graphql
mutation {
  updateProject(id: "PROJECT_ID", name: "Updated Name", description: "Updated description", status: "Completed") {
    id
    name
    description
    status
  }
}
```

#### Delete Client
```graphql
mutation {
  deleteClient(id: "CLIENT_ID") {
    id
    name
  }
}
```

#### Delete Project
```graphql
mutation {
  deleteProject(id: "PROJECT_ID") {
    id
    name
  }
}
```

## Environment Variables

### Server (.env)

```env
# MongoDB connection URI
MONGODB_URI=mongodb://localhost:27017/project_mgmt

# Server configuration
PORT=5000
NODE_ENV=development
```

### Frontend

The frontend automatically connects to the backend running on `http://localhost:5000/graphql` in development mode. For production, update the Apollo Client configuration in `src/index.js`.

## Running Tests

### Frontend Tests

```bash
cd client
npm test
```

### Build for Production

#### Frontend
```bash
cd client
npm run build
```

This creates an optimized production build in the `build/` directory.

#### Backend
The backend runs as-is; ensure NODE_ENV is set to `production` for production deployments.

## Docker Commands

### Start Services
```bash
# Build and start all services in the background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Remove all containers and volumes
docker-compose down -v
```

### Individual Service Management
```bash
# Rebuild a specific service
docker-compose build backend

# Restart a service
docker-compose restart frontend

# Access a running container
docker exec -it server bash
docker exec -it client bash
```

## Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running on port 27017
- Check the `MONGODB_URI` environment variable
- Verify network configuration in Docker if using containers

### CORS Errors
- Ensure the backend CORS middleware is properly configured
- Check frontend API endpoint configuration
- Verify frontend and backend are running on expected ports

### Port Already in Use
```bash
# Windows
netstat -ano | findstr :5000  # Find process using port 5000
taskkill /PID <PID> /F       # Kill the process

# macOS/Linux
lsof -i :5000
kill -9 <PID>
```

### Apollo Client Cache Issues
- Clear browser localStorage and cache
- Hard refresh the browser (Ctrl+Shift+R or Cmd+Shift+R)
- Check Apollo DevTools browser extension for cache state

## Performance Optimization

- GraphQL queries are optimized to fetch only required fields
- Apollo Client caching reduces unnecessary API calls
- MongoDB indexes should be configured for frequently queried fields
- Docker volumes prevent node_modules reinstallation on every start

## Security Considerations

- **Environment Variables**: Never commit `.env` files; use `.env.example` instead
- **Input Validation**: All GraphQL mutations should include input validation (Mongoose schema validation)
- **CORS**: Configure CORS to allow only trusted origins in production
- **Database**: Use MongoDB authentication in production
- **API Security**: Consider implementing authentication and authorization mechanisms

## Contributing

1. Create a feature branch (`git checkout -b feature/amazing-feature`)
2. Commit your changes (`git commit -m 'Add amazing feature'`)
3. Push to the branch (`git push origin feature/amazing-feature`)
4. Open a Pull Request

## License

This project is licensed under the ISC License - see the LICENSE file for details.

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Review existing documentation in the `/docs` directory
- Check GraphQL schema documentation at `http://localhost:5000/graphql` (Playground)

## Roadmap

- [ ] Authentication and authorization system
- [ ] Advanced project filtering and search
- [ ] Real-time notifications
- [ ] File attachment support
- [ ] Team collaboration features
- [ ] Reporting and analytics dashboard
- [ ] Mobile application (React Native)

## Acknowledgments

- GraphQL documentation and best practices
- React community and libraries
- MongoDB community resources
- Docker and containerization best practices

---

**Last Updated**: January 19, 2026

For the latest version, visit the GitHub repository.
