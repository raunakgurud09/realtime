<div align="center">

# Realtime

**WebSocket chat scaled horizontally — Socket.IO, Redis pub/sub, Kafka.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socket.io&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

[Live App](https://realtimeio.vercel.app) · [Blog Series](https://raunakgurud.hashnode.dev/series/websockets-unlocked)

</div>

---

## Demo

[![Watch the demo](https://cdn.loom.com/sessions/thumbnails/670c2a7c6ca045d5a40b080903d44132-with-play.gif)](https://www.loom.com/share/670c2a7c6ca045d5a40b080903d44132)

---

## Architecture

```mermaid
flowchart TD
    subgraph Clients
        C1[Client 1]
        C2[Client 2]
        C3[Client 3]
    end

    subgraph Servers
        S1[Socket.IO Server 1]
        S2[Socket.IO Server 2]
    end

    C1 <-->|WebSocket| S1
    C2 <-->|WebSocket| S1
    C3 <-->|WebSocket| S2

    S1 <-->|Pub/Sub| R[(Redis)]
    S2 <-->|Pub/Sub| R

    S1 -->|Produce| K[Kafka Topic]
    K -->|Consume| W[Consumer]
```

A message from Client 1 is published to Redis. Both server instances are subscribed — so Client 3 on Server 2 receives it instantly, without a direct connection between servers. Kafka captures the full message stream for durability and downstream consumers.

---

## Stack

| Layer | Tech |
|---|---|
| WebSocket | Socket.IO |
| Backend | Node.js + TypeScript |
| Frontend | React + Vite |
| Pub/sub | Redis |
| Streaming | Kafka |
| Infrastructure | Docker Compose |

## Getting Started

```bash
git clone https://github.com/raunakgurud09/realtime.git
cd realtime
cp .env.example .env
yarn install
```

Start Redis and Kafka:

```bash
docker-compose up -d
```

Run the app:

```bash
yarn dev
```

Frontend → `http://localhost:5173` · Server → `http://localhost:8000`

## License

MIT