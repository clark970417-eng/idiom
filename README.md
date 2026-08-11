# Chinese Idiom Crossword

An accessible Chinese idiom puzzle designed for relaxed language practice and everyday cognitive activity.

**Author:** Clark

## Purpose

I developed this project to make traditional Chinese idiom practice more approachable, especially for older adults. The interface combines familiar language content with large, readable controls, a calm visual style, and immediate feedback so players can learn at their own pace without competitive pressure.

## How the Game Works

Each level generates an interconnected crossword board from four-character Chinese idioms. Players select an empty cell and choose a character from the available pool. Correct answers increase the score and move the selection forward, while hints can reveal difficult characters. Completing the board advances the game to a progressively more challenging level.

## Features

- Automatically generated 8-by-8 crossword layouts
- Intersecting four-character Chinese idioms
- Character pool designed for touch and mouse input
- Immediate visual feedback for correct and incorrect answers
- Scoring, streaks, hints, and progressive levels
- Idiom definitions shown as learning reinforcement
- Large typography and reduced-motion support for accessibility
- Shared game state across connected devices
- Real-time updates through Server-Sent Events
- Server-side progress persistence
- Raspberry Pi deployment and health-monitoring scripts

## Idiom Data

The vocabulary is imported from the official idiom dataset published by Taiwan's Ministry of Education. The import script keeps four-character primary entries with available definitions and generates the TypeScript dataset used by the game.

To refresh the dataset:

```bash
npm run import:idioms:moe
```

## Technical Stack

- Next.js 16 App Router
- React 19 and TypeScript
- Tailwind CSS 4
- Framer Motion
- Next.js route handlers
- Server-Sent Events for real-time synchronization
- File-based server persistence

## Run Locally

### Requirements

- Node.js 20 or later
- npm

### Setup

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Quality Checks

```bash
npm run lint
npm run build
```

## Raspberry Pi Deployment

The included deployment script copies the project to a Raspberry Pi, installs dependencies, creates a production build, starts the application with PM2, and installs a watchdog health check.

The default target is `pi@raspberrypi.local`, the application directory is `/home/pi/apps/idiom`, and the service runs on port `3001`.

```bash
npm run deploy:pi
```

Override the defaults when necessary:

```bash
REMOTE_HOST=user@hostname \
REMOTE_DIR=/path/to/idiom \
APP_PORT=3001 \
npm run deploy:pi
```

The target computer must provide Node.js, npm, PM2, SSH access, `rsync`, and `curl`.

## Architecture Notes

The application currently uses one shared game room. All connected devices view and update the same puzzle, and the server writes progress to `data/game-state.json`. This design is suitable for a household or supervised learning activity; a public multi-user deployment would require authentication, separate rooms, and a production database.
