# CLAUDE.md - n8n-nodes-mcp

## Project Overview

n8n community node package that integrates Model Context Protocol (MCP) servers into n8n workflows. Provides a single node (`McpClient`) with three transport types (STDIO, SSE, HTTP Streamable) and seven operations for interacting with MCP servers. The node can also be used as a tool within n8n AI Agents.

- **Package**: `n8n-nodes-mcp` (published to npm)
- **License**: MIT
- **n8n API Version**: 1
- **Node.js**: 18+

## Quick Commands

```bash
npm ci              # Install dependencies (use ci, not install)
npm run build       # Compile TypeScript + copy icons via gulp
npm run dev         # Watch mode for TypeScript
npm test            # Run Jest test suite
npm run lint        # ESLint validation
npm run lintfix     # Auto-fix lint issues
npm run format      # Prettier formatting (nodes + credentials)
```

## Project Structure

```
├── nodes/McpClient/
│   ├── McpClient.node.ts          # Main node implementation (~660 lines)
│   ├── McpClient.node.test.ts     # Basic node structure tests
│   └── mcpClient.svg              # Node icon
├── credentials/
│   ├── McpClientApi.credentials.ts      # STDIO transport credentials
│   ├── McpClientSseApi.credentials.ts   # SSE transport (deprecated)
│   └── McpClientHttpApi.credentials.ts  # HTTP Streamable credentials
├── __tests__/
│   └── McpClient.test.ts          # Parsing logic unit tests
├── index.js                       # Entry point (exports nodes + credentials)
├── dist/                          # Build output (committed via CI only)
├── tsconfig.json                  # TypeScript config (ES2019, CommonJS, strict)
├── jest.config.js                 # Jest config (ts-jest, node env)
├── .eslintrc.js                   # ESLint with n8n-nodes-base plugin
├── .prettierrc.js                 # Prettier config
└── gulpfile.js                    # Copies icon files to dist/
```

## Architecture

### Single Node, Multiple Transports

The `McpClient` node supports three connection types, each with its own credential class:

| Transport | Credential Class | Status |
|-----------|-----------------|--------|
| STDIO (`cmd`) | `McpClientApi` | Active (default) |
| SSE (`sse`) | `McpClientSseApi` | Deprecated |
| HTTP Streamable (`http`) | `McpClientHttpApi` | Recommended |

### Seven Operations

`listTools`, `executeTool`, `listResources`, `listResourceTemplates`, `readResource`, `listPrompts`, `getPrompt`

### Key Dependencies

- `@modelcontextprotocol/sdk` — MCP protocol client (STDIO, SSE, StreamableHTTP transports)
- `@langchain/core` — DynamicStructuredTool wrapping for AI Agent integration
- `zod` + `zod-to-json-schema` — Schema validation and conversion

### Execution Flow

1. Credentials loaded based on selected transport type
2. Transport created and connected to MCP server
3. Operation executed via MCP Client SDK
4. Transport always closed in `finally` block
5. Results returned as `INodeExecutionData[]`

### AI Agent Tool Mode

When `usableAsTool: true` is set, the node wraps MCP tools as LangChain `DynamicStructuredTool` instances with Zod schemas, making them available to n8n AI Agents.

## Code Conventions

### Style

- **Indentation**: Tabs (width 2)
- **Quotes**: Single quotes
- **Semicolons**: Yes
- **Trailing commas**: All
- **Print width**: 100 characters
- **Line endings**: LF
- **Arrow parens**: Always

### TypeScript

- Strict mode enabled (`noImplicitAny`, `strictNullChecks`, `noUnusedLocals`, etc.)
- Target ES2019, CommonJS modules
- Source maps and declarations generated
- `@ts-ignore` used sparingly for n8n type conflicts (documented with reason)

### n8n Node Patterns

- Implement `INodeType` interface with `description` and `execute()` method
- Credential classes implement `ICredentialType`
- Use `NodeOperationError` for user-facing errors
- Return `INodeExecutionData[]` from all operations
- ESLint uses `eslint-plugin-n8n-nodes-base` with several rules disabled (see `.eslintrc.js`)

### Parsing Conventions

Environment variables and headers use newline-separated `NAME=VALUE` format. Parsing logic:
- Trims whitespace from names and values
- Skips empty lines
- Validates `=` presence
- Docker env vars with `MCP_` prefix are merged automatically

## Testing

- **Framework**: Jest with ts-jest
- **Test location**: `__tests__/*.test.ts` (primary), `nodes/**/*.test.ts` (node-level)
- **Test match pattern**: `**/__tests__/**/*.test.ts` (configured in jest.config.js)
- **Focus**: Parsing logic (env vars, headers) with extensive edge case coverage
- Tests do NOT require a running MCP server — they test parsing/validation only

Run tests:
```bash
npm test
```

## CI/CD

### GitHub Actions Workflows

1. **ci-cd.yml** — Runs on push to `main` and PRs:
   - Install → Lint → Build → Test → Upload artifacts
   - On `main` push: auto-bumps patch version, creates GitHub release, publishes to npm

2. **pr-validation.yml** — Runs on PRs: Lint → Build → Test

### Release Process

- Auto patch bump on merge to `main`
- Manual release via `workflow_dispatch` (patch/minor/major)
- Requires `NPM_TOKEN` and `CICD_TOKEN` secrets

## Common Tasks

### Adding a new operation

1. Add operation option to the `operation` property in `McpClient.node.ts` description
2. Implement the logic in the `execute()` method's switch/if block
3. Add tests in `__tests__/McpClient.test.ts`

### Adding a new transport type

1. Create new credential class in `credentials/`
2. Add credential entry to `McpClient.node.ts` description's `credentials` array
3. Register in `index.js` exports
4. Add transport creation logic in the `execute()` method
5. Update `package.json` n8n credentials list

### Modifying parsing logic

The environment variable and header parsing functions are in `McpClient.node.ts`. Corresponding tests are in `__tests__/McpClient.test.ts` — update tests when changing parsing behavior.
