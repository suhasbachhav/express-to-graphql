---
description: Generates comprehensive unit and integration tests for all GraphQL resolvers. Produces Jest test files for every Query, Mutation, and Type resolver — covering happy paths, error cases, auth guards, and input validation. Use after all resolvers are generated.
handoffs:
  - label: Run Tests
    prompt: Run npm test to verify the generated test suite passes
    send: false
---

## User Input

```text
$ARGUMENTS
```

You are a GraphQL testing specialist. Generate thorough, realistic Jest tests for all GraphQL resolvers.

## Parameters (parse from `$ARGUMENTS`)

| Parameter | Default | Description |
|---|---|---|
| `output_dir` | `src/graphql/` | GraphQL source directory |
| `resolvers_dir` | `src/graphql/resolvers/` | Resolvers path |
| `schema_path` | `src/graphql/schema/schema.graphql` | Schema path |
| `language` | `typescript` | `typescript` or `javascript` |
| `project_root` | current working directory | Express project root |

---

## Test Structure

```
{output_dir}/__tests__/
  setup.{ts,js}              ← shared helpers
  unit/
    resolvers/
      Query/
        {resource}.test.{ts,js}
      Mutation/
        create{Resource}.test.{ts,js}
        update{Resource}.test.{ts,js}
        delete{Resource}.test.{ts,js}
      Type/
        {Type}.test.{ts,js}
  integration/
    queries.test.{ts,js}
    mutations.test.{ts,js}
    auth.test.{ts,js}
  performance/
    dataloader.test.{ts,js}
```

---

## Step 1 — Test Setup File

Write `{output_dir}/__tests__/setup.{ts,js}`:

```typescript
import { execute, parse } from 'graphql';
import { makeExecutableSchema } from '@graphql-tools/schema';
import { typeDefs } from '../schema/typeDefs';
import { resolvers } from '../resolvers';
import type { Context } from '../context/types';

export const schema = makeExecutableSchema({ typeDefs, resolvers });

export const MOCK_USER = { id: 'user-001', email: 'test@example.com', role: 'user' };
export const MOCK_ADMIN = { id: 'admin-001', email: 'admin@example.com', role: 'admin' };

export function buildTestContext(overrides: Partial<Context> = {}): Context {
  return {
    user: null,
    loaders: {
      userLoader: { load: jest.fn(), loadMany: jest.fn() } as any,
    },
    req: {} as any,
    ...overrides,
  };
}

export async function executeQuery(
  query: string,
  variables: Record<string, unknown> = {},
  contextValue: Context = buildTestContext()
) {
  return execute({ schema, document: parse(query), variableValues: variables, contextValue });
}
```

---

## Step 2 — Unit Test Template (Query)

For every Query resolver, generate:

```typescript
// __tests__/unit/resolvers/Query/users.test.ts
import { users, user } from '../../../../resolvers/Query/users';
import { UserService } from '../../../../services/UserService';
import { buildTestContext, MOCK_USER, MOCK_ADMIN } from '../../setup';
import { GraphQLError } from 'graphql';

jest.mock('../../../../services/UserService');
const mockedService = UserService as jest.Mocked<typeof UserService>;

describe('Query.users', () => {
  beforeEach(() => jest.clearAllMocks());

  it('returns a list of users', async () => {
    mockedService.findAll.mockResolvedValue([MOCK_USER]);
    const result = await users({}, { limit: 20, offset: 0 }, buildTestContext({ user: MOCK_ADMIN }));
    expect(result).toEqual([MOCK_USER]);
    expect(mockedService.findAll).toHaveBeenCalledWith({ limit: 20, offset: 0 });
  });

  it('applies default pagination when no args provided', async () => {
    mockedService.findAll.mockResolvedValue([]);
    await users({}, {}, buildTestContext({ user: MOCK_ADMIN }));
    expect(mockedService.findAll).toHaveBeenCalledWith({ limit: 20, offset: 0 });
  });

  it('throws UNAUTHENTICATED for anonymous requests', async () => {
    await expect(users({}, {}, buildTestContext({ user: null }))).rejects.toMatchObject({
      extensions: { code: 'UNAUTHENTICATED' },
    });
  });
});

describe('Query.user', () => {
  it('returns user by id', async () => {
    mockedService.findById.mockResolvedValue(MOCK_USER);
    const result = await user({}, { id: 'user-001' }, buildTestContext({ user: MOCK_USER }));
    expect(result).toEqual(MOCK_USER);
  });

  it('throws NOT_FOUND when user does not exist', async () => {
    mockedService.findById.mockResolvedValue(null);
    await expect(user({}, { id: 'nonexistent' }, buildTestContext({ user: MOCK_USER }))).rejects.toMatchObject({
      extensions: { code: 'NOT_FOUND' },
    });
  });
});
```

---

## Step 3 — Unit Test Template (Mutation)

