# Realtime

Real-time chat application built to explore WebSocket scaling. Starts with a basic Socket.IO connection and extends to a pub/sub model with Redis and a message pipeline with Kafka.

Fully documented as a blog series: [Websockets Unlocked](https://raunakgurud.hashnode.dev/series/websockets-unlocked)

## Demo

[![Watch the demo](https://cdn.loom.com/sessions/thumbnails/670c2a7c6ca045d5a40b080903d44132-with-play.gif)](https://www.loom.com/share/670c2a7c6ca045d5a40b080903d44132)

[Live app](https://realtimeio.vercel.app)

## Stack

| Layer | Tech |
|---|---|
| WebSocket | Node.js + Socket.IO |
| Frontend | React + Vite |
| Pub/sub | Redis |
| Message pipeline | Kafka |
| Infrastructure | Docker Compose |

## Architecture

Each Socket.IO server instance publishes messages to Redis. All instances subscribe and fan out to their connected clients — the server can be horizontally scaled without clients losing messages.

```
client ↔ socket.io server → Redis pub/sub → all socket.io instances → clients
                                 ↓
                              Kafka topic → consumers
```

## Getting Started

```bash
git clone https://github.com/raunakgurud09/realtime.git
cd realtime
cp .env.example .env
yarn install
```

Start Redis and Kafka with Docker:

```bash
docker-compose up -d
```

Then run the app:

```bash
yarn dev
```

Frontend at `http://localhost:5173`, server at `http://localhost:8000`.

## License

MIT
