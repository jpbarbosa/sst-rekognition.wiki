# Cognito Auth

### Diagram

![Upload UI](https://user-images.githubusercontent.com/2099381/190881330-891b344d-3a84-4257-9f4e-6a3cc9bb2990.svg)

### Create auth stack

```bash
code ./stacks/resources/auth.ts
```

```ts
import { Cognito, Bucket, Stack } from "@serverless-stack/resources";

type CreateAuthOptions = { bucket: Bucket };

type CreateAuth = (stack: Stack, options: CreateAuthOptions) => Cognito;

export const createAuth: CreateAuth = (stack, { bucket }) => {
  const auth = new Cognito(stack, "auth", {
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

### Update site stack

```bash
code ./stacks/resources/site.ts
```

```ts
import {
  ...
  Cognito,
} from "@serverless-stack/resources";

type CreateSiteOptions = {
  ...
  auth: Cognito;
};

type CreateSite = (...) => ViteStaticSite;

export const createSite: CreateSite = (stack, { ..., auth }) =>
  new ViteStaticSite(stack, "site", {
    path: "frontend",
    environment: {
      ...
      VITE_API_IDENTITY_POOL_ID: String(auth.cdk.cfnIdentityPool?.ref),
    },
  });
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
} from "./resources";

export function MyStack({ stack }: StackContext) {
  ...
  const auth = createAuth(stack, { bucket });
  const site = createSite(stack, { api, bucket, auth });
  ...
}
```

### Deploy changes

```bash
npm start # or press ENTER to redeploy if SST is already running
```

### Retry upload

<img width="1280" alt="image" src="https://user-images.githubusercontent.com/2099381/190871577-b19494fd-c61a-449e-875b-830b650451f1.png">

### Commit

```bash
git add .
git commit -m "Cognito Auth"
```

### Next step

[Results UI](10-Results-UI)