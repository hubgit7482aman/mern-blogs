# MERN Blogs

An earlier learning project exploring a full-stack publishing workflow with React, Node.js, Express and MongoDB.

## Project focus

- React/Vite frontend for authentication and blog editing.
- Rich-text editing with Editor.js.
- Express backend with MongoDB persistence.
- Firebase authentication integration and AWS S3 media configuration.

## Run locally

Install Node.js, npm and MongoDB. Configure the database URL and signing secret in the server's local environment, plus your own Firebase and AWS credentials where required. Keep those credentials out of source control.

From the repository root, run the server and frontend in separate terminals:

```bash
cd server
npm install
npm start
```

```bash
cd frontend
npm install
npm run dev
```

Use the local URLs shown by each process and check the frontend API configuration. This is a learning repository; features and deployment readiness should be verified before use.

## Next steps

Add end-to-end publishing and authentication tests, document all environment settings, and improve consistency of the API responses.
