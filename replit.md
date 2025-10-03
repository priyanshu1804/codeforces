# Codeforces Analyzer

## Overview

A competitive programming analytics application that analyzes Codeforces user profiles to provide detailed statistics, problem recommendations, and performance insights. The application fetches data from the Codeforces API to visualize user activity, identify weak problem areas, compare users, and suggest targeted practice problems.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript using Vite as the build tool

**UI Components**: Shadcn/ui component library built on Radix UI primitives
- Design system follows a "utility-focused" approach inspired by Linear and Vercel
- Emphasis on clarity over decoration and data-first hierarchy
- Supports both light and dark modes with comprehensive color theming
- Custom design tokens for backgrounds, borders, and elevation states

**Styling**: Tailwind CSS with custom configuration
- Custom border radius values (lg: 9px, md: 6px, sm: 3px)
- Extended color palette for data visualization (6-color chart palette)
- Hover and active elevation utilities for interactive feedback
- Design guidelines emphasize scannable information architecture

**Routing**: Wouter for lightweight client-side routing

**State Management**: TanStack Query (React Query) for server state and API caching
- Custom query client configuration with no automatic refetching
- Infinite stale time for cached data
- Custom fetch wrapper with credentials support

**Key Components**:
- `ActivityHeatmap`: Visualizes user submission activity over 6 months using a GitHub-style heatmap
- `ProblemRecommendations`: Suggests problems based on weak tags and user rating
- `HandleComparison`: Compares statistics between two Codeforces users
- Charts built with Recharts library (PieChart, BarChart)

### Backend Architecture

**Runtime**: Node.js with Express server

**Development**: TypeScript with tsx for development execution

**Build Process**: 
- Frontend: Vite builds to `dist/public`
- Backend: esbuild bundles server to ESM format in `dist`

**Server Features**:
- Custom logging middleware for API requests with duration tracking
- Vite integration in development with HMR support
- Static file serving in production
- Error handling middleware with status code management

**Storage Interface**: Abstracted storage layer with in-memory implementation
- `IStorage` interface defines CRUD operations
- `MemStorage` class provides in-memory storage using Map
- User operations: getUser, getUserByUsername, createUser
- Designed for easy migration to persistent database

### Data Layer

**ORM**: Drizzle ORM configured for PostgreSQL
- Schema defined in `shared/schema.ts` for shared types
- Users table with UUID primary keys
- Zod integration for runtime validation via drizzle-zod
- Migration support with drizzle-kit

**Database**: PostgreSQL (via Neon serverless driver)
- Connection configured via `DATABASE_URL` environment variable
- Session storage using connect-pg-simple for Express sessions

**Schema Structure**:
- Users table with id (UUID), username (unique), and password fields
- Type-safe schema exports for Insert and Select operations
- Shared between client and server for consistent typing

### External Dependencies

**Third-Party APIs**:
- **Codeforces API**: Primary data source for user information, submissions, and problem data
  - `/api/user.info` - Fetch user profile information
  - `/api/user.status` - Get user submission history
  - `/api/problemset.problems` - Retrieve available problems
  - All API calls made directly from client-side components

**UI Libraries**:
- Radix UI primitives for accessible components (dialogs, dropdowns, tooltips, etc.)
- Recharts for data visualization
- Embla Carousel for carousel functionality
- Lucide React for icons

**Development Tools**:
- Replit-specific plugins for development banner and error modal
- Cartographer for code mapping in Replit environment

**Validation & Forms**:
- React Hook Form for form management
- Zod for schema validation
- @hookform/resolvers for integration

**Utility Libraries**:
- date-fns for date manipulation
- clsx and tailwind-merge (via cn utility) for className management
- class-variance-authority for component variants
- nanoid for ID generation

**Notable Architecture Decisions**:
- Client-side API fetching for Codeforces data (no backend proxy)
- Separation of concerns with shared types between client and server
- In-memory storage as default with database schema prepared for migration
- Design system codified in configuration files and guidelines document
- TypeScript path aliases for clean imports (@/, @shared/, @assets/)