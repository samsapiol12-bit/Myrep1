# YouTube Downloader Application

## Overview

This is a full-stack YouTube downloader application built with a modern web architecture. The application allows users to input YouTube URLs, fetch video information, select download formats (video or audio), and manage download progress. It features a clean, responsive UI with real-time download tracking and a comprehensive download history system.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for fast development and building
- **UI Components**: Shadcn/ui component library built on Radix UI primitives for accessible, customizable components
- **Styling**: Tailwind CSS with CSS variables for theming support (light/dark mode)
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **Build Tool**: Vite with custom configuration for development and production builds

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API with JSON responses
- **Request Handling**: Express middleware for JSON parsing, URL encoding, and request logging
- **Error Handling**: Centralized error handling middleware with proper HTTP status codes
- **Development**: Hot module replacement via Vite integration for seamless development

### Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Schema**: Two main tables - `downloads` for tracking download jobs and `video_info` for caching YouTube video metadata
- **Connection**: Neon Database serverless PostgreSQL connection
- **Migrations**: Drizzle Kit for schema management and migrations
- **Fallback**: In-memory storage implementation for development/testing scenarios

### External Service Integrations
- **YouTube Data Extraction**: yt-dlp integration for fetching video metadata and download URLs
- **Video Processing**: Format selection and quality options for both video and audio downloads
- **File Management**: Local file system storage for downloaded content with organized directory structure

### Key Architectural Decisions

**Monorepo Structure**: The application uses a monorepo approach with `client/`, `server/`, and `shared/` directories for code organization and type sharing between frontend and backend.

**Type Safety**: Comprehensive TypeScript usage across the entire stack with shared schema definitions using Zod for runtime validation and type inference.

**Real-time Updates**: Polling-based approach for download progress tracking using React Query's refetch intervals, providing near real-time status updates.

**Error Boundaries**: Robust error handling with toast notifications for user feedback and proper error propagation through the application layers.

**Responsive Design**: Mobile-first responsive design using Tailwind CSS breakpoints and flexible layouts.

**Theme System**: CSS custom properties-based theming system supporting light and dark modes with seamless switching.