# Results Pooling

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
import { useEffect, useRef } from "react";
import { Item } from "../../../types/Item";
import { useFetch } from "../hooks/useFetch";
import { usePooling } from "../hooks/usePooling";
import { useAppContext } from "../contexts/AppContext";
import { ResultsItem } from "./ResultsItem";
import { Status } from "./Status";

type Result = {
  Items: Item[];
};

const poolingInterval = 3_000;

export const Results: React.FC = () => {
  const { uploadId, setSelectedItem } = useAppContext();

  const { fetchItems, fetching, result, error } = useFetch<Result>(
    import.meta.env.VITE_API_URL
  );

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
      <h2>Results ({result?.Items ? result.Items.length : "..."})</h2>
      {error ? (
        <div className="box error">{error.message}</div>
      ) : (
        <div className="scrollable">
          <ul className="results">
            {result?.Items?.map((item) => (
              <ResultsItem key={item.id} item={item} />
            ))}
          </ul>
        </div>
      )}
    </div>
  );
};
```