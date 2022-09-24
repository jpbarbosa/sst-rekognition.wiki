# Labels UI

### Diagram

![Results UI](https://user-images.githubusercontent.com/2099381/190881348-5addd437-c18e-46bc-ad76-4ad4dc96a867.svg)

### Create labels component

```bash
code ./frontend/src/components/Labels.tsx
```

```tsx
import { useAppContext } from "../contexts/AppContext";
import { LabelsItem } from "./LabelsItem";

export const Labels: React.FC = () => {
  const { selectedItem } = useAppContext();

  const renderLabels = () => {
    if (!selectedItem) {
      return (
        <div className="box info">
          Select an item from the results list to see its labels.
        </div>
      );
    }
    if (selectedItem.error) {
      return <div className="box error">{selectedItem.error.message}</div>;
    }
    return (
      <ul className="labels">
        {selectedItem.labels?.Labels?.map((label) => (
          <LabelsItem key={label.Name} label={label} />
        ))}
      </ul>
    );
  };

  return (
    <div id="labels">
      <h2>Labels</h2>
      <div className="scrollable">{renderLabels()}</div>
    </div>
  );
};
```

### Create labels item

```bash
code ./frontend/src/components/LabelsItem.tsx
```

```tsx
import { Rekognition } from "aws-sdk";

export type LabelsItemProps = {
  label: Rekognition.Label;
};

export const LabelsItem: React.FC<LabelsItemProps> = ({ label }) => {
  const { Name, Confidence, Instances } = label;

  const confidence = Confidence ? Math.round(Confidence * 10) / 10 : 0;
  const instances = Instances ? Instances.length : 0;

  return (
    <li>
      <div className="bar" style={{ width: `${confidence}%` }}></div>
      <div className="label">
        <span className="name">{Name}</span>
        <span className="info">
          {confidence}%{instances ? ` with ${instances} Instances` : ""}
        </span>
      </div>
    </li>
  );
};
```

### Add labels to the app

```bash
code ./frontend/src/App.tsx
```

```tsx
...
import { Labels } from "./components/Labels";

function App() {
  return (
    <div id="app">
      <AppContextProvider>
        <Header />
        <div className="content">
          <Upload />
          <Results />
          <Labels />
        </div>
      </AppContextProvider>
    </div>
  );
}

export default App;
```

### Running the App

<img width="1280" alt="image" src="https://user-images.githubusercontent.com/2099381/190879176-30c69b8c-dffa-4abf-bd0a-7db350693838.png">

### Commit

```bash
git add .
git commit -m "Labels UI"
```

### Next step

[Results Pooling](12-Results-Pooling)