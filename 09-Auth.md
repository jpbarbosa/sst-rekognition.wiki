# Auth

### Create auth stack

```bash
code ./stacks/resources/auth.ts
```

```ts
import { Auth, Bucket, Stack } from "@serverless-stack/resources";

type CreateAuthOptions = { bucket: Bucket };

type CreateAuth = (stack: Stack, options: CreateAuthOptions) => Auth;

export const createAuth: CreateAuth = (stack, { bucket }) => {
  const auth = new Auth(stack, "auth", {
    identityPoolFederation: {
      cdk: {
        cfnIdentityPool: {
          identityPoolName: "identityPool",
          allowUnauthenticatedIdentities: true,
        },
      },
    },
  });

  auth.attachPermissionsForUnauthUsers(auth, [bucket]);

  return auth;
};
```

### Update resources index

```bash
code ./stacks/resources/index.ts
```

```ts
...
export * from "./auth";
```

### Update stack

```bash
code ./stacks/MyStack.ts
```

```ts
import { StackContext } from "@serverless-stack/resources";
import {
  ...
  createAuth,
  createSite,
} from "./resources";

export function MyStack({ stack }: StackContext) {
  ...
  const auth = createAuth(stack, { bucket });
  const site = createSite(stack, { api, bucket, auth });
  ...
}
```