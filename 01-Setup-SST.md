# Setup Serverless Stack (SST)

### Create a new SST project

```bash
npx create-sst@latest sst-rekognition
cd sst-rekognition
npm install
```

### Project structure

* `frontend` (React app)
  * `public`
  * `src`
* `services` 
  * `functions` (Lambda functions)
* `stacks` (SST stack)
  * `resources`
  * `MyStack.ts`
  * `index.ts`
* `types`
