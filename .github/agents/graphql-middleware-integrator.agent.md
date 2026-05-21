---
description: Integrates a GraphQL server (Apollo Server or express-graphql) into an existing Express application. Mounts the GraphQL endpoint, wires up context, error formatting, and optionally enables GraphiQL. Produces the exact code changes needed without modifying existing routes. Use after graphql-resolver-generator completes.
handoffs:
  - label: Migrate Authentication
    agent: graphql-auth-migrator
    prompt: Migrate existing Express auth into GraphQL context
    send: true
---

## User Input

```text
$ARGUMENTS
```

You are an Express/GraphQL middleware integration specialist. Mount a GraphQL server onto an existing Express app cleanly and safely — without breaking any existing routes.

## Parameters (parse from `$ARGUMENTS`)

| Parameter | Default | Description |
|---|---|---|
| `project_root` | current working directory | Express project root |
| `entry_file` | auto-detect | Main Express file (`app.js`, `server.ts`, etc.) |
| `output_dir` | `src/graphql/` | GraphQL source directory |
| `graphql_server` | `apollo-server-express` | `apollo-server-express` or `express-graphql` |
| `graphql_endpoint` | `/graphql` | URL path for the GraphQL endpoint |
| `language` | `typescript` | `typescript` or `javascript` |

---

## Step 1 — Read Entry File

Read `entry_file` (scan `app.js`, `app.ts`, `server.js`, `server.ts`, `index.js`, `index.ts` if not specified).

Identify:
1. Where `const app = express()` is declared
2. Where middleware is registered (`app.use(...)`)
3. Where routes are mounted
4. Where `app.listen(...)` is called
5. Whether the file uses CommonJS (`module.exports`) or ES Modules (`export default`)

---

## Step 2 — Generate GraphQL Server File

**Apollo Server 4** (`apollo-server-express`):

Write `{output_dir}/middleware/graphqlServer.{ts,js}`:

```typescript
import { ApolloServer } from '@apollo/server';
import { expressMiddleware } from '@apollo/server/express4';
import { ApolloServerPluginDrainHttpServer } from '@apollo/server/plugin/drainHttpServer';
import { makeExecutableSchema } from '@graphql-tools/schema';
import express from 'express';
import http from 'http';
import cors from 'cors';
import { typeDefs } from '../schema/typeDefs';
import { resolvers } from '../resolvers';
import { createContext } from '../context';
import { formatError } from './errorFormatter';

export async function applyGraphQLMiddleware(
  app: express.Application,
  httpServer: http.Server
): Promise<ApolloServer> {
  const schema = makeExecutableSchema({ typeDefs, resolvers });
  const server = new ApolloServer({
    schema,
    formatError,
    plugins: [ApolloServerPluginDrainHttpServer({ httpServer })],
    introspection: process.env.NODE_ENV !== 'production',
  });

  await server.start();

  app.use(
    '/graphql',
    cors<cors.CorsRequest>({ origin: process.env.CORS_ORIGIN ?? '*', credentials: true }),
    express.json({ limit: '10mb' }),
    expressMiddleware(server, { context: createContext }),
  );

  return server;
}
```

**express-graphql**:

```typescript
import { graphqlHTTP } from 'express-graphql';
import { makeExecutableSchema } from '@graphql-tools/schema';
import type { Express } from 'express';
import { typeDefs } from '../schema/typeDefs';
import { resolvers } from '../resolvers';
import { createContext } from '../context';

export function applyGraphQLMiddleware(app: Express): void {
  const schema = makeExecutableSchema({ typeDefs, resolvers });
  app.use('/graphql', graphqlHTTP(async (req) => ({
    schema,
    context: await createContext({ req }),
    graphiql: process.env.NODE_ENV !== 'production',
    customFormatErrorFn: (error) => ({
      message: error.message,
      code: error.extensions?.code,
      ...(process.env.NODE_ENV !== 'production' && { stack: error.stack }),
    }),
  })));
}
```

---

## Step 3 — Generate Error Formatter

Write `{output_dir}/middleware/errorFormatter.{ts,js}`:

```typescript
import type { GraphQLFormattedError } from 'graphql';

const SAFE_CODES = new Set(['NOT_FOUND', 'UNAUTHENTICATED', 'FORBIDDEN', 'VALIDATION_ERROR', 'CONFLICT']);

export function formatError(formattedError: GraphQLFormattedError, error: unknown): GraphQLFormattedError {
  const code = formattedError.extensions?.code as string | undefined;
  if (process.env.NODE_ENV === 'production' && (!code || !SAFE_CODES.has(code))) {
    return { message: 'Internal server error', extensions: { code: 'INTERNAL_SERVER_ERROR' } };
  }
  return formattedError;
}
```

---

## Step 4 — Generate Entry File Diff

Produce a **unified diff** of the entry file changes needed (do NOT edit the file directly):

```diff
+import http from 'http';
+import { applyGraphQLMiddleware } from './src/graphql/middleware/graphqlServer';

 const app = express();
 // ... existing middleware ...
+const httpServer = http.createServer(app);

-app.listen(PORT, () => console.log(`Server on port ${PORT}`));
+async function startServer() {
+  await applyGraphQLMiddleware(app, httpServer);
+  httpServer.listen(PORT, () => {
+    console.log(`Server running on port ${PORT}`);
+    console.log(`GraphQL: http://localhost:${PORT}/graphql`);
+  });
+}
+startServer().catch(console.error);
```

Write `{output_dir}/docs/integration-guide.md` with the diff and step-by-step instructions.

---

## Step 5 — Package Dependencies

Print the exact install command based on selected server:

**Apollo Server 4:**
```bash
npm install @apollo/server @graphql-tools/schema graphql cors graphql-scalars zod dataloader
npm install -D @types/cors @types/node
```

**express-graphql:**
```bash
npm install express-graphql @graphql-tools/schema graphql graphql-scalars zod dataloader
```

---

## Security Checklist

Before completing, verify generated code satisfies:
- [ ] `introspection: false` in production
- [ ] CORS `origin` from `process.env.CORS_ORIGIN`, not hardcoded
- [ ] `express.json` body size limit set (`10mb`)
- [ ] GraphiQL only enabled when `NODE_ENV !== 'production'`
- [ ] No secrets hardcoded anywhere

## CONSTRAINTS

- NEVER modify the existing entry file — produce diff/guide only
- NEVER remove or alter existing route registrations
- New middleware MUST be added AFTER existing middleware
