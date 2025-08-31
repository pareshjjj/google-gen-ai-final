# ArtisanConnect

## Overview

ArtisanConnect is a comprehensive full-stack web application that empowers local artisans and craftspeople to digitally showcase their work and reach global markets. The platform leverages AI technology to analyze artisan content (images, audio, or text) and automatically generate professional product listings with compelling titles, descriptions, keywords, and marketing angles. Built as a modern single-page application with server-side rendering capabilities, it features user authentication, file upload processing, AI-powered content analysis, and marketplace functionality.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
The client-side is built using React with TypeScript and follows a component-based architecture. The application uses Wouter for client-side routing and TanStack Query for efficient data fetching and state management. The UI is constructed with shadcn/ui components built on top of Radix UI primitives, styled with Tailwind CSS using a custom design system with warm, artisan-friendly colors (terracotta primary, forest green secondary, golden yellow accent). The frontend implements a responsive design optimized for both desktop and mobile experiences.

### Backend Architecture  
The server is an Express.js application written in TypeScript that provides RESTful API endpoints. It follows a modular structure with separate files for routing, database operations, authentication, file uploads, and AI integrations. The server implements session-based authentication using Replit's OpenID Connect provider and includes middleware for request logging, error handling, and security. File uploads are handled with Multer for multipart form data processing.

### Database Design
The application uses PostgreSQL as the primary database with Drizzle ORM for type-safe database operations. The schema includes tables for user management (required for Replit Auth), session storage, product listings, and contact submissions. Products can store multiple media URLs (images, audio, video) and include AI-generated metadata like keywords, categories, and pricing suggestions. The database is configured to work with Neon's serverless PostgreSQL service.

### Authentication System
Authentication is implemented using Replit's OAuth 2.0/OpenID Connect flow with Passport.js strategy. The system maintains user sessions in PostgreSQL using connect-pg-simple for session storage. Users are automatically redirected through the OAuth flow, and user information is stored and retrieved from the database. The frontend implements route protection that redirects unauthenticated users to the login flow.

### AI Integration Architecture
The platform integrates with OpenAI's API to provide intelligent content analysis and generation. The AI system can process multiple input types (images, audio transcripts, text) and generate structured product data including titles, descriptions, keywords, pricing suggestions, and marketing angles. The AI assistant feature provides real-time chat functionality for marketing advice and business guidance. All AI interactions are properly typed with TypeScript interfaces for consistent data handling.

### File Processing Pipeline
File uploads support images, audio, and video formats with a 50MB size limit. Files are temporarily stored on the server filesystem and processed based on type - images are converted to base64 for AI analysis, audio files are transcribed, and all content is analyzed to generate product metadata. The system includes proper file type validation and cleanup mechanisms to prevent storage bloat.

### Build and Development Setup
The application uses Vite for frontend build tooling with React plugin and hot module replacement in development. The build process compiles the frontend to static assets and bundles the backend using esbuild for production deployment. Development includes TypeScript checking, path aliases for clean imports, and integration with Replit's development environment including error overlays and cartographer for debugging.

## External Dependencies

### Core Framework Dependencies
- **React 18**: Frontend UI library with hooks and modern React patterns
- **Express.js**: Node.js web framework for RESTful API development
- **TypeScript**: Type safety across both frontend and backend code
- **Vite**: Frontend build tool and development server with HMR

### Database and ORM
- **PostgreSQL**: Primary database (via Neon serverless)
- **Drizzle ORM**: Type-safe database operations with schema migrations
- **@neondatabase/serverless**: Neon's PostgreSQL adapter for serverless environments

### Authentication
- **Passport.js**: Authentication middleware for Express
- **openid-client**: OpenID Connect client for Replit OAuth integration
- **express-session**: Session management with PostgreSQL storage
- **connect-pg-simple**: PostgreSQL session store adapter

### UI and Styling
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens
- **Radix UI**: Headless UI components for accessibility and functionality
- **shadcn/ui**: Pre-built component library based on Radix UI
- **Lucide React**: Consistent icon library
- **Framer Motion**: Animation library for enhanced user interactions

### Data Management
- **TanStack Query**: Server state management with caching and synchronization
- **React Hook Form**: Performant form handling with validation
- **Zod**: Runtime type validation and schema definition

### AI and File Processing
- **OpenAI API**: AI content analysis and generation services
- **Multer**: Multipart file upload handling for Express
- **React Dropzone**: Drag-and-drop file upload interface

### Development and Build Tools
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Autoprefixer
- **tsx**: TypeScript execution for development server
- **Replit Plugins**: Development environment integration and debugging tools