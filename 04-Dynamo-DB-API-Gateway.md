# Dynamo DB and API Gateway

### Create DynamoDB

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

### Update queue

```bash
code ./stacks/resources/queue.ts
```

```ts
import { ..., Table } from "@serverless-stack/resources";
...

type CreateQueueOptions = { bucket: Bucket; table: Table };

...

export const createQueue: CreateQueue = (stack: Stack, { bucket, table }) => {
  ...

  const queue = new Queue(stack, "queue", {
    consumer: {
      function: {
        ...
        environment: {
          table: table.tableName,
        },
      },
    },
  });

  queue.attachPermissions([bucket, table]);

  return queue;
};

```

### Save process on table

```bash
code ./services/functions/process.ts
```

```ts
import {
  S3ObjectCreatedNotificationEvent,
  S3ObjectCreatedNotificationEventDetail,
  SQSHandler,
} from "aws-lambda";
import { AWSError, DynamoDB, Rekognition, S3 } from "aws-sdk";

const rekognition = new Rekognition();

const dynamoDb = new DynamoDB.DocumentClient();

const s3 = new S3();

const getLabels = async (...) => {
  ...
};

const saveLabels = async (
  key: string,
  labels?: Rekognition.Types.DetectLabelsResponse,
  error?: AWSError
) => {
  try {
    const params = {
      TableName: String(process.env.table),
      Item: {
        id: key,
        createdAt: Date.now(),
        labels,
        error,
      },
    };
    const result = await dynamoDb.put(params).promise();
    console.log("Labels have been saved");
    return result;
  } catch (error) {
    console.log(error);
  }
};

const deleteImage = async (...) => {
  ...
};

export const handler: SQSHandler = async (sqsEvent) => {
  sqsEvent.Records.forEach(async (record) => {
    const { detail }: S3ObjectCreatedNotificationEvent = JSON.parse(
      record.body
    );
    const { key } = detail.object;
    try {
      const labels = await getLabels(detail);
      await saveLabels(key, labels);
    } catch (error) {
      const awsError = error as AWSError;
      await saveLabels(key, undefined, awsError);
    } finally {
      await deleteImage(detail);
    }
  });
};
```

### Create API Gateway

```bash
code ./stacks/resources/api.ts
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

### Update resources index

```bash
code ./stacks/resources/index.ts
```

```ts
export * from "./api";
export * from "./bucket";
export * from "./bus";
export * from "./queue";
export * from "./table";
```

### Update stack

```bash
code ./stacks/MyStack.ts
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

### Create results handler

```bash
code ./services/functions/results.ts
```

```ts
import { APIGatewayProxyHandlerV2 } from "aws-lambda";
import { DynamoDB } from "aws-sdk";

const dynamoDb = new DynamoDB.DocumentClient();

export const handler = async (event: APIGatewayProxyHandlerV2) => {
  const params = {
    TableName: String(process.env.table),
  };

  try {
    const result = await dynamoDb.scan(params).promise();

    const sortedResult = {
      ...result,
      Items: result.Items?.sort((a, b) => {
        return b.createdAt - a.createdAt;
      }),
    };

    return {
      statusCode: 200,
      body: JSON.stringify(sortedResult),
    };
  } catch (error) {
    return {
      statusCode: 500,
      body: JSON.stringify(error),
    };
  }
};
```

### Deploy infrastructure changes

```bash
npm start
```

### Test saving using SST Console

```
open https://console.sst.dev/sst-rekognition/sst-jp/local
```

<img width="1280" alt="image" src="https://user-images.githubusercontent.com/2099381/189547963-99730fcf-6941-4ac4-970a-768e5d7fef65.png">