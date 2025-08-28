# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the HubSpot MCP (Model Context Protocol) Server, a TypeScript-based server that provides AI clients with tools and prompts for interacting with HubSpot's CRM API. The server implements the MCP standard to enable seamless HubSpot integration.

## Build and Development Commands

```bash
# Build the project (cleans and compiles TypeScript)
npm run build

# Clean build artifacts
npm run clean

# Start the server
npm start

# Lint code
npm run lint

# Fix lint issues
npm run lint:fix

# Format code
npm run format

# Check formatting
npm run format:check

# Prepare for publication (build + make executable)
npm run prepare
```

## Architecture

### Core Components

- **Entry Point**: `dist/index.js` - Main MCP server setup with handlers for tools and prompts
- **Tool System**: Registry-based architecture where tools extend `BaseTool` and auto-register via `toolsRegistry.js`
- **Prompt System**: Similar registry pattern for prompts via `promptsRegistry.js`
- **HubSpot Client**: `utils/client.js` - HTTP client for HubSpot API with authentication

### Tool Categories

Tools are organized by HubSpot API functionality:
- **OAuth**: User authentication and details
- **Objects**: CRUD operations for CRM records (contacts, companies, deals, etc.)
- **Properties**: Manage custom and standard properties
- **Associations**: Link records across object types
- **Engagements**: Create and manage notes/tasks
- **Workflows**: Access workflow information
- **Links**: Generate HubSpot UI URLs and feedback links

### Key Patterns

1. **Tool Registration**: All tools extend `BaseTool` and are auto-registered in `toolsRegistry.js`
2. **Schema Validation**: Tools use Zod schemas for input validation
3. **Error Handling**: Consistent error responses with `isError` flag
4. **HTTP Client**: Centralized HubSpot API client with Bearer token auth

## Environment Configuration

Required environment variable:
- `PRIVATE_APP_ACCESS_TOKEN` - HubSpot Private App access token (or legacy `HUBSPOT_ACCESS_TOKEN`)

## Development Notes

- The project compiles TypeScript to the `dist/` directory
- Source files are not present in this repository (only compiled JS)
- Tools must implement the abstract `process()` method from `BaseTool`
- The server uses stdio transport for MCP communication
- All API requests include User-Agent header with app name/version