# Results Pooling

### Diagram

![Results UI](https://user-images.githubusercontent.com/2099381/190881348-5addd437-c18e-46bc-ad76-4ad4dc96a867.svg)

### Create pooling hook

```bash
code ./frontend/src/hooks/usePooling.ts
```

```ts
import { useEffect, useState } from "react";

type UsePoolingParams = {
  startTrigger: boolean;
  stopConditional: Function;
  action: Function;
  callback: Function;
  interval: number;
};

export const usePooling = ({
  startTrigger,
  stopConditional,
  action,
  callback,
  interval,
}: UsePoolingParams) => {
  const [pooling, setPooling] = useState(false);

  let poolingTimeout: NodeJS.Timeout;

  useEffect(() => {
    if (startTrigger) {
      startPooling();
    }
  }, [startTrigger]);

  const startPooling = async () => {
    if (stopConditional()) {
      setPooling(false);
      callback();
      clearTimeout(poolingTimeout);
      return;
    }

    setPooling(true);
    await action();
    poolingTimeout = setTimeout(() => {
      startPooling();
    }, interval);
  };

  return {
    startPooling,
    pooling,
  };
};
```

### Add pooling to results

```bash
code ./frontend/src/components/Results.tsx
```

```tsx
...
import { useAppContext } from "../contexts/AppContext";
import { usePooling } from "../hooks/usePooling";

type Result = {
  Items: Item[];
};

const poolingInterval = 3_000;

export const Results: React.FC = () => {
  const { uploadId, setSelectedItem } = useAppContext();

  ...

  // More info: https://medium.com/programming-essentials/how-to-access-the-state-in-settimeout-inside-a-react-function-component-39a9f031c76f
  const resultRef = useRef(result);
  resultRef.current = result;

  const findUploadIdInResult = () => {
    return resultRef.current?.Items.find((item) => item.id === uploadId);
  };

  const poolingCallback = () => {
    setSelectedItem(findUploadIdInResult());
  };

  const { pooling } = usePooling({
    startTrigger: Boolean(uploadId),
    action: fetchItems,
    stopConditional: findUploadIdInResult,
    callback: poolingCallback,
    interval: poolingInterval,
  });

  useEffect(() => {
    fetchItems();
  }, []);

  return (
    <div id="results">
      <Status
        status={[
          {
            condition: fetching,
            message: "Loading...",
          },
          {
            condition: pooling,
            message: `Next fetch in ${poolingInterval / 1000}s...`,
          },
        ]}
      />
      ...
    </div>
  );
};
```

### Preview

<table>
  <tr>
    <td>Pooling after upload</td>
    <td>Updated results</td>
  </tr>
  <tr>
    <td><img width="1280" alt="image" src="https://user-images.githubusercontent.com/2099381/190880016-64f86376-5482-4463-aeeb-f99e65a8b967.png"></td>
    <td><img width="1280" alt="image" src="https://user-images.githubusercontent.com/2099381/190880554-e588a7e9-5e52-4c5e-a74e-6cde41efdf09.png"></td>
  </tr>
</table>

### Commit

```bash
git add .
git commit -m "Results Pooling"
```

### Finish! 🏁