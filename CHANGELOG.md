# Changelog

All notable changes to `@quantidia/sdk` will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- New optional `flow` option in `init()`: the id (UUID) of the flow to run, provided by Quantidia to each integrator. Without it, or with an unknown id, the login + sign flow runs exactly as before.
- `signatureRect` now accepts an **array** of positions (`{ page, x, y, w?, h? }[]`) in `openSigningWithLogin()` and `openSigning()`. The document is signed once per position with the same signature (same certificate and drawing); with several documents (`docIds`) the same positions apply to each.
- `signatureRect` is now optional in practice: when it is not sent (or has no valid position), `openSigningWithLogin()` opens a screen to place the signatures on the documents before the signing modal. Closing the SDK on that screen rejects the promise with `{status:"cancelled"}`.
- New optional `pageLocation` parameter to open the modal with the "Page location" selector preset: `"place"`, `"all"`, `"last"`, `"penultimate"`, `{ pages: "1,3,5-8" }` or `{ text: "Sign here" }`. Omitting it keeps the current behavior.
- Exported types `SignatureRectInput` and `PageLocation`.

### Changed
- `signatureRect` is documented as an array (one entry per signature). A single object is still accepted and works the same as an array of one.
- `openSigningWithLogin()` now opens the modal **immediately** with the loading indicator and performs the login in parallel, instead of waiting for the login response before showing anything. Closing the modal (✕ / Escape) while the login is in flight rejects the promise with `{status:"cancelled"}` and no iframe is loaded afterwards.
- `SignatureRect.w` and `SignatureRect.h` are now optional in the type (they already were in the docs; defaults are `150x100`).
- The modal opens taller on short screens (viewport height of 860px or less): 94% of the height instead of 80%, so the document has more room. The width is unchanged. No integration changes needed.

### Deprecated
- `quantidiaJava` option in `init()` (local Nexu / Java agent). It is still accepted so existing integrations keep compiling, but it is ignored and a console warning is logged. Remove it from `init()`.

### Removed
- Nexu support: the SDK no longer relays `NEXU_REQUEST` messages to the local Java agent nor sends `forceNexu` to the iframe.

### Known limitations
- Multiple signature positions are not applied for Keystore documents above 40 MB (the large-file endpoint does not support several signatures yet).
- With HSM, the backend currently applies only the first signature when several are sent in one call.
- The "Exclude pages" field of "All pages" cannot be preset through `pageLocation`.

---

## [1.1.6] - 2026-07-03

### Fixed
- Fortify's WebSocket relay for embedded/iframe mode (`handleFortifyWsOpen` default URL) used port `1337` instead of Fortify's actual port `31337`. This only affected the fallback default (the webapp side always sends the real URL), but was corrected for consistency with the rest of the codebase.

---

## [1.1.4] - 2026-07-03

### Fixed
- The SDK's own close button ("✕" drawn over the iframe) and Escape key now settle the `openSigningWithLogin()` / `openSigning()` promise (resolve with `{status:"signed", signed:[...]}` if documents were signed, reject with `{status:"cancelled"}` otherwise). Previously it called `close()` directly without resolving or rejecting, so the promise hung forever if the user dismissed the modal via that button instead of a `TRUSTHUB_DONE`/`CANCELLED`/`ERROR` message from the iframe.
- `./ui` (and the CDN/UMD build, `window.Quantidia`) now expose `addDocument`, `removeDocument`, `clearDocuments`, `listSignedDocuments`, `getSignedDocumentBytes`, `removeSignedDocument`, `clearSignedDocuments` — previously only available via `import { ... } from "@quantidia/sdk/ui"`, missing from the CDN bundle.

### Documentation
- README: documented how to retrieve/download signed documents (`result.signed`, the store API, and a CDN download-link example).

---

## [1.0.8] - 2026-06-11

### Fixed
- `./ui` export path corrected from `dist/ui.mjs` → `dist/ui.js` so `import from "@quantidia/sdk/ui"` resolves correctly in Vite, webpack and other bundlers

### Added
- NPM / ES Module documentation in README

---

## [1.0.7] - 2026-06-10

### Changed
- CDN URL updated to latest (removed pinned major version tag)
- NPM section note added to README (documentation in progress)

---

## [1.0.6] - 2026-06-10

### Changed
- Build and dependency updates

---

## [1.0.4] - 2024-01-01

### Changed
- Package renamed from `trusthub-sdk-js` to `@quantidia/sdk`
- Build outputs renamed to `quantidia-sdk.*` for consistency
- UMD global renamed from `TrustHub` to `Quantidia` (`window.Quantidia`)
- Added non-minified UMD build (`quantidia-sdk.umd.js`) for debugging
- Added `LICENSE`, `CHANGELOG.md` to published package files
- Fixed `types` field path in `package.json`

### Added
- GitHub Actions workflow for automated NPM publishing
- `browser`, `jsdelivr`, `unpkg` fields in `package.json`
- Professional documentation in `docs/`
- CDN usage example in `examples/html-cdn/`

---

## [1.0.3] - 2024-01-01

### Added
- Initial `./ui` export for embedded signing UI components
- `openSigningWithLogin` supporting simple (user/pass) and advanced (authLogin) modes
- Multi-document signing via `docId` / `docIds` parameters

---

## [1.0.0] - 2024-01-01

### Added
- Initial release
- OpenAPI-generated client for Quantidia REST API
- TypeScript typings
- ESM, CJS, and UMD builds via Webpack
