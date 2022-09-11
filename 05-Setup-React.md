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

### Update resources index

```bash
code ./stacks/resources/index.ts
```

```ts
export * from "./api";
export * from "./bucket";
export * from "./bus";
export * from "./queue";
export * from "./site";
export * from "./table";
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
npm install @serverless-stack/static-site-env axios moment vite-plugin-svgr
```

### Configure vite-plugin-svgr

```bash
./frontend/vite.config.ts
```

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import svgr from "vite-plugin-svgr";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [react(), svgr()],
  define: {
    global: {},
  },
});
```

### Clean frontend directory

```bash
...
```

### Create header component

```bash
code ./frontend/src/components/Header.tsx
```

```tsx
/// <reference types="vite-plugin-svgr/client" />

import { ReactComponent as Rekognition } from "../assets/rekognition.svg";

export const Header: React.FC = () => {
  return (
    <header>
      <div className="title">
        <Rekognition />
        <div>
          <h1>SST Rekognition</h1>
          <p className="subtitle">
            An event-driven app to label images on top of AWS
          </p>
        </div>
      </div>
      <div>
        <a
          href="https://github.com/jpbarbosa/sst-rekognition"
          target="_blank"
          className="button"
        >
          GitHub
        </a>
      </div>
    </header>
  );
};
```

### Create status component

```bash
bash ./frontend/src/components/Status.tsx
```

```tsx
import React from "react";

type StatusItem = {
  condition: boolean;
  message: string;
};

type StatusProps = {
  status: StatusItem[];
};

export const Status: React.FC<StatusProps> = ({ status }) => {
  const renderStatus = () => {
    for (const item of status) {
      if (item.condition) {
        return (
          <div className="status">
            <div className="message">{item.message}</div>
          </div>
        );
      }
    }
  };

  return <>{renderStatus()}</>;
};
```

### Create/Change app component

```bash

```

```tsx
import { Header } from "./components/Header";

function App() {
  return (
    <div id="app">
      <AppContextProvider>
        <Header />
        <div className="content"></div>
      </AppContextProvider>
    </div>
  );
}

export default App;
``` 