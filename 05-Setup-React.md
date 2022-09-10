# Setup React Frontend

### Create frontend stack

```bash
code ./stacks/resources/site.ts
```

```ts
import {
  Api,
  Auth,
  Bucket,
  Stack,
  ViteStaticSite,
} from "@serverless-stack/resources";

type CreateSiteOptions = {
  api: Api;
  auth: Auth;
  bucket: Bucket;
};

type CreateSite = (stack: Stack, options: CreateSiteOptions) => ViteStaticSite;

export const createSite: CreateSite = (stack: Stack, { api, bucket, auth }) =>
  new ViteStaticSite(stack, "site", {
    path: "frontend",
    environment: {
      VITE_API_URL: api.url,
      VITE_API_BUCKET_NAME: bucket.bucketName,
      VITE_API_IDENTITY_POOL_ID: String(auth.cdk.cfnIdentityPool?.ref),
    },
  });
```

### Update stack

```bash
code ./stacks/MyStack.ts
```

```ts
import { StackContext } from "@serverless-stack/resources";
import {
  ...
  createSite,
} from "./resources";

export function MyStack({ stack }: StackContext) {
  ...
  const site = createSite(stack, { api, bucket, auth });

  stack.addOutputs({
    ApiEndpoint: api.url,
    SiteUrl: site.url,
  });
}
```

### Create a new React app with Vite  

```bash
cd ./
npm create vite@latest frontend -- --template react-ts
cd ./frontend
npm install
```

### Install additional packages

```bash
npm install axios moment vite-plugin-svgr
```

### Clean frontend directory

```bash
...
```