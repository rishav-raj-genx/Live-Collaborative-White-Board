# Live Collaborative White Board

A real-time, multi-page collaborative HTML5 Canvas whiteboard built with Express, Socket.io, and vanilla JavaScript.

**Live Preview:** [https://live-collaborative-white-board-nu.vercel.app](https://live-collaborative-white-board-nu.vercel.app)

## Features

- **Drawing Tools:** Pencil, eraser, line, rectangle, ellipse/circle, and text placement with configurable stroke color, stroke width (1–30 px), shape fill toggle, and fill color.
- **Multi-Page Boards:** Add, navigate (`Prev` / `Next`), and delete pages with independent per-page drawing history and background color.
- **History Controls:** Undo, redo, and clear stage actions synced across connected clients via Socket.io (with local single-user fallback when Socket.io is disconnected).
- **Export:** Download the active canvas page as `whiteboard.png`.

## Tech Stack

- **Backend:** Node.js, Express 5, Socket.io
- **Frontend:** Vanilla HTML5 Canvas, CSS3, JavaScript

## Getting Started

```bash
git clone https://github.com/rishav-raj-genx/Live-Collaborative-White-Board.git
cd Live-Collaborative-White-Board
pnpm install
pnpm start
```

Open `http://localhost:3000` in two or more browser tabs to test real-time multi-user synchronization.

### Verification

```bash
pnpm check
```

> **Automated Tests:** No automated test suite is configured; verified via syntax checks, local server startup, and live browser testing.

## Deployment & Known Limitations

- The static frontend and canvas tools load on Vercel (`https://live-collaborative-white-board-nu.vercel.app`).
- Because Socket.io relies on persistent WebSockets and in-memory server state (`stages`), multi-user real-time synchronization requires running `server.js` on a stateful Node.js host (or locally) rather than serverless functions. When disconnected from Socket.io, the client falls back to local single-tab canvas and page controls.

## License

This project is licensed under the [MIT License](LICENSE).
