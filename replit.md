# $TRUST Allocation Checker

## Overview

This is a React-based web application for calculating $TRUST token allocations in the cryptocurrency/blockchain space. The application allows users to input their wallet address, IQ points, NFT holdings, and Discord role to calculate their token allocation based on complex multiplier formulas. It features a clean, utility-focused design system inspired by Linear and Notion, with both dark and light mode support.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **React SPA with TypeScript**: Built using Vite for fast development and optimized production builds
- **Component-Based Design**: Modular React components following the container/presentational pattern
- **Routing**: Client-side routing using Wouter for lightweight navigation
- **State Management**: Local React state with React Query for server state management
- **Styling**: Tailwind CSS with custom design tokens and shadcn/ui component library

### UI Design System
- **Design Philosophy**: Utility-focused approach prioritizing accuracy and clarity for financial tools
- **Component Library**: Custom implementation based on Radix UI primitives with shadcn/ui
- **Theme System**: CSS custom properties supporting both light and dark modes
- **Typography**: Inter font family via Google Fonts CDN
- **Color Palette**: Professional color scheme with trust-themed green primary color
- **Layout**: Single-column, card-based layout with consistent spacing primitives

### Backend Architecture
- **Express.js Server**: RESTful API server with TypeScript
- **Database Layer**: Drizzle ORM with PostgreSQL database schema
- **Storage Interface**: Abstracted storage layer supporting both in-memory and database implementations
- **Development Setup**: Hot-reload development environment with Vite integration

### Data Model
- **User Schema**: Basic user management with username/password authentication
- **Calculation Logic**: Complex NFT multiplier calculations based on rarity, quantity, and total supply
- **Allocation Formula**: Multi-factor calculation including IQ points, NFT multipliers, Discord roles, and conversion ratios

### Key Features
- **Wallet Address Validation**: Ethereum address format validation
- **IQ Points Input**: Numeric input with validation and formatting
- **NFT Selection**: Multi-rarity NFT selection with quantity inputs and multiplier calculations
- **Conversion Options**: Platform vs. personal ratio selection for IQ-to-TRUST conversion
- **Discord Integration**: Role-based allocation bonuses
- **Real-time Calculation**: Dynamic allocation calculation with detailed breakdown

### Build and Deployment
- **Development**: Local development with hot-reload and error overlay
- **Production Build**: Optimized builds with Vite bundling
- **Type Safety**: Full TypeScript coverage across frontend and backend
- **Code Quality**: ESM modules, strict TypeScript configuration

## External Dependencies

### Database
- **PostgreSQL**: Primary database for production use
- **Neon Database**: Cloud PostgreSQL provider via @neondatabase/serverless
- **Drizzle ORM**: Type-safe database operations and schema management

### UI Framework
- **React**: Core frontend framework with TypeScript support
- **Radix UI**: Unstyled, accessible UI primitives for complex components
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Icon library for consistent iconography

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type safety across the entire stack
- **React Query**: Server state management and caching
- **Wouter**: Lightweight client-side routing

### Authentication & Session Management
- **Express Session**: Session management with PostgreSQL store via connect-pg-simple
- **Form Handling**: React Hook Form with Zod validation resolvers

### External Services
- **Google Fonts**: Typography loading via CDN
- **Replit Integration**: Development environment integration with runtime error handling