# Using a Local `pdf.js` Fork with `ng2-pdf-viewer`

This guide shows how to replace the registry `pdfjs-dist` package with your **local pdf.js fork** when developing `ng2-pdf-viewer`.

## 1. Build `pdfjs-dist` from your local `pdf.js` fork

```sh
cd /Users/xxx/applications/pdir/pdf.js

# Install dev deps (once)
pnpm install   # or npm install

# Build the dist package
npx gulp dist

ls build/dist
```

After building, you should have a full `pdfjs-dist` package here:

```
/Users/xxx/applications/pdir/pdf.js/build/dist
```

This directory includes its own `package.json` with `"name": "pdfjs-dist"`.

## 2. Point `ng2-pdf-viewer` to your local build

```sh
cd /Users/xxx/Applications/pdir/ng2-pdf-viewer

# Optional: remove existing registry version
pnpm remove pdfjs-dist

pnpm add /Users/xxx/applications/pdir/pdf.js/build/dist
# Add your local build as the dependency
```

pnpm will link the local `pdfjs-dist` directory into `node_modules/` and update `package.json` to use a local path.

No code changes are required — existing imports like:

```ts
import * as PDFJS from "pdfjs-dist";
import * as PDFJSViewer from "pdfjs-dist/web/pdf_viewer.mjs";
import { GlobalWorkerOptions, getDocument } from "pdfjs-dist";
```

will continue working.

## 3. Run `ng2-pdf-viewer`

```sh
pnpm install
pnpm start
```

The project now uses your local pdf.js fork.

## Optional: `dist-install` (npm-based convenience)

If using npm instead of pnpm:

```sh
cd /Users/xxx/applications/pdir/pdf.js

export PDFJS_INSTALL_PATH=/Users/xxx/Applications/pdir/ng2-pdf-viewer
npm install
npx gulp dist-install
```

This builds `pdfjs-dist` and installs it into your viewer project automatically. For pnpm users, the manual `pnpm add /path/to/build/dist` method is cleaner.
