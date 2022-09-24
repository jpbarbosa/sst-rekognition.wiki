# Bucket, Queue, and Event Bus

### Diagram

![Bucket, Queue, and Event Bus](https://user-images.githubusercontent.com/2099381/190881035-c364b97c-dd0e-4389-83d7-8bca2af022da.svg)

### Create bucket

```bash
code ./stacks/resources/bucket.ts
```

```ts
import { Bucket, Stack } from "@serverless-stack/resources";

export const createBucket = (stack: Stack) =>
  new Bucket(stack, "bucket", {
    cors: true,
    cdk: {
      bucket: {
        eventBridgeEnabled: true,
      },
    },
  });
```

### Create queue

```bash
code ./stacks/resources/queue.ts
```

```ts
import { Queue, Stack, Bucket } from "@serverless-stack/resources";
import { PolicyStatement } from "aws-cdk-lib/aws-iam";

type CreateQueueOptions = { bucket: Bucket };

type CreateQueue = (stack: Stack, options: CreateQueueOptions) => Queue;

export const createQueue: CreateQueue = (stack, { bucket }) => {
  const queuePolicy = new PolicyStatement({
    actions: ["rekognition:*"],
    resources: ["*"],
  });

  const queue = new Queue(stack, "queue", {
    consumer: {
      function: {
        handler: "functions/process.handler",
        initialPolicy: [queuePolicy],
      },
    },
  });

  queue.attachPermissions([bucket]);

  return queue;
};
```

### Create event bus

```bash
code ./stacks/resources/bus.ts
```

```ts
import { Bucket, EventBus, Queue, Stack } from "@serverless-stack/resources";
import * as events from "aws-cdk-lib/aws-events";

type CreateBusOptions = { bucket: Bucket; queue: Queue };

type CreateBus = (stack: Stack, options: CreateBusOptions) => EventBus;

export const createBus: CreateBus = (stack, { bucket, queue }) =>
  new EventBus(stack, "bus", {
    cdk: {
      eventBus: events.EventBus.fromEventBusName(
        stack,
        "ImportedBus",
        "default"
      ),
    },
    rules: {
      rule1: {
        pattern: {
          source: ["aws.s3"],
          detailType: ["Object Created"],
          detail: {
            bucket: {
              name: [bucket.bucketName],
            },
          },
        },
        targets: {
          process: queue,
        },
      },
    },
  });
```

### Update resources index

```bash
code ./stacks/resources/index.ts
```

```ts
export * from "./bucket";
export * from "./queue";
export * from "./bus";
```

### Update stack

```bash
code ./stacks/MyStack.ts
```

```ts
import { StackContext } from "@serverless-stack/resources";
import {
  createBucket,
  createQueue,
  createBus,
} from "./resources";

export function MyStack({ stack }: StackContext) {
  const bucket = createBucket(stack);
  const queue = createQueue(stack, { bucket });
  const bus = createBus(stack, { bucket, queue });
}
```

### Commit

```bash
git add .
git commit -m "Bucket, Queue, and Event Bus"
```

### Next step

[Rekognition](03-Rekognition)