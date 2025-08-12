# Project Report: Fusion Starter

## 1. Project Overview
Fusion Starter is a full-stack web application built with React and Express using TypeScript. It is designed as an event management platform with features for users, organizers, and admins. The client is a React Single Page Application (SPA) using React Router for navigation, React Query for data fetching, and TailwindCSS for styling. The server is an Express API server providing backend endpoints.

The project uses Vite as the build tool for both client and server, enabling fast development and optimized production builds. The codebase shares types between client and server for API consistency.

## 2. Models

### User
Represents an authenticated user of the platform. Users can have roles such as `user`, `organizer`, or `admin`. The user model includes:
- `id`: string
- `email`: string
- `firstName`: string
- `lastName`: string
- `role`: 'user' | 'organizer' | 'admin'
- `avatar?`: optional string URL
- `bookings?`: optional array of Booking objects

### Booking
Represents an event booking made by a user. Includes:
- `id`: string
- `eventId`: string
- `eventTitle`: string
- `eventDate`: string (date)
- `eventTime`: string (time)
- `eventLocation`: string
- `eventImage`: string (URL)
- `price`: string
- `bookingDate`: string (ISO date)
- `status`: 'confirmed' | 'pending' | 'cancelled'
- `ticketId`: string

### DemoResponse
A simple API response type used in the demo route:
- `message`: string

## 3. Modules

### Server
- Express server setup in `server/index.ts`
- Middleware: CORS, JSON body parsing
- Routes: `/api/ping` (ping message), `/api/demo` (demo message)
- Shared API types in `shared/api.ts`

### Client
- React app entry in `client/App.tsx`
- Pages: Home, Events, Event Detail, Create Event, Login, Signup, Organizer, Admin, Bookings, NotFound
- Components: UI components under `client/components` using Radix UI and TailwindCSS
- Contexts: Authentication context in `client/contexts/AuthContext.tsx` managing user state and auth methods
- Hooks: Custom hooks like `use-toast` for toast notifications
- Utilities: CSS class merging utility in `client/lib/utils.ts`

## 4. Tools and Libraries
- **Vite**: Build tool for client and server
- **React**: Frontend UI library
- **React Router**: Client-side routing
- **React Query**: Data fetching and caching
- **Express**: Backend API server
- **TailwindCSS**: Utility-first CSS framework
- **Radix UI**: Accessible UI primitives
- **Zod**: Schema validation (dependency present)
- **Vitest**: Testing framework
- **Dotenv**: Environment variable management
- **Other**: Various Radix UI components, React Hook Form, Three.js, Framer Motion, etc.

## 5. Setup Instructions

### Prerequisites
- Node.js (version 16 or higher recommended)
- npm (comes with Node.js)

### Installation
1. Clone the repository
2. Navigate to the project root directory
3. Run the following command to install dependencies:
   ```
   npm install
   ```
4. Create a `.env` file in the root if environment variables are needed (e.g., `PING_MESSAGE`)

## 6. Running the Project

### Development Mode
To start the development server with hot reloading for client and server:
```
npm run dev
```
This runs Vite in development mode.

### Build for Production
To build both client and server for production:
```
npm run build
```
This runs the client and server build scripts.

### Start Production Server
After building, start the server with:
```
npm start
```
This runs the built Express server.

---

This report summarizes the project structure, models, modules, tools, and setup instructions to help developers understand and work with the Fusion Starter project.
