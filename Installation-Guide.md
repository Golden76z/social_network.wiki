# React + Next.js + Electron + TypeScript + Tailwind Setup

This guide provides a complete setup for building a desktop application with:
- React (via Next.js)
- Electron
- TypeScript
- Tailwind CSS

## Prerequisites

- Node.js v18 or later
- npm or yarn
- Git (for version control)

## Step 1: Create Next.js Project with TypeScript and Tailwind

```bash
npx create-next-app@latest my-electron-app --ts --tailwind
cd my-electron-app
```

## Step 2: Install Electron Dependencies

```bash
npm install electron electron-builder --save-dev
npm install @types/electron @types/node --save-dev
npm install wait-on concurrently --save-dev
```

## Step 3: Project Structure

```
my-electron-app/
├── public/
│   ├── electron.ts          # Electron main process
│   └── preload.ts           # Preload script
├── src/
│   └── ...                  # Next.js files
├── next.config.js
├── package.json
├── tsconfig.json
└── README.md
```

## Step 4: Configure next.config.js

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'export',
  distDir: 'out',
  images: {
    unoptimized: true,
  },
  // Enable React Strict Mode
  reactStrictMode: true,
}

module.exports = nextConfig
```

## Step 5: Set Up Electron Main Process

Create `public/electron.ts`:

```typescript
import { app, BrowserWindow, ipcMain } from 'electron'
import path from 'path'

let mainWindow: BrowserWindow | null

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      nodeIntegration: false,
      contextIsolation: true,
    },
  })

  // Load the app
  if (process.env.NODE_ENV === 'development') {
    mainWindow.loadURL('http://localhost:3000')
    mainWindow.webContents.openDevTools()
  } else {
    mainWindow.loadFile(path.join(__dirname, '../out/index.html'))
  }

  mainWindow.on('closed', () => {
    mainWindow = null
  })
}

app.whenReady().then(createWindow)

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit()
})

app.on('activate', () => {
  if (mainWindow === null) createWindow()
})

// IPC Communication Example
ipcMain.handle('get-app-version', () => {
  return app.getVersion()
})
```

## Step 6: Create Preload Script

Create `public/preload.ts`:

```typescript
import { contextBridge, ipcRenderer } from 'electron'

contextBridge.exposeInMainWorld('electronAPI', {
  getAppVersion: () => ipcRenderer.invoke('get-app-version')
})
```

## Step 7: Update package.json

```json
{
  "name": "my-electron-app",
  "version": "1.0.0",
  "main": "public/electron.js",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "electron:dev": "concurrently \"next dev\" \"wait-on http://localhost:3000 && electron .\"",
    "electron:build": "next build && electron-builder",
    "electron:start": "electron .",
    "postinstall": "electron-builder install-app-deps"
  },
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "tailwindcss": "^3.3.0"
  },
  "devDependencies": {
    "@types/electron": "^1.6.10",
    "@types/node": "^20.0.0",
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "autoprefixer": "^10.4.0",
    "concurrently": "^8.0.0",
    "electron": "^28.0.0",
    "electron-builder": "^24.0.0",
    "postcss": "^8.4.0",
    "typescript": "^5.0.0",
    "wait-on": "^7.0.0"
  },
  "build": {
    "appId": "com.example.myapp",
    "productName": "My Electron App",
    "files": [
      "out/**/*",
      "public/**/*",
      "package.json"
    ],
    "directories": {
      "buildResources": "public"
    },
    "win": {
      "target": "nsis"
    },
    "mac": {
      "target": "dmg",
      "category": "public.app-category.developer-tools"
    },
    "linux": {
      "target": "AppImage"
    }
  }
}
```

## Step 8: TypeScript Configuration

Update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "types": ["node", "electron"]
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", "public/electron.ts"],
  "exclude": ["node_modules"]
}
```

## Step 9: Create Type Declarations

Create `src/electron.d.ts`:

```typescript
declare interface Window {
  electronAPI: {
    getAppVersion: () => Promise<string>
  }
}
```

## Step 10: Example Component with IPC

Create `src/components/VersionDisplay.tsx`:

```tsx
import { useEffect, useState } from 'react'

export default function VersionDisplay() {
  const [version, setVersion] = useState<string>('')

  useEffect(() => {
    const getVersion = async () => {
      if (window.electronAPI) {
        const v = await window.electronAPI.getAppVersion()
        setVersion(v)
      }
    }
    getVersion()
  }, [])

  return (
    <div className="p-4 bg-gray-100 rounded-lg">
      <h2 className="text-lg font-semibold mb-2">App Version</h2>
      <p className="text-blue-600">{version || 'Not running in Electron'}</p>
    </div>
  )
}
```

## Running the Application

**Development Mode:**
```bash
npm run electron:dev
```

**Production Build:**
```bash
npm run build
npm run electron:build
```

## Additional Notes

1. **Security Best Practices**:
   - Always use contextBridge for IPC communication
   - Keep nodeIntegration disabled in renderer processes
   - Validate all IPC messages

2. **Packaging**:
   - The `electron-builder` config supports creating installers for Windows (NSIS), macOS (DMG), and Linux (AppImage)
   - Add icons by placing them in `public/icons/` and referencing in package.json

3. **Environment Variables**:
   - Use `NEXT_PUBLIC_` prefix for variables needed in the renderer process
   - Access Node.js environment variables only in the Electron main process

4. **Native Modules**:
   - If you need native modules, run `npm run postinstall` after installing them