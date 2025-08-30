# Overview

This is a full-stack web application for tracking student progress in an educational setting. The system allows teachers to manage students and record various types of educational entries (quizzes, assignments, observations, tests, and notes) across different academic sections (vocabulary, reading, writing, summaries, and general notes). Built with React, Express, and PostgreSQL, it provides a comprehensive dashboard for monitoring student performance and maintaining educational records.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **UI Framework**: shadcn/ui components built on top of Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: TanStack React Query for server state management
- **Routing**: Wouter for client-side routing
- **Form Handling**: React Hook Form with Zod validation resolvers

## Backend Architecture
- **Framework**: Express.js with TypeScript
- **API Design**: RESTful API with structured routes for students and entries
- **Development Setup**: Vite integration for hot module replacement in development
- **Error Handling**: Centralized error handling middleware with structured error responses
- **Request Logging**: Custom middleware for API request logging and performance monitoring

## Data Storage Solutions
- **Database**: PostgreSQL configured for production use
- **ORM**: Drizzle ORM with Zod schema validation
- **Connection**: Neon Database serverless driver for PostgreSQL connections
- **Migrations**: Drizzle Kit for database schema management and migrations
- **Development Fallback**: In-memory storage implementation for development/testing scenarios

## Database Schema Design
- **Students Table**: Core student information with UUID primary keys, names, optional student IDs, and notes
- **Entries Table**: Educational records linked to students with sections (vocabulary, reading, writing, summaries, notes), types (quiz, assignment, observation, test, note), scores, tags, and timestamps
- **Relationships**: Foreign key constraints with cascade deletion to maintain data integrity

## Authentication and Authorization
- **Current State**: No authentication system implemented
- **Session Management**: Basic session infrastructure present via connect-pg-simple but not actively used
- **Security**: Standard Express security headers and CORS configuration

## Development and Build Process
- **Monorepo Structure**: Client and server code in same repository with shared schema definitions
- **Build Pipeline**: Separate build processes for client (Vite) and server (esbuild)
- **Development Mode**: Integrated Vite dev server with Express for seamless full-stack development
- **TypeScript Configuration**: Shared TypeScript configuration with path mapping for clean imports

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting for production database
- **Drizzle ORM**: Type-safe database operations and schema management
- **connect-pg-simple**: PostgreSQL session store for Express sessions

## UI and Styling Libraries
- **Radix UI**: Comprehensive set of accessible, unstyled UI components
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Lucide React**: Icon library for consistent iconography
- **shadcn/ui**: Pre-built component library built on Radix UI primitives

## Development and Build Tools
- **Vite**: Fast build tool and development server with React plugin
- **esbuild**: Fast JavaScript bundler for server-side code
- **TanStack React Query**: Server state management and caching
- **Wouter**: Lightweight client-side routing solution
- **React Hook Form**: Form state management and validation
- **Zod**: Runtime type validation and schema definition
- **date-fns**: Date manipulation and formatting utilities

## Development Environment
- **Replit Integration**: Custom Replit plugins for development environment optimization
- **Runtime Error Handling**: Development-specific error overlay for debugging
- **TypeScript Support**: Full TypeScript integration across client and server code