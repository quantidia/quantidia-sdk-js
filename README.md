# @quantidia/sdk

JavaScript SDK for integrating Quantidia digital signature into any web application.

[![npm version](https://img.shields.io/npm/v/@quantidia/sdk)](https://www.npmjs.com/package/@quantidia/sdk)
[![license](https://img.shields.io/npm/l/@quantidia/sdk)](./LICENSE)

---

## CDN Integration (no build step)

Add the script tag before your app code. The SDK exposes `window.Quantidia` once loaded.

```html
<script src="https://cdn.jsdelivr.net/npm/@quantidia/sdk/dist/quantidia-sdk.umd.min.js"></script>
```

---

## Quick integration guide

### 1. Load and initialize

```html
<script src="https://cdn.jsdelivr.net/npm/@quantidia/sdk/dist/quantidia-sdk.umd.min.js"></script>
<script>
  // Wait for the SDK to be available on window.Quantidia
  function waitForSdk(maxTries = 60, delayMs = 100) {
    return new Promise((resolve, reject) => {
      function check(triesLeft) {
        if (window.Quantidia) return resolve(window.Quantidia);
        if (triesLeft <= 0) return reject(new Error("SDK did not load"));
        setTimeout(() => check(triesLeft - 1), delayMs);
      }
      check(maxTries);
    });
  }

  async function main() {
    const SDK = await waitForSdk();

    SDK.init({
      baseUrl: "https://YOUR_QUANTIDIA_URL/integration",
      apiBase: "https://YOUR_QUANTIDIA_URL",
      view: "full", // "full" | "restricted" | "gateway"
      flow: "your-flow-id", // provided by Quantidia (see "Flows")
    });

    // SDK is ready
  }

  document.addEventListener("DOMContentLoaded", main);
</script>
```

---

### 2. Load PDF documents into the SDK

```js
// From a file input
const input = document.getElementById("pdf-input");
input.addEventListener("change", async (e) => {
  const files = Array.from(e.target.files);

  SDK.clearDocuments();
  const docIds = await SDK.addDocuments(files);

  console.log("Loaded doc IDs:", docIds);
});
```

```js
// From a URL (fetch → File)
async function fileFromUrl(url, filename) {
  const res = await fetch(url);
  const blob = await res.blob();
  return new File([blob], filename, { type: "application/pdf" });
}

const file = await fileFromUrl("./documents/contract.pdf", "contract.pdf");
SDK.clearDocuments();
const docIds = await SDK.addDocuments([file]);
```

---

### 3. Open the signing modal

#### With username and password

```js
await SDK.openSigningWithLogin({
  authLogin: {
    authReference: {
      environmentId: "your-environment-id",
      userId: "external-user-id",       
      subscriptionId: "subscription-id", 
      companyId: "company-id",           
    },
    authLogin: {
      username: "user@example.com",
      password: "userpassword",
    },
  },
  headersOverride: {
    apiKey: "your-api-key",
    acceptLanguage: "es-AR",
  },
  docId: docIds[0],
  docIds: docIds,
});
```

#### With an access token

```js
await SDK.openSigningWithLogin({
  authLogin: {
    authReference: {
      environmentId: "your-environment-id",
    },
    authLogin: {
      access_token: "eyJhbGci...",
    },
  },
  headersOverride: {
    apiKey: "your-api-key",
  },
  docId: docIds[0],
  docIds: docIds,
});
```

#### Signature positions (`signatureRect`, optional)

`signatureRect` is an **array** of positions, one per signature. The document is signed once per position, all with the same signature (same certificate and same drawing), and one box per position is shown in the modal:

```js
await SDK.openSigningWithLogin({
  // ...auth params
  docId: docIds[0],
  docIds,
  signatureRect: [
    { page: 1, x: 100, y: 300 },
    { page: 2, x: 600, y: 300, w: 200, h: 80 },
  ],
});
```

Each position:

| Field | Required | Description |
|---|---|---|
| `page` | Yes | 1-based page number |
| `x`, `y` | Yes | Top-left corner of the box, in PDF points |
| `w`, `h` | No | Box width and height (default `150 x 100`) |

Coordinates use the **top-left corner of the page as the origin** (`x` grows right, `y` grows down), in PDF points — the same unit as the page size (e.g. an A4 page is `595 x 842`). Entries without `page`, `x` and `y` are ignored. With several documents (`docIds`), the same list of positions is applied to each one.

A single object (`signatureRect: { page, x, y }`) is still accepted and works the same as an array of one.

**Without `signatureRect`** (or with no valid position), `openSigningWithLogin` first opens a screen with the documents so the user places the signatures (one box is ready to drag, and more can be added from the floating button), and then continues to the signing modal as usual. Closing the SDK on that screen rejects the promise with `{ status: "cancelled" }`.

`signatureRect` is also accepted by `SDK.openSigning({ pdfUrl, signatureRect })`.

#### Page location (optional)

`pageLocation` opens the modal with the "Page location" selector already set (the user can still change it). It is optional; when omitted the modal behaves as usual.

```js
pageLocation: "place"                     // where the user places it (default)
pageLocation: "all"                       // every page
pageLocation: "last"                      // last page
pageLocation: "penultimate"               // the page before the last
pageLocation: { pages: "1,3,5-8" }        // custom pages
pageLocation: { text: "Sign here" }       // every page where that text appears
```

| `pageLocation` | Selector in the modal | Signs on |
|---|---|---|
| `"place"` | Where I place it | The page of each `signatureRect`, or where the user placed each signature |
| `"all"` | All pages | Every page |
| `"last"` | Last page | The last page |
| `"penultimate"` | Last before the end | The page before the last |
| `{ pages: "1,3,5-8" }` | Custom pages | Pages 1, 3, 5, 6, 7 and 8 (ranges are expanded; duplicates removed) |
| `{ text: "Sign here" }` | With specific text | Every page that contains that text |

Any option other than `"place"` takes precedence over the `page` of each `signatureRect` (the `x`/`y`/size still apply). With `{ pages }` and several `signatureRect` positions, each position is applied on every listed page.

It can be combined with `signatureRect` (single or array) and is also accepted by `SDK.openSigning`.

> **Known limitations:** several positions are not applied to Keystore documents above 40 MB, and with HSM the backend currently applies only the first signature when several are sent. The "Exclude pages" field of "All pages" cannot be preset.

---

## NPM / ES Module

### Installation

```bash
npm install @quantidia/sdk
```

### Imports

The package ships two entry points:

| Entry point | Contents |
|---|---|
| `@quantidia/sdk` | OpenAPI REST client (generated) |
| `@quantidia/sdk/ui` | Signing UI — `init`, `openSigningWithLogin`, `openSigning`, `addDocument(s)`, `removeDocument`, `clearDocuments`, `close`, `listSignedDocuments`, `getSignedDocumentBytes`, `removeSignedDocument`, `clearSignedDocuments` |

```js
import {
  init,
  addDocuments,
  clearDocuments,
  openSigningWithLogin,
} from "@quantidia/sdk/ui";
```

TypeScript types are included — no `@types` package needed.

---

### 1. Initialize

Call `init()` once, before any other function. The same options apply as in the CDN version.

```js
init({
  baseUrl: "https://YOUR_QUANTIDIA_URL/integration",
  apiBase: "https://YOUR_QUANTIDIA_URL",
  view: "full",        // "full" | "restricted" | "gateway"
  flow: "your-flow-id", // provided by Quantidia (see "Flows")
});
```

| Option | Type | Required | Description |
|---|---|---|---|
| `baseUrl` | `string` | Yes | Base URL of the signing integration endpoint |
| `apiBase` | `string` | Yes | Base URL of the API (without path) |
| `view` | `string` | No | Signing UI view mode (`"full"` default) |
| `flow` | `string` | No (recommended) | Id (UUID) of the flow to run, provided by Quantidia. See [Flows](#flows). Without it, the login + sign flow runs |

> `quantidiaJava` (local Nexu / Java agent) is no longer used. It is still accepted so existing integrations keep working, but it is ignored and logs a warning: remove it from `init()`.

### Flows

`flow` selects which sequence of screens the SDK runs. Each flow has its own id (a UUID), which Quantidia provides to each integrator.

| Flow | Screens |
|---|---|
| Login + sign | Login → place the signatures (only when no `signatureRect` is sent) → sign |

`flow` is optional: without it, or with an id the platform does not know, the login + sign flow runs, exactly as before flows existed. Sending the id you were given is recommended from now on, so new flows can be enabled for your integration without code changes.

---

### 2. Load documents

```js
// From a file input element
fileInput.addEventListener("change", async (e) => {
  const files = Array.from(e.target.files);

  clearDocuments();
  const docIds = await addDocuments(files);

  console.log("Loaded doc IDs:", docIds);
});
```

```js
// From a URL
async function fileFromUrl(url, filename) {
  const res = await fetch(url);
  const blob = await res.blob();
  return new File([blob], filename, { type: "application/pdf" });
}

const file = await fileFromUrl("/documents/contract.pdf", "contract.pdf");
clearDocuments();
const docIds = await addDocuments([file]);
```

`addDocuments(files: File[])` returns `Promise<string[]>` — the list of document IDs to pass to the signing call.

---

### 3. Open the signing modal

#### With username and password

```js
try {
  const result = await openSigningWithLogin({
    authLogin: {
      authReference: {
        environmentId: "your-environment-id",
        userId: "external-user-id",        
        subscriptionId: "subscription-id", 
        companyId: "company-id",           
      },
      authLogin: {
        username: "user@example.com",
        password: "userpassword",
      },
    },
    headersOverride: {
      apiKey: "your-api-key",
      acceptLanguage: "es-AR",
    },
    docId: docIds[0],
    docIds,
  });

  console.log("Signed:", result);
} catch (err) {
  console.error("Signing failed or cancelled:", err.message);
}
```

#### With an access token

```js
const result = await openSigningWithLogin({
  authLogin: {
    authReference: {
      environmentId: "your-environment-id",
    },
    authLogin: {
      access_token: "eyJhbGci...",
    },
  },
  headersOverride: {
    apiKey: "your-api-key",
  },
  docId: docIds[0],
  docIds,
});
```

`openSigningWithLogin` returns a `Promise` that resolves when the user completes signing and rejects if the user cancels or an error occurs.

The modal opens immediately with a loading indicator while the login request is in flight, and loads the signing UI as soon as the login answers. If the user closes the modal during that time, the promise rejects with `{ status: "cancelled" }`.

Both `openSigningWithLogin` and `openSigning` also accept:

- `signatureRect` — array of positions `{ page, x, y, w?, h? }` (signed once per position, same signature). Without it, `openSigningWithLogin` lets the user place the signatures first. See [Signature positions](#signature-positions-signaturerect-optional).
- `pageLocation` — preset for the "Page location" selector (`"place" | "all" | "last" | "penultimate" | { pages } | { text }`). See [Page location](#page-location-optional).

Both are optional and can be combined.

---

### 4. Retrieve signed documents

Signed PDFs never leave the browser automatically — they're kept in an in-memory store so the integrator decides when and how to pick them up. There are two ways to get them:

**a) From the resolved promise.** The `signed` field on the result already lists the signed documents (metadata only, no bytes):

```js
const result = await SDK.openSigningWithLogin({ /* ... */ });
console.log(result.signed);
// [{ id, name, mime, size, createdAt, sourceDocId }, ...]
```

**b) On demand, via the store API.** These are plain functions on `SDK` — same names whether you're using the CDN build (`window.Quantidia`) or the npm/ESM `@quantidia/sdk/ui` import:

```js
// List everything currently stored (metadata only)
const docs = SDK.listSignedDocuments();
// [{ id, name, mime, size, createdAt, sourceDocId }, ...]

// Get the raw bytes for one signed document
const bytes = SDK.getSignedDocumentBytes(docs[0].id); // Uint8Array | null

// Remove one signed document from memory once you're done with it
SDK.removeSignedDocument(docs[0].id);

// Or clear everything at once
SDK.clearSignedDocuments();
```

**Triggering a browser download** (CDN example — no build tooling needed) — wrap the bytes in a `Blob`, turn that into an object URL, and click a hidden `<a download>`:

```js
function downloadSignedDocument(meta) {
  const bytes = SDK.getSignedDocumentBytes(meta.id);
  if (!bytes) return;

  const blob = new Blob([bytes], { type: meta.mime || "application/pdf" });
  const url = URL.createObjectURL(blob);

  const a = document.createElement("a");
  a.href = url;
  a.download = meta.name || "signed.pdf";
  a.click();

  URL.revokeObjectURL(url); // safe to revoke right after click() has fired
}

// Call this once the modal has closed, e.g. after openSigningWithLogin resolves/rejects:
SDK.listSignedDocuments().forEach(downloadSignedDocument);
```

To instead **upload the signed PDF to your own backend** rather than downloading it, skip the `<a>` and just `fetch()` the `Blob` (or the raw `Uint8Array`) to your endpoint — see [`examples/html-cdn/index.html`](./examples/html-cdn/index.html) for a full working page that renders a download link per signed document as soon as the modal closes.

`getSignedDocumentBytes` returns a **copy** of the bytes each time — the original stays in the store until you explicitly remove it. The store is also cleared automatically every time a new signing session is opened (`openSigning` / `openSigningWithLogin`), so make sure you've picked up any bytes you need before starting a new one.

For source documents loaded via `addDocuments`, the equivalent cleanup helpers are `removeDocument(docId)` and `clearDocuments()`.

---

### Bundler notes

**Vite / webpack / Rollup** — no special configuration needed from `@quantidia/sdk ≥ 1.0.8`.

If you are pinned to an older version (`< 1.0.8`), add a manual alias in `vite.config.js` to work around an incorrect exports path in those releases:

```js
// vite.config.js  (only needed for @quantidia/sdk < 1.0.8)
import { defineConfig } from "vite";
import path from "path";
import { fileURLToPath } from "url";

const __dirname = path.dirname(fileURLToPath(import.meta.url));

export default defineConfig({
  resolve: {
    alias: {
      "@quantidia/sdk/ui": path.resolve(
        __dirname,
        "node_modules/@quantidia/sdk/dist/ui.js"
      ),
    },
  },
});
```

---

## Full working example

See [`examples/html-cdn/index.html`](./examples/html-cdn/index.html) for a complete browser integration using only a `<script>` tag.

---

## License

[MIT](./LICENSE) © Quantidia
