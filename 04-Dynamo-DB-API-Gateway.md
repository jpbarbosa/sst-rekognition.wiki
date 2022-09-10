# Dynamo DB and API Gateway

### DynamoDB

```bash
code ./stacks/resources/table.ts
```

```ts
import { Table, Stack } from "@serverless-stack/resources";

export const createTable = (stack: Stack) =>
  new Table(stack, "table", {
    fields: {
      id: "string",
    },
    primaryIndex: { partitionKey: "id" },
  });
```

### API Gateway

```bash
./stacks/resources/api.ts
```

```ts
import { Api, Stack, Table } from "@serverless-stack/resources";

type CreateApiOptions = { table: Table };

type CreateApi = (stack: Stack, options: CreateApiOptions) => Api;

export const createApi: CreateApi = (stack, { table }) => {
  const api = new Api(stack, "api", {
    defaults: {
      function: {
        environment: {
          table: table.tableName,
        },
      },
    },
    routes: {
      "GET /": "functions/results.handler",
    },
  });

  api.attachPermissions([table]);

  return api;
};
```

### Update Stack

```bash
./stacks/MyStack.ts
```

```ts
import { StackContext } from "@serverless-stack/resources";
import {
  createBucket,
  createTable,
  createQueue,
  createBus,
  createApi,
} from "./resources";

export function MyStack({ stack }: StackContext) {
  const bucket = createBucket(stack);
  const table = createTable(stack);
  const queue = createQueue(stack, { bucket, table });
  const bus = createBus(stack, { bucket, queue });
  const api = createApi(stack, { table });

  stack.addOutputs({
    ApiEndpoint: api.url,
  });
}
```