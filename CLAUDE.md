# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 application using the App Router architecture. The project uses TypeScript, React 19, Tailwind CSS v4, and Yarn 4 as the package manager.

## Common Commands

```bash
# Development
yarn dev              # Start development server at http://localhost:3000

# Build
yarn build            # Build for production

# Production
yarn start            # Start production server

# Linting
yarn lint             # Run ESLint
```

## Architecture

### Tech Stack
- **Framework**: Next.js 16.1.6 with App Router
- **Language**: TypeScript 5 (strict mode enabled)
- **Styling**: Tailwind CSS v4 with PostCSS
- **Package Manager**: Yarn 4.9.3
- **Fonts**: Geist Sans and Geist Mono (Google Fonts via next/font)

### Project Structure
- **`app/`**: Next.js App Router directory
  - `layout.tsx`: Root layout with font configuration and metadata
  - `page.tsx`: Home page component
  - `globals.css`: Global styles with Tailwind directives
- **Path Aliases**: `@/*` maps to the project root (configured in tsconfig.json)

### TypeScript Configuration
- Target: ES2017
- Module: ESNext with bundler resolution
- JSX: react-jsx mode (React 19)
- Strict mode enabled with noEmit for type-checking only
