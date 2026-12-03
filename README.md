<div align="center">

# Realtime

**Real-time chat and video calls: Socket.IO rooms, WebRTC signalling, and a Redis pub/sub path for running more than one server.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socket.io&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

[Live App](https://realtimeio.vercel.app) · [Blog Series](https://raunakgurud.vercel.app/blog/2024-01-15-websockets)

</div>

---

## Demo

[![Watch the demo](https://cdn.loom.com/sessions/thumbnails/670c2a7c6ca045d5a40b080903d44132-with-play.gif)](https://www.loom.com/share/670c2a7c6ca045d5a40b080903d44132)

---

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        UI[React + Vite client]
        RTC[WebRTC peer]
    end

    subgraph Server["Node.js server"]
        API[Express REST API]
        IO[Socket.IO]
    end

    UI -->|REST: auth, chats, messages| API
    UI <-->|WebSocket: events| IO
    API -->|emit to user rooms| IO
    API --> DB[(MongoDB)]
    IO -.->|signalling only| RTC
    RTC <-->|media, peer to peer| RTC2[Other peer]
```

Three ideas carry the design:

- **Messages are written over REST and delivered over the socket.** Sending a message is an HTTP `POST`, so it is validated, saved and answered like any other request. The socket only pushes the saved message out to the other participants.
- **Every user has a private room.** On connect, the socket joins a room named after the user's id. The server can then reach a user with one `emit`, whether or not they have that chat open.
- **The handshake is authenticated.** The JWT is read from the cookie (or the handshake `auth` field) and verified before any event handler is mounted.

### Sending a message

```mermaid
sequenceDiagram
    participant A as Alice (client)
    participant API as Express API
    participant DB as MongoDB
    participant IO as Socket.IO
    participant B as Bob (client)

    A->>API: POST /chat-app/messages/:chatId
    API->>DB: save message, update chat.lastMessage
    DB-->>API: message with sender details
    loop every participant except the sender
        API->>IO: emit "messageReceived" to that user's room
    end
    IO-->>B: messageReceived
    API-->>A: 201 Created
```

Typing indicators skip the database: the client emits `typing` with a chat id, and the server relays it to that chat's room.

### Starting a video call

The server never touches audio or video. It relays the WebRTC offer and answer between two sockets, and the browsers connect directly through public STUN servers.

```mermaid
sequenceDiagram
    participant A as Caller
    participant IO as Socket.IO
    participant B as Callee

    A->>IO: room:join
    IO-->>B: user:joined
    A->>IO: user:call (offer)
    IO-->>B: incoming:call (offer)
    B->>IO: call:accepted (answer)
    IO-->>A: call:accepted (answer)
    A->>IO: peer:nego:needed
    IO-->>B: peer:nego:needed
    B->>IO: peer:nego:done
    IO-->>A: peer:nego:final
    A-->B: media flows peer to peer
```

## Scaling past one server

A single Socket.IO server only knows about its own connections. With two servers behind a load balancer, Alice and Bob can land on different ones and never see each other's messages.

The [`redis/pub-sub`](https://github.com/raunakgurud09/realtime/tree/redis/pub-sub) branch solves this with Redis pub/sub: each server publishes outgoing events to Redis and subscribes to the same channel, so an event raised on one server reaches clients connected to any of them.

```mermaid
flowchart LR
    C1[Alice] <--> S1[Server 1]
    C2[Bob] <--> S2[Server 2]
    S1 <-->|publish / subscribe| R[(Redis)]
    S2 <-->|publish / subscribe| R
```

That branch is not merged into `main` yet. A durable event log (Kafka) for message history and downstream consumers is the next step and is not built.

I wrote the reasoning up in [Mastering Realtime Communication](https://raunakgurud.vercel.app/blog/2024-01-15-websockets) and [Mastering scale of websockets](https://raunakgurud.vercel.app/blog/2024-01-24-websockets2).

## Stack

| Layer | Tech |
|---|---|
| Client | React, Vite, Tailwind, socket.io-client |
| Server | Node.js, Express, TypeScript |
| Real-time | Socket.IO rooms, WebRTC with STUN |
| Data | MongoDB with Mongoose |
| Auth | JWT access and refresh tokens |
| Infrastructure | Docker Compose |

## Getting started

```bash
git clone https://github.com/raunakgurud09/realtime.git
cd realtime
cp .env.example .env      # set ACCESS_TOKEN_SECRET and REFRESH_TOKEN_SECRET
docker-compose up         # server on :8080, MongoDB on :27017
```

Then start the client:

```bash
cd frontend/chat-application
yarn install
yarn dev                  # http://localhost:5173
```

## License

MIT