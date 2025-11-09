# Mohd Maaz - Data Analyst Portfolio

## Overview

This is a personal portfolio website for Mohd Maaz, a Data Analyst and AI Engineer. The application is a modern, single-page portfolio showcasing professional experience, skills, projects, education, and contact information. Built with a focus on clean design and data visualization aesthetics, it features a responsive layout with light/dark theme support.

The portfolio presents Mohd Maaz's expertise in data analysis, Python programming, SQL, data visualization tools (Power BI, Tableau), and machine learning. It includes sections for hero introduction, about/education, technical and soft skills, project portfolio, and contact form.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18+ with TypeScript, using functional components and hooks pattern throughout.

**Routing**: Wouter (lightweight client-side routing library) - single route application with smooth scrolling navigation to sections.

**State Management**: 
- React Context API for theme management (light/dark mode)
- Local component state with useState hooks
- No global state management library needed due to simple application scope

**UI Component Library**: Shadcn/ui (Radix UI primitives) with custom styling
- Component system based on "new-york" style variant
- Full suite of accessible components (accordion, dialog, dropdown, toast, etc.)
- Heavily customized with Tailwind utility classes

**Styling Approach**:
- Tailwind CSS with custom configuration and CSS variables for theming
- Design system based on HSL color values for easy theme switching
- Custom utility classes for hover/active states (`hover-elevate`, `active-elevate-2`)
- Inter font family from Google Fonts as primary typeface

**Theme System**:
- CSS custom properties defined in `index.css` for light/dark modes
- ThemeProvider component manages theme state and localStorage persistence
- Color palette: Sky Blue (#0ea5e9) primary, Indigo (#6366f1) secondary/accent
- Dark mode uses Deep Navy (#0f172a) background with adjusted accent colors

### Backend Architecture

**Server Framework**: Express.js with TypeScript
- Minimal API surface - currently serves static frontend only
- JSON body parsing with raw body access for potential webhook integrations
- Custom logging middleware for API request tracking

**Development Environment**:
- Vite dev server in middleware mode for HMR (Hot Module Replacement)
- Custom Replit integration plugins for development banner and cartographer
- Runtime error overlay for improved DX

**Build Process**:
- Vite builds React frontend to `dist/public`
- esbuild bundles Express server to `dist/index.js`
- Separate TypeScript compilation checking via `tsc`

**Module System**: ES Modules throughout (type: "module" in package.json)

### Data Storage Solutions

**Database**: PostgreSQL (via Neon serverless driver)
- Configured but minimal usage in current implementation
- Drizzle ORM for type-safe database operations
- Schema defines basic user table structure (id, username, password)

**In-Memory Storage**: MemStorage class implements IStorage interface
- Temporary user storage using Map data structure
- Used as fallback/development storage layer
- CRUD operations: getUser, getUserByUsername, createUser

**Schema Management**:
- Drizzle Kit for migrations (output to `/migrations` directory)
- Zod integration for runtime schema validation
- Type inference from database schema to TypeScript types

**Current State**: Database infrastructure is provisioned but not actively used in the portfolio application. The app is primarily static with no authentication or user data persistence requirements.

### Path Aliases and Module Resolution

**Configured Aliases**:
- `@/*` → `client/src/*` (frontend components, pages, utilities)
- `@shared/*` → `shared/*` (shared types and schemas)
- `@assets/*` → `attached_assets/*` (static assets)

**TypeScript Configuration**: Bundler module resolution with allowImportingTsExtensions for `.ts`/`.tsx` imports.

## External Dependencies

### UI and Component Libraries
- **Radix UI**: Comprehensive collection of accessible, unstyled React primitives (@radix-ui/react-*)
- **Shadcn/ui**: Pre-built component system built on Radix UI with Tailwind styling
- **Lucide React**: Icon library used throughout the interface
- **class-variance-authority**: Utility for creating variant-based component APIs
- **cmdk**: Command menu component (included but not visibly used)

### Data and Forms
- **React Hook Form**: Form state management (@hookform/resolvers for validation)
- **Zod**: Schema validation library
- **Drizzle Zod**: Integration between Drizzle ORM and Zod schemas

### Styling
- **Tailwind CSS**: Utility-first CSS framework
- **clsx & tailwind-merge**: Conditional className composition utilities
- **PostCSS & Autoprefixer**: CSS processing pipeline

### State Management and Data Fetching
- **TanStack Query (React Query)**: Server state management and caching
- **Wouter**: Lightweight routing library

### Date and Time
- **date-fns**: Modern date utility library

### Development and Build Tools
- **Vite**: Frontend build tool and dev server
- **esbuild**: Fast JavaScript bundler for server code
- **tsx**: TypeScript execution engine for development
- **TypeScript**: Type system and compiler

### Database and Backend
- **@neondatabase/serverless**: Serverless PostgreSQL driver for Neon
- **Drizzle ORM**: Type-safe ORM for SQL databases
- **Express.js**: Web application framework
- **connect-pg-simple**: PostgreSQL session store (included but not actively used)

### Replit-Specific Integrations
- **@replit/vite-plugin-runtime-error-modal**: Error overlay for development
- **@replit/vite-plugin-cartographer**: Development tooling
- **@replit/vite-plugin-dev-banner**: Development environment banner

### Carousel and Embeds
- **embla-carousel-react**: Carousel component library (included but not visibly used in main pages)

### Notable Design Decisions

**Why Shadcn/ui over Material-UI or Chakra**: Provides unstyled, accessible primitives that allow complete design control while maintaining accessibility. Aligns with the minimalist, data-focused aesthetic defined in design guidelines.

**Why Wouter over React Router**: Lightweight routing solution (~1.3KB) suitable for simple single-page applications with section-based navigation. The portfolio doesn't require complex routing features.

**Why Drizzle over Prisma**: Type-safe ORM with better performance characteristics and SQL-like syntax. Lightweight and works well with serverless PostgreSQL (Neon).

**Why TanStack Query**: Provides robust caching, background refetching, and optimistic updates for future API integrations, despite current minimal backend usage.

**In-memory storage rationale**: The portfolio application doesn't currently require persistent user data. Database infrastructure is provisioned for potential future features (admin panel, analytics, contact form submissions).