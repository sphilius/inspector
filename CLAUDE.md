# MCP Inspector Development Guide for AI Assistants

**Version:** 0.13.0
**Updated:** 2025-11-16

This guide provides comprehensive information about the MCP Inspector codebase for AI coding assistants like Claude Code. It covers architecture, development workflows, testing, conventions, and common tasks.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Workspace Structure](#workspace-structure)
4. [Build Commands](#build-commands)
5. [Development Workflow](#development-workflow)
6. [Code Style Guidelines](#code-style-guidelines)
7. [Testing](#testing)
8. [Key Files Reference](#key-files-reference)
9. [Common Tasks](#common-tasks)
10. [Known Issues & TODOs](#known-issues--todos)
11. [Troubleshooting](#troubleshooting)

---

## Project Overview

**Purpose:** The MCP Inspector is a developer tool for testing and debugging MCP (Model Context Protocol) servers.

**Components:**
- **Client (MCPI):** React-based web UI for interactive testing (port 6274)
- **Server (MCPP):** Express-based proxy server for protocol bridging (port 6277)
- **CLI:** Command-line interface for scripting and automation

**Supported Transports:**
- **stdio:** Local process communication via stdin/stdout
- **SSE:** Server-Sent Events (deprecated, use streamable-http)
- **streamable-http:** Modern HTTP-based streaming (recommended)

**Key Features:**
- Tool testing with dynamic forms
- Resource exploration with pagination
- Prompt management and sampling
- OAuth 2.0 PKCE authentication
- Configuration export to mcp.json format
- CLI mode for CI/CD integration

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                 Browser Client (Port 6274)                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │         React UI (Client Workspace)                │     │
│  │  Components: Sidebar, ToolsTab, ResourcesTab, etc. │     │
│  │  Hook: useConnection (manages MCP connections)     │     │
│  │  Auth: OAuth 2.0 PKCE + Bearer Token               │     │
│  └──────────────────┬─────────────────────────────────┘     │
└────────────────────┼───────────────────────────────────────┘
                     │ HTTP/WebSocket/SSE
                     ▼
┌─────────────────────────────────────────────────────────────┐
│            MCP Proxy Server (Port 6277)                      │
│  ┌────────────────────────────────────────────────────┐     │
│  │  Express Routes: /mcp, /stdio, /sse, /health       │     │
│  │  Session Management: Map<sessionId, Transport>     │     │
│  │  mcpProxy: Bidirectional message relay             │     │
│  └──────────────────┬─────────────────────────────────┘     │
└────────────────────┼───────────────────────────────────────┘
                     │ stdio/SSE/streamable-http
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   Target MCP Server                          │
│         (Tools, Resources, Prompts, Sampling)                │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

**Connection Establishment:**
1. User configures connection in Sidebar (transport type, command/URL, auth)
2. `useConnection` hook sends connection request to proxy server
3. Proxy creates appropriate transport to target MCP server
4. `mcpProxy` establishes bidirectional message relay
5. Client receives server capabilities (tools, resources, prompts)

**Request/Response:**
1. UI component initiates action (e.g., call tool)
2. `makeRequest` creates JSON-RPC request
3. Request sent to proxy server
4. Proxy forwards to MCP server
5. Server responds
6. Proxy relays response to client
7. UI updates and logs in history

---

## Workspace Structure

The project is a **monorepo** managed with npm workspaces:

```
/home/user/inspector/
├── client/                   # React web UI workspace
│   ├── src/
│   │   ├── components/      # React components
│   │   │   ├── __tests__/   # Component tests
│   │   │   └── ui/          # shadcn/ui components
│   │   ├── lib/
│   │   │   ├── hooks/       # useConnection, useAuthDebugger
│   │   │   ├── auth.ts      # OAuth provider
│   │   │   └── constants.ts # Config constants
│   │   ├── utils/           # Utility functions
│   │   │   └── __tests__/   # Utility tests
│   │   ├── App.tsx          # Main app component
│   │   └── main.tsx         # React entry point
│   ├── bin/
│   │   ├── client.js        # Client startup script
│   │   └── start.js         # Auto-open browser script
│   ├── vite.config.ts       # Vite configuration
│   ├── jest.config.cjs      # Jest test config
│   ├── eslint.config.js     # ESLint config
│   ├── tailwind.config.js   # Tailwind CSS config
│   └── package.json         # Client dependencies
├── server/                   # Express proxy server workspace
│   ├── src/
│   │   ├── index.ts         # Main server (418 lines)
│   │   └── mcpProxy.ts      # Message relay (64 lines)
│   ├── tsconfig.json        # TypeScript config
│   └── package.json         # Server dependencies
├── cli/                      # CLI workspace
│   ├── src/
│   │   ├── cli.ts           # CLI entry point (254 lines)
│   │   ├── transport.ts     # Transport creation
│   │   ├── error-handler.ts # Error handling
│   │   └── client/          # MCP client wrappers
│   ├── scripts/
│   │   ├── cli-tests.js     # Integration tests
│   │   └── make-executable.js
│   └── package.json         # CLI dependencies
├── .github/workflows/        # CI/CD
│   └── main.yml             # GitHub Actions workflow
├── CLAUDE.md                # This file
├── UPDATES.md               # Status report
├── README.md                # Main documentation
├── CONTRIBUTING.md          # Contribution guide
├── sample-config.json       # Example config
└── package.json             # Root workspace config
```

### Package Names

- Root: `@modelcontextprotocol/inspector`
- Client: `@modelcontextprotocol/inspector-client`
- Server: `@modelcontextprotocol/inspector-server`
- CLI: `@modelcontextprotocol/inspector-cli`

---

## Build Commands

### Installation

```bash
# Install all dependencies (run this first!)
npm install
```

### Building

```bash
# Build everything (server → client → CLI)
npm run build

# Build individual workspaces
npm run build-server
npm run build-client
npm run build-cli

# Clean build (removes node_modules and reinstalls)
npm run clean
```

### Development

```bash
# Start dev mode with hot reload (Linux/Mac)
npm run dev

# Start dev mode (Windows)
npm run dev:windows

# Run production build locally
npm run build
npm start
```

### Testing

```bash
# Run all tests (prettier + client tests)
npm test

# Run CLI integration tests
npm run test-cli

# Lint client code
cd client && npm run lint
```

### Code Formatting

```bash
# Auto-format all code
npm run prettier-fix

# Check formatting (CI)
npm run prettier-check
```

### Running Locally

```bash
# Start production mode
npm start

# Custom ports
CLIENT_PORT=8080 SERVER_PORT=9000 npm start

# Disable auto-open browser
MCP_AUTO_OPEN_ENABLED=false npm start
```

### Running with npx

```bash
# UI mode
npx @modelcontextprotocol/inspector

# Test a local MCP server
npx @modelcontextprotocol/inspector node build/index.js

# CLI mode
npx @modelcontextprotocol/inspector --cli node build/index.js
```

---

## Development Workflow

### Setting Up Development Environment

1. **Clone and install:**
   ```bash
   git clone https://github.com/modelcontextprotocol/inspector.git
   cd inspector
   npm install
   ```

2. **Start development mode:**
   ```bash
   npm run dev
   ```
   This starts:
   - Client dev server on http://localhost:6274 (with HMR)
   - Server dev server on http://localhost:6277 (with watch mode)

3. **Make changes:**
   - Client: Edit files in `client/src/`, browser auto-reloads
   - Server: Edit files in `server/src/`, server auto-restarts
   - CLI: Edit files in `cli/src/`, rebuild with `npm run build-cli`

4. **Test changes:**
   ```bash
   npm test                    # Run tests
   npm run prettier-fix        # Format code
   cd client && npm run lint   # Lint
   ```

5. **Build for production:**
   ```bash
   npm run build
   npm start
   ```

### Making Changes

**For Client Changes:**
1. Edit React components in `client/src/components/`
2. Update hooks in `client/src/lib/hooks/`
3. Add utilities to `client/src/utils/`
4. Test with `cd client && npm test`
5. Ensure Prettier formatting: `npm run prettier-fix`

**For Server Changes:**
1. Edit `server/src/index.ts` for routes/endpoints
2. Edit `server/src/mcpProxy.ts` for message relay logic
3. Test manually via client UI
4. Consider adding unit tests (currently missing)

**For CLI Changes:**
1. Edit `cli/src/cli.ts` for CLI logic
2. Update `cli/src/transport.ts` for transport handling
3. Test with `npm run test-cli`
4. Rebuild: `npm run build-cli`

### Git Workflow

1. **Create feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make changes and commit:**
   ```bash
   git add .
   git commit -m "feat: description of change"
   ```

3. **Run checks before pushing:**
   ```bash
   npm run prettier-check
   npm test
   npm run build
   ```

4. **Push and create PR:**
   ```bash
   git push origin feature/your-feature-name
   ```

### Commit Message Conventions

Follow conventional commits:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Formatting changes
- `refactor:` Code refactoring
- `test:` Test changes
- `chore:` Build/tooling changes

---

## Code Style Guidelines

### General Principles

- **TypeScript:** Use proper type annotations, avoid `any`
- **ES Modules:** Use `import/export`, not CommonJS `require`
- **Async/Await:** Use for async operations, avoid raw Promises
- **Error Handling:** Use try/catch blocks with proper error types
- **Single Responsibility:** Keep functions and components focused
- **Immutability:** Prefer const, avoid mutations

### Naming Conventions

```typescript
// Variables and functions: camelCase
const serverUrl = "http://localhost:6277";
function connectToServer() { }

// React components: PascalCase
function ToolsTab() { }
interface ServerConfig { }
type TransportType = "stdio" | "sse" | "streamable-http";

// Files: kebab-case
// components/tools-tab.tsx
// lib/hooks/use-connection.ts
// utils/json-utils.ts

// Constants: UPPER_SNAKE_CASE (for true constants)
const DEFAULT_TIMEOUT = 10000;
const MCP_PROTOCOL_VERSION = "2024-11-05";
```

### TypeScript Guidelines

```typescript
// ✅ Good: Explicit types
interface ConnectionConfig {
  transport: "stdio" | "sse" | "streamable-http";
  serverUrl?: string;
  serverCommand?: string;
  serverArgs?: string[];
}

function connect(config: ConnectionConfig): Promise<void> {
  // ...
}

// ❌ Bad: Using 'any'
function connect(config: any) {
  // ...
}

// ✅ Good: Type inference is fine for simple cases
const count = 5; // inferred as number
const items = ["a", "b"]; // inferred as string[]

// ✅ Good: Use generics when appropriate
function makeRequest<T>(method: string): Promise<T> {
  // ...
}
```

### React Component Patterns

```typescript
// ✅ Good: Functional component with TypeScript
interface ToolsTabProps {
  tools: Tool[];
  onCallTool: (name: string, args: unknown) => void;
}

export function ToolsTab({ tools, onCallTool }: ToolsTabProps) {
  const [selectedTool, setSelectedTool] = useState<string | null>(null);

  useEffect(() => {
    // Effect logic
  }, [/* dependencies */]);

  return (
    <div className="tools-container">
      {/* JSX */}
    </div>
  );
}

// ❌ Bad: Class components (not used in this project)
class ToolsTab extends React.Component {
  // Don't use this pattern
}
```

### Async/Await Patterns

```typescript
// ✅ Good: Async/await with error handling
async function callTool(name: string, args: unknown) {
  try {
    const result = await client.callTool({ name, arguments: args });
    return result;
  } catch (error) {
    console.error("Failed to call tool:", error);
    throw error;
  }
}

// ❌ Bad: Raw promises
function callTool(name: string, args: unknown) {
  return client.callTool({ name, arguments: args })
    .then(result => result)
    .catch(error => {
      console.error(error);
      throw error;
    });
}
```

### CSS/Tailwind Guidelines

```typescript
// ✅ Good: Tailwind classes in components
<div className="flex flex-col gap-4 p-6 bg-background">
  <Button variant="outline" size="sm">
    Connect
  </Button>
</div>

// Use shadcn/ui components from components/ui/
import { Button } from "@/components/ui/button";
import { Card } from "@/components/ui/card";

// ❌ Bad: Inline styles (avoid unless necessary)
<div style={{ display: "flex", padding: "24px" }}>
```

### Error Handling

```typescript
// ✅ Good: Specific error handling
try {
  await connectToServer(config);
} catch (error) {
  if (error instanceof ConnectionError) {
    console.error("Connection failed:", error.message);
    showErrorNotification("Cannot connect to server");
  } else if (error instanceof TimeoutError) {
    console.error("Connection timeout:", error.message);
    showErrorNotification("Connection timed out");
  } else {
    console.error("Unexpected error:", error);
    showErrorNotification("An unexpected error occurred");
  }
}

// ❌ Bad: Generic catch-all
try {
  await connectToServer(config);
} catch (error) {
  console.log("Error:", error); // Too generic
}
```

### Import Organization

```typescript
// Order:
// 1. External libraries
import { useState, useEffect } from "react";
import { Client } from "@modelcontextprotocol/sdk/client/index.js";

// 2. Internal modules
import { useConnection } from "@/lib/hooks/useConnection";
import { Button } from "@/components/ui/button";

// 3. Types
import type { Tool, Resource } from "@/types";

// 4. Styles (if needed)
import "./styles.css";
```

### File Organization

```typescript
// Component file structure:
// 1. Imports
// 2. Types/Interfaces
// 3. Constants
// 4. Component
// 5. Helper functions
// 6. Export

// Example:
import { useState } from "react";
import { Button } from "@/components/ui/button";

interface ToolsTabProps {
  tools: Tool[];
}

const DEFAULT_PAGE_SIZE = 10;

export function ToolsTab({ tools }: ToolsTabProps) {
  // Component logic
}

function formatToolName(name: string): string {
  // Helper function
}
```

### Comments

```typescript
// ✅ Good: Explain WHY, not WHAT
// Reset timeout on progress to allow long-running operations
if (resetOnProgress) {
  clearTimeout(timeoutId);
}

// ✅ Good: Document complex logic
/**
 * Establishes connection to MCP server using specified transport.
 * Handles authentication, session management, and reconnection.
 */
async function connect(config: ConnectionConfig): Promise<void> {
  // ...
}

// ❌ Bad: Obvious comments
// Increment counter
counter++;

// Set name to "test"
const name = "test";
```

---

## Testing

### Client Tests (Jest + React Testing Library)

**Location:** `client/src/components/__tests__/`, `client/src/lib/hooks/__tests__/`, `client/src/utils/__tests__/`

**Run tests:**
```bash
npm test
# or
cd client && npm test
```

**Test files:**
- `AuthDebugger.test.tsx` - OAuth debugging component
- `DynamicJsonForm.test.tsx` - Dynamic form generation
- `Sidebar.test.tsx` - Connection sidebar
- `ToolsTab.test.tsx` - Tools testing tab
- `samplingRequest.test.tsx` - Sampling request handling
- `samplingTab.test.tsx` - Sampling UI tab
- `useConnection.test.tsx` - Connection hook
- `escapeUnicode.test.ts` - Unicode escaping
- `jsonUtils.test.ts` - JSON utilities
- `schemaUtils.test.ts` - JSON schema utilities

**Writing tests:**
```typescript
// Example component test
import { render, screen, fireEvent } from "@testing-library/react";
import { ToolsTab } from "../ToolsTab";

describe("ToolsTab", () => {
  it("renders tools list", () => {
    const tools = [{ name: "test-tool", description: "Test" }];
    render(<ToolsTab tools={tools} onCallTool={() => {}} />);

    expect(screen.getByText("test-tool")).toBeInTheDocument();
  });

  it("calls tool when clicked", () => {
    const onCallTool = jest.fn();
    const tools = [{ name: "test-tool", description: "Test" }];
    render(<ToolsTab tools={tools} onCallTool={onCallTool} />);

    fireEvent.click(screen.getByText("Call"));
    expect(onCallTool).toHaveBeenCalledWith("test-tool", {});
  });
});
```

### CLI Tests (Integration)

**Location:** `cli/scripts/cli-tests.js`

**Run tests:**
```bash
npm run test-cli
```

**Coverage:**
- Basic CLI mode
- Environment variables (including edge cases)
- Config file loading
- Tool operations (list, call)
- Resource operations (list, read)
- Prompt operations (list, get)
- Logging level configuration
- Error handling

### Server Tests

**Status:** ❌ No tests currently

**TODO:** Add unit tests for:
- Session management
- Route handlers (/mcp, /stdio, /sse)
- Header passthrough
- Transport lifecycle
- Error handling

**Recommendation:**
```bash
# Create server test directory
mkdir -p server/src/__tests__

# Add Jest config to server/package.json
# Write tests for index.ts and mcpProxy.ts
```

### CI/CD Testing

**GitHub Actions:** `.github/workflows/main.yml`

Runs on every push and PR:
1. Prettier formatting check
2. ESLint linting (client)
3. Jest tests (client)
4. Build validation (all workspaces)
5. Publish on release

---

## Key Files Reference

### Critical Files to Understand

#### `client/src/App.tsx` (862 lines)
**Purpose:** Main application component, orchestrates all functionality

**Key responsibilities:**
- State management for resources, prompts, tools
- Connection management via useConnection hook
- Request/response history tracking
- OAuth authentication flow
- Sampling request handling
- Tab coordination

**Important state:**
```typescript
const [resources, setResources] = useState<Resource[]>([]);
const [prompts, setPrompts] = useState<Prompt[]>([]);
const [tools, setTools] = useState<Tool[]>([]);
const [history, setHistory] = useState<HistoryItem[]>([]);
const [samplingRequests, setSamplingRequests] = useState<SamplingRequest[]>([]);
```

#### `client/src/lib/hooks/useConnection.ts` (514 lines)
**Purpose:** Custom React hook for MCP connection management

**Key features:**
- Creates transport connections (stdio, SSE, streamable-http)
- Handles authentication (OAuth, bearer token)
- Manages request/response lifecycle
- Implements timeout and progress handling
- Provides makeRequest function for JSON-RPC calls

**Important functions:**
```typescript
function useConnection(): {
  connect: (config: ConnectionConfig) => Promise<void>;
  disconnect: () => void;
  makeRequest: (method: string, params?: unknown) => Promise<unknown>;
  isConnected: boolean;
  capabilities: ServerCapabilities;
}
```

**TODO (line 376):** Make reconnection options configurable

#### `client/src/components/Sidebar.tsx` (27,982 bytes)
**Purpose:** Connection configuration and control panel

**Features:**
- Transport selection (stdio, SSE, streamable-http)
- Server command/URL input
- Environment variable editor
- Authentication configuration
- Connection status display
- Configuration export (Server Entry, Servers File)

#### `server/src/index.ts` (418 lines)
**Purpose:** Express server with MCP proxy routes

**Key routes:**
```typescript
// Streamable HTTP transport
GET  /mcp         - Initialize connection
POST /mcp         - Send messages
DELETE /mcp       - Disconnect (cleanup session)

// Stdio transport
POST /stdio       - Start stdio server process

// SSE transport (deprecated)
GET  /sse         - SSE connection
POST /message     - Send message via SSE

// Utility
GET  /health      - Health check
GET  /config      - Get configuration
```

**Session management:**
```typescript
const transports = new Map<string, Transport>();
// Key: sessionId, Value: Transport instance
```

**Important:** Lines 326+ have SSE deprecation warning

#### `server/src/mcpProxy.ts` (64 lines)
**Purpose:** Bidirectional message relay between client and server

**Function:**
```typescript
export function mcpProxy(
  clientTransport: Transport,
  serverTransport: Transport
): void {
  // Forward messages from client to server
  clientTransport.onmessage = (message) => {
    serverTransport.send(message);
  };

  // Forward messages from server to client
  serverTransport.onmessage = (message) => {
    clientTransport.send(message);
  };

  // Handle errors and cleanup
}
```

#### `cli/src/cli.ts` (254 lines)
**Purpose:** CLI entry point with command parsing

**Supported methods:**
- `tools/list` - List available tools
- `tools/call` - Call a tool with arguments
- `resources/list` - List resources
- `resources/read` - Read resource content
- `resources/templates/list` - List resource templates
- `prompts/list` - List prompts
- `prompts/get` - Get prompt with arguments
- `logging/setLevel` - Set logging level

**Limitation:** Only supports stdio and SSE, NOT streamable-http (see `cli/src/transport.ts:10`)

#### `cli/src/transport.ts`
**Purpose:** Transport creation for CLI

**TODO (line 10):** Add streamable-http support

#### Configuration Files

**`package.json` (root)**
- Workspace configuration
- Build scripts
- Dependencies
- Bin entry point: `mcp-inspector`

**`client/vite.config.ts`**
- Vite build configuration
- React plugin
- Path alias: `@/` → `src/`
- Port: 6274

**`client/jest.config.cjs`**
- Jest test configuration
- ts-jest preset
- jsdom environment
- Coverage excludes

**`client/tailwind.config.js`**
- Tailwind CSS configuration
- shadcn/ui integration
- Custom theme colors

**`sample-config.json`**
- Example mcp.json configuration
- Shows server configuration format

---

## Common Tasks

### Adding a New UI Component

1. **Create component file:**
   ```bash
   touch client/src/components/my-component.tsx
   ```

2. **Write component:**
   ```typescript
   // client/src/components/my-component.tsx
   interface MyComponentProps {
     title: string;
   }

   export function MyComponent({ title }: MyComponentProps) {
     return <div>{title}</div>;
   }
   ```

3. **Add tests:**
   ```bash
   touch client/src/components/__tests__/my-component.test.tsx
   ```

4. **Import and use in App.tsx:**
   ```typescript
   import { MyComponent } from "@/components/my-component";
   ```

### Adding a New Server Route

1. **Edit `server/src/index.ts`:**
   ```typescript
   app.post("/my-route", async (req, res) => {
     try {
       const { param } = req.body;
       // Handle request
       res.json({ success: true });
     } catch (error) {
       res.status(500).json({ error: error.message });
     }
   });
   ```

2. **Update client to call route:**
   ```typescript
   // In useConnection.ts or App.tsx
   const response = await fetch(`${proxyUrl}/my-route`, {
     method: "POST",
     headers: { "Content-Type": "application/json" },
     body: JSON.stringify({ param: value }),
   });
   ```

3. **Test manually** (no server tests yet)

### Adding a New CLI Method

1. **Edit `cli/src/cli.ts`:**
   ```typescript
   if (method === "my-new-method") {
     const result = await client.request({ method }, MyResultSchema);
     console.log(JSON.stringify(result, null, 2));
     return;
   }
   ```

2. **Add to CLI tests:**
   ```javascript
   // cli/scripts/cli-tests.js
   {
     name: "my-new-method",
     args: ["--method", "my-new-method"],
     expectedOutput: "expected output",
   }
   ```

3. **Rebuild and test:**
   ```bash
   npm run build-cli
   npm run test-cli
   ```

### Adding a Configuration Option

1. **Add to constants:**
   ```typescript
   // client/src/lib/constants.ts
   export const MY_NEW_CONFIG = "MY_NEW_CONFIG";
   export const MY_NEW_CONFIG_DEFAULT = "default-value";
   ```

2. **Add to config UI:**
   ```typescript
   // client/src/components/Sidebar.tsx or create ConfigTab.tsx
   const [myConfig, setMyConfig] = useState(
     localStorage.getItem(MY_NEW_CONFIG) ?? MY_NEW_CONFIG_DEFAULT
   );
   ```

3. **Use in code:**
   ```typescript
   const configValue = localStorage.getItem(MY_NEW_CONFIG) ?? MY_NEW_CONFIG_DEFAULT;
   ```

4. **Document in README.md**

### Adding a New Transport Type

1. **Update types:**
   ```typescript
   // Update TransportType in relevant files
   type TransportType = "stdio" | "sse" | "streamable-http" | "my-transport";
   ```

2. **Add server handler:**
   ```typescript
   // server/src/index.ts
   app.post("/my-transport", async (req, res) => {
     // Create transport
     const transport = new MyTransport(/* ... */);
     transports.set(sessionId, transport);
     // ...
   });
   ```

3. **Add client support:**
   ```typescript
   // client/src/lib/hooks/useConnection.ts
   if (config.transport === "my-transport") {
     // Create client-side transport
   }
   ```

4. **Update UI:**
   ```typescript
   // client/src/components/Sidebar.tsx
   // Add to transport selection dropdown
   ```

5. **Update CLI (optional):**
   ```typescript
   // cli/src/transport.ts
   ```

### Debugging Issues

**Enable verbose logging:**
```typescript
// In App.tsx or useConnection.ts
console.log("Request:", method, params);
console.log("Response:", result);
```

**Check server logs:**
```bash
# In dev mode, server logs appear in terminal
npm run dev

# Look for stderr output in browser UI
# Check Network tab in browser DevTools
```

**Test with sample server:**
```bash
npx @modelcontextprotocol/inspector npx @modelcontextprotocol/server-everything
```

---

## Known Issues & TODOs

### Outstanding TODOs

1. **`.github/workflows/main.yml:61`**
   ```yaml
   # TODO: Add --provenance once the repo is public
   ```
   **Context:** NPM publish workflow
   **Action needed:** Add `--provenance` flag when repo is public

2. **`client/src/lib/hooks/useConnection.ts:376`**
   ```typescript
   // TODO these should be configurable...
   reconnectionOptions: {
     maxReconnectionDelay: 30000,
     initialReconnectionDelay: 1000,
     reconnectionDelayGrowFactor: 1.5,
     maxRetries: 2,
   }
   ```
   **Context:** Streamable HTTP reconnection
   **Action needed:** Add configuration UI for these options

3. **`cli/src/transport.ts:10`**
   **Issue:** CLI only supports stdio and SSE, NOT streamable-http
   **Action needed:** Implement streamable-http support in CLI

4. **`server/src/index.ts:326`**
   ```typescript
   "NOTE: The sse transport is deprecated and has been replaced by streamable-http"
   ```
   **Action needed:**
   - Write migration guide
   - Set deprecation timeline
   - Plan removal (suggest v1.0.0)

### Known Bugs

**None identified** - Codebase is stable

### Missing Features

1. **Server-side tests** - No unit tests for server workspace
2. **E2E tests** - No end-to-end testing
3. **CLI streamable-http** - CLI missing modern transport
4. **Configurable reconnection** - Options are hardcoded

### Technical Debt

1. **SSE deprecation** - Need to plan removal
2. **Test coverage** - Server needs tests
3. **Error messages** - Could be more user-friendly
4. **Documentation** - API docs could be more comprehensive

---

## Troubleshooting

### Build Issues

**Problem:** `npm run build` fails with "Cannot find module"

**Solution:**
```bash
# Delete node_modules and reinstall
npm run clean
# or manually:
rm -rf node_modules client/node_modules server/node_modules cli/node_modules
rm package-lock.json
npm install
```

**Problem:** TypeScript errors about missing types

**Solution:**
```bash
# Ensure all dependencies are installed
npm install
cd client && npm install
cd ../server && npm install
cd ../cli && npm install
```

### Development Issues

**Problem:** Client dev server won't start

**Solution:**
```bash
# Check if port 6274 is in use
lsof -i :6274
# Kill process if needed
kill -9 <PID>
# Or use custom port
CLIENT_PORT=8080 npm run dev
```

**Problem:** Server dev server won't start

**Solution:**
```bash
# Check if port 6277 is in use
lsof -i :6277
# Kill process if needed
kill -9 <PID>
# Or use custom port
SERVER_PORT=9000 npm run dev
```

**Problem:** Changes not reflecting in browser

**Solution:**
- Check browser console for errors
- Hard refresh: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (Mac)
- Clear localStorage: Application tab → Local Storage → Clear All
- Restart dev server

### Testing Issues

**Problem:** Tests fail with "Cannot find module"

**Solution:**
```bash
cd client
npm install
npm test
```

**Problem:** ESLint fails

**Solution:**
```bash
cd client
npm install @eslint/js --save-dev
npm run lint
```

### Runtime Issues

**Problem:** Connection fails to MCP server

**Solution:**
- Check server is running
- Verify command/URL is correct
- Check stderr output in UI for error messages
- Test with sample server: `npx @modelcontextprotocol/server-everything`

**Problem:** OAuth authentication fails

**Solution:**
- Verify authorization URL is correct
- Check browser console for CORS errors
- Ensure redirect URI matches
- Try OAuth debugger mode

**Problem:** Sampling requests not appearing

**Solution:**
- Check server supports sampling
- Verify connection is established
- Look for errors in history panel

### Performance Issues

**Problem:** UI is slow/laggy

**Solution:**
- Clear request history (browser localStorage)
- Reduce number of open tabs
- Check for console errors
- Monitor Network tab for slow requests

---

## Additional Resources

### Documentation

- **Main README:** `/README.md` - User-facing documentation
- **Status Report:** `/UPDATES.md` - Current project status
- **Contributing:** `/CONTRIBUTING.md` - Contribution guidelines
- **Sample Config:** `/sample-config.json` - Example configuration

### External Links

- **MCP Docs:** https://modelcontextprotocol.io/docs/tools/inspector
- **Debugging Guide:** https://modelcontextprotocol.io/docs/tools/debugging
- **GitHub Issues:** https://github.com/modelcontextprotocol/inspector/issues
- **NPM Package:** https://www.npmjs.com/package/@modelcontextprotocol/inspector

### Key Dependencies Documentation

- **React:** https://react.dev/
- **Vite:** https://vitejs.dev/
- **Tailwind CSS:** https://tailwindcss.com/
- **shadcn/ui:** https://ui.shadcn.com/
- **MCP SDK:** https://github.com/modelcontextprotocol/sdk
- **Express:** https://expressjs.com/
- **Jest:** https://jestjs.io/
- **React Testing Library:** https://testing-library.com/react

---

## Quick Reference

### Port Numbers
- Client UI: **6274** (T9: MCPI)
- Proxy Server: **6277** (T9: MCPP)

### Environment Variables
- `CLIENT_PORT` - Custom client port
- `SERVER_PORT` - Custom server port
- `MCP_AUTO_OPEN_ENABLED` - Auto-open browser (true/false)

### URL Query Parameters
```
?transport=stdio&serverCommand=node&serverArgs=build/index.js
?transport=sse&serverUrl=http://localhost:8787/sse
?transport=streamable-http&serverUrl=http://localhost:8787/mcp
?MCP_SERVER_REQUEST_TIMEOUT=10000
?MCP_REQUEST_TIMEOUT_RESET_ON_PROGRESS=false
```

### File Patterns
- Components: `client/src/components/*.tsx`
- Hooks: `client/src/lib/hooks/*.ts`
- Tests: `**/__tests__/*.test.{ts,tsx}`
- Utilities: `client/src/utils/*.ts`

### Common Commands Cheat Sheet
```bash
npm install              # Install dependencies
npm run dev              # Start development
npm run build            # Build all
npm test                 # Run tests
npm run prettier-fix     # Format code
npm start                # Run production
npm run clean            # Clean install
cd client && npm run lint # Lint client
```

---

**Last Updated:** 2025-11-16
**Maintainer:** Anthropic, PBC
**License:** MIT

For questions or issues, consult:
1. This guide (CLAUDE.md)
2. Status report (UPDATES.md)
3. Main README (README.md)
4. GitHub Issues (https://github.com/modelcontextprotocol/inspector/issues)
