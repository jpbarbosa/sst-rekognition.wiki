# Context

### Create context

```bash
code ./frontend/src/contexts/AppContext.tsx
```

```tsx
import React, { createContext, useContext, useState } from "react";
import { Item } from "../../../types/Item";

type AppContextInterface = {
  uploadId?: string;
  setUploadId: Function;
  selectedItem?: Item;
  setSelectedItem: Function;
};

const AppContext = createContext<AppContextInterface>({
  setUploadId: () => {},
  setSelectedItem: () => {},
});

type AppContextProviderProps = {
  children: React.ReactNode;
};

export const AppContextProvider: React.FC<AppContextProviderProps> = ({
  children,
}) => {
  const [uploadId, setUploadId] = useState();
  const [selectedItem, setSelectedItem] = useState<Item>();

  return (
    <AppContext.Provider
      value={{ uploadId, setUploadId, selectedItem, setSelectedItem }}
    >
      {children}
    </AppContext.Provider>
  );
};

export const useAppContext = () => useContext(AppContext);
```

### Add context to the app

```bash
code ./frontend/src/App.tsx
```

```tsx
import { Header } from "./components/Header";
import { Upload } from "./components/Upload";
import { Results } from "./components/Results";
import { AppContextProvider } from "./contexts/AppContext";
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