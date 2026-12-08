
# Video Streaming Backend

A Node.js backend service for uploading, managing, and streaming videos.

## Tech Stack

- **Runtime:** Node.js
- **Language:** JavaScript
- **Containerization:** Docker


## Project Structure

```text
├── controllers/      # Request handling and business logic
├── db/               # Database connection and models/queries
├── middleware/       # Custom middleware (auth, validation, error handling)
├── routes/           # API route definitions
├── .dockerignore     # Files ignored during Docker builds
├── Dockerfile        # Docker container setup
├── package.json      # Dependencies and scripts
├── package-lock.json # Locked dependency versions
├── README.md         # Project documentation
├── server.js         # Application entry point
└── test.json         # Test configuration/data
```

## Getting Started

### Run Locally

1. Install dependencies:

npm install




2. Configure your environment variables (.env).
3. Start the server:

node server.js





### Run with Docker

docker build -t video-streaming-backend .
docker run -p 3000:3000 video-streaming-backend


## API Routes

* POST /api/videos — Upload a video
* GET /api/videos — Fetch all videos
* GET /api/videos/:id — Get video details
* GET /api/videos/:id/stream — Stream video content

## License

MIT