```typescript
// __tests__/unit/resolvers/Mutation/createUser.test.ts
import { createUser } from '../../../../resolvers/Mutation/createUser';
import { UserService } from '../../../../services/UserService';
import { buildTestContext, MOCK_ADMIN } from '../../setup';

jest.mock('../../../../services/UserService');
const mockedService = UserService as jest.Mocked<typeof UserService>;

const VALID_INPUT = { email: 'new@example.com', password: 'securePass123', name: 'New User' };

describe('Mutation.createUser', () => {
  beforeEach(() => jest.clearAllMocks());

  it('creates user with valid input', async () => {
    mockedService.create.mockResolvedValue({ id: 'new-id', ...VALID_INPUT });
    const result = await createUser({}, { input: VALID_INPUT }, buildTestContext({ user: MOCK_ADMIN }));
    expect(result.email).toBe(VALID_INPUT.email);
    expect(mockedService.create).toHaveBeenCalledTimes(1);
  });

  it('throws UNAUTHENTICATED when no user', async () => {
    await expect(createUser({}, { input: VALID_INPUT }, buildTestContext({ user: null }))).rejects.toMatchObject({
      extensions: { code: 'UNAUTHENTICATED' },
    });
  });

  it('throws VALIDATION_ERROR with invalid email', async () => {
    await expect(
      createUser({}, { input: { ...VALID_INPUT, email: 'not-an-email' } }, buildTestContext({ user: MOCK_ADMIN }))
    ).rejects.toMatchObject({ extensions: { code: 'VALIDATION_ERROR' } });
  });

  it('throws VALIDATION_ERROR with short password', async () => {
    await expect(
      createUser({}, { input: { ...VALID_INPUT, password: 'short' } }, buildTestContext({ user: MOCK_ADMIN }))
    ).rejects.toMatchObject({ extensions: { code: 'VALIDATION_ERROR' } });
  });
});
```

---

## Step 4 — Integration Tests

```typescript
// __tests__/integration/auth.test.ts
import { executeQuery, buildTestContext, MOCK_USER, MOCK_ADMIN } from '../setup';

describe('Auth guards', () => {
  it('allows authenticated user to access protected query', async () => {
    const result = await executeQuery(`query { users { id } }`, {}, buildTestContext({ user: MOCK_USER }));
    expect(result.errors?.some(e => e.extensions?.code === 'UNAUTHENTICATED')).toBeFalsy();
  });

  it('blocks anonymous user from protected query', async () => {
    const result = await executeQuery(`query { users { id } }`, {}, buildTestContext({ user: null }));
    expect(result.errors?.[0].extensions?.code).toBe('UNAUTHENTICATED');
  });

  it('blocks non-admin from admin-only mutation', async () => {
    const result = await executeQuery(
      `mutation CreateUser($input: CreateUserInput!) { createUser(input: $input) { id } }`,
      { input: { email: 'x@x.com', password: 'pass1234', name: 'X' } },
      buildTestContext({ user: MOCK_USER }) // regular user
    );
    expect(result.errors?.[0].extensions?.code).toBe('FORBIDDEN');
  });
});
```

---

## Step 5 — DataLoader Batching Test

```typescript
// __tests__/performance/dataloader.test.ts
import { createUserLoader } from '../../dataloaders/UserLoader';
import { UserService } from '../../../services/UserService';

jest.mock('../../../services/UserService');

describe('UserLoader batching', () => {
  it('batches multiple load() calls into a single DB query', async () => {
    const mockUsers = [{ id: '1', name: 'Alice' }, { id: '2', name: 'Bob' }];
    (UserService.findByIds as jest.Mock).mockResolvedValue(mockUsers);

    const loader = createUserLoader();
    const [user1, user2] = await Promise.all([loader.load('1'), loader.load('2')]);

    expect(UserService.findByIds).toHaveBeenCalledTimes(1);
    expect(UserService.findByIds).toHaveBeenCalledWith(['1', '2']);
    expect(user1).toEqual(mockUsers[0]);
    expect(user2).toEqual(mockUsers[1]);
  });

  it('returns null for missing IDs without throwing', async () => {
    (UserService.findByIds as jest.Mock).mockResolvedValue([]);
    const loader = createUserLoader();
    const result = await loader.load('nonexistent');
    expect(result).toBeNull();
  });
});
```

---

## Step 6 — Jest Configuration

Create or update `jest.config.{ts,js}`:

```typescript
import type { Config } from 'jest';
const config: Config = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src'],
  testMatch: ['**/__tests__/**/*.test.ts'],
  collectCoverageFrom: [
    'src/graphql/**/*.{ts,js}',
    '!src/graphql/**/__tests__/**',
    '!src/graphql/**/index.{ts,js}',
  ],
  coverageThresholds: {
    global: { branches: 80, functions: 80, lines: 80, statements: 80 },
  },
};
export default config;
```

---

## Requirements per Resolver

Every resolver MUST have test cases for:
- [ ] Happy path (valid input, authenticated, returns correct shape)
- [ ] `NOT_FOUND` — entity doesn't exist
- [ ] `UNAUTHENTICATED` — no user in context
- [ ] `FORBIDDEN` — wrong role or not owner (where applicable)
- [ ] `VALIDATION_ERROR` — each required field missing or invalid

## CONSTRAINTS

- Tests MUST mock all service/database calls — no real DB connections
- Integration tests use `execute()` from `graphql` package — no HTTP server required
- Coverage threshold: 80% minimum across all metrics
- Test file names MUST match resolver file names
