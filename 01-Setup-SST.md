# Setup Serverless Stack (SST)

### Create a new SST project

```bash
npx create-sst@latest --template=minimal/typescript-starter sst-rekognition
cd sst-rekognition
npm install
```

### Install additional packages

```bash
npm install uuid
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

### Ensure Prettier Double Quotes

```bash
code ./.prettierrc.json
```

```json
{
  "singleQuote": false
}
```