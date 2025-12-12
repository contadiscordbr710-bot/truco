# Rei do Truco - Online Multiplayer Card Game

## Overview

Rei do Truco is an online multiplayer Truco card game built with a React frontend and Express backend. The application features real-time gameplay via WebSockets, user authentication with JWT, an in-game store for cosmetic items (card skins and table skins), and a PostgreSQL database for persistence.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript, bundled via Vite
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: Zustand for game state, React Query for server state
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS v4 with custom theme variables for the card game aesthetic (felt green, wood, gold colors)
- **Animations**: Framer Motion for card animations and transitions
- **Effects**: Canvas Confetti for victory celebrations

### Backend Architecture
- **Framework**: Express.js running on Node with TypeScript
- **Real-time Communication**: WebSocket server (ws library) for live game updates
- **Authentication**: JWT-based authentication with bcryptjs for password hashing
- **API Structure**: RESTful endpoints under `/api/` prefix for auth, rooms, store, and user management

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Design**:
  - `users`: Player accounts with coins balance
  - `inventory`: Purchased cosmetic items per user
  - `rooms`: Game rooms with host/guest references and status
  - `gameStates`: JSON blob storage for active game state
  - `userSettings`: Equipped card and table skins per user

### Authentication Flow
- Registration and login endpoints return JWT tokens
- Tokens stored in localStorage on client
- Protected routes check authentication via AuthContext
- WebSocket connections require token in query params for validation

### Game Room System
- Rooms created with unique 6-character codes
- Host creates room, guest joins via code
- Room status: waiting → playing → finished
- WebSocket connections grouped by room for real-time updates

### Store System
- Cosmetic items defined in shared constants
- Card skins and table skins with varying prices
- Users earn/spend coins to purchase items
- Purchased items stored in inventory table
- Equipped items stored in user settings

## External Dependencies

### Database
- PostgreSQL database (connection via `DATABASE_URL` environment variable)
- Drizzle Kit for schema migrations (`npm run db:push`)

### Key Runtime Dependencies
- `ws`: WebSocket server for real-time game communication
- `jsonwebtoken`: JWT token generation and verification
- `bcryptjs`: Password hashing
- `drizzle-orm` + `pg`: Database ORM and PostgreSQL driver
- `express-session` + `connect-pg-simple`: Session management (available but JWT preferred)

### Frontend Libraries
- `@tanstack/react-query`: Server state management
- `framer-motion`: Animation library
- `canvas-confetti`: Victory effects
- `zustand`: Client-side game state
- Full shadcn/ui component set with Radix primitives

### Environment Variables Required
- `DATABASE_URL`: PostgreSQL connection string
- `JWT_SECRET`: Secret key for JWT signing (defaults to development value)