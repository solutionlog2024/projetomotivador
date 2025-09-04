# Overview

This is a full-stack web application built with a React frontend and Express.js backend. The project appears to be a slideshow presentation application called "Frases para Vencer na Vida" (Phrases to Win in Life), featuring motivational content with images and text slides. The application uses modern web technologies including TypeScript, Tailwind CSS, and shadcn/ui components for the frontend, with PostgreSQL and Drizzle ORM for data persistence.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18+ with TypeScript using Vite as the build tool
- **UI Library**: shadcn/ui components built on Radix UI primitives for consistent, accessible design
- **Styling**: Tailwind CSS with a custom design system using CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management and data fetching
- **Routing**: Wouter for lightweight client-side routing
- **Component Structure**: Modern React patterns with hooks and functional components

## Backend Architecture  
- **Framework**: Express.js with TypeScript for the REST API
- **Database Layer**: Drizzle ORM for type-safe database operations
- **Storage Interface**: Abstracted storage layer with in-memory implementation (MemStorage) that can be extended for database persistence
- **Development Setup**: Vite integration for hot module replacement during development

## Data Storage
- **Database**: PostgreSQL configured through Drizzle with migrations support
- **ORM**: Drizzle ORM provides type-safe queries and schema definitions
- **Connection**: Uses Neon Database serverless driver (@neondatabase/serverless)
- **Schema**: User authentication schema with username/password fields and UUID primary keys

## Application Features
- **Slideshow System**: Interactive presentation with navigation controls, keyboard shortcuts, and auto-advance functionality
- **Responsive Design**: Mobile-first approach with responsive layouts
- **Component Library**: Comprehensive UI component system including cards, dialogs, forms, navigation, and data display components

## Development Workflow
- **Build System**: Vite for fast development and optimized production builds
- **TypeScript**: Full TypeScript support with strict configuration
- **Hot Reload**: Development server with hot module replacement
- **Path Aliases**: Configured aliases for clean imports (@/, @shared/, @assets/)

# External Dependencies

## Core Framework Dependencies
- **React Ecosystem**: react, react-dom, @tanstack/react-query for state management
- **Build Tools**: vite, typescript, esbuild for bundling and compilation
- **Backend**: express for the web server framework

## UI and Styling
- **Component Library**: Complete shadcn/ui component set built on Radix UI primitives
- **Styling**: tailwindcss with postcss and autoprefixer for processing
- **Icons**: lucide-react for consistent iconography
- **Utilities**: class-variance-authority, clsx, tailwind-merge for dynamic styling

## Database and Storage
- **ORM**: drizzle-orm with drizzle-kit for migrations and schema management  
- **Database Driver**: @neondatabase/serverless for PostgreSQL connectivity
- **Validation**: drizzle-zod for schema validation integration

## Development and Deployment
- **Replit Integration**: @replit/vite-plugin-runtime-error-modal and @replit/vite-plugin-cartographer for development experience
- **Session Management**: connect-pg-simple for PostgreSQL session storage
- **Utilities**: date-fns for date manipulation, nanoid for ID generation

## Additional Features
- **Routing**: wouter for lightweight client-side routing
- **Forms**: @hookform/resolvers for form validation
- **Carousels**: embla-carousel-react for interactive slideshow components
- **Command Interface**: cmdk for command palette functionality