# captcha-recognition browser OCR assets

Versioned public copies of the model and browser runtime artifacts used for the local ONNX OCR prototype. This repository contains static assets only; it does not authorize recognition or contain captcha samples.

## Contents and provenance

- `assets/models/ddddocr/1.4.11/common_old.onnx`: extracted from the `ddddocr==1.4.11` Python wheel used by captcha-recognition. Its bytes match `wed0n/cuit_captcha` `dist/model.onnx` at commit `445e8bac849e0018ca7bdd287dad23be5b3f2d6d` (SHA-256 `b1d5e1344954355b10b40632062b8a9def06bcc33229fb667274662bf31dcf3f`).
- `assets/onnxruntime-web/1.20.1/dist/ort.min.js`
- `assets/onnxruntime-web/1.20.1/dist/ort-wasm-simd-threaded.mjs`
- `assets/onnxruntime-web/1.20.1/dist/ort-wasm-simd-threaded.wasm`

The ONNX Runtime Web files are from the npm package `onnxruntime-web@1.20.1`. Only the assets currently referenced by the local prototype are mirrored here. Third-party license notices are retained in `licenses/`.

## Immutable jsDelivr URLs

Use a full Git commit SHA in the `@<commit-sha>` segment. Do not use `@main` for a production pin.

```text
https://cdn.jsdelivr.net/gh/crazy-husky/resource-pool@<commit-sha>/assets/models/ddddocr/1.4.11/common_old.onnx
https://cdn.jsdelivr.net/gh/crazy-husky/resource-pool@<commit-sha>/assets/onnxruntime-web/1.20.1/dist/ort.min.js
https://cdn.jsdelivr.net/gh/crazy-husky/resource-pool@<commit-sha>/assets/onnxruntime-web/1.20.1/dist/ort-wasm-simd-threaded.mjs
https://cdn.jsdelivr.net/gh/crazy-husky/resource-pool@<commit-sha>/assets/onnxruntime-web/1.20.1/dist/ort-wasm-simd-threaded.wasm
```

Verify downloaded files against `SHA256SUMS` before execution. The model and runtime remain separately versioned so their hashes can be pinned and updated independently.

## Licensing

- Model provenance: MIT-licensed `wed0n/cuit_captcha` revision listed above; see `licenses/cuit-captcha-MIT.txt`.
- The `ddddocr` wheel carries its MIT license; see `licenses/ddddocr-MIT.txt`.
- ONNX Runtime Web is MIT licensed; the upstream third-party notice file is included at `licenses/onnxruntime-ThirdPartyNotices.txt`.

## Distribution note

This is a GitHub/jsDelivr delivery experiment, not a production availability guarantee. jsDelivr's acceptable-use rules and file/package limits apply. The model and WASM are large static files; use only for the project's model assets, avoid general-purpose bulk downloads, and keep the controlled origin/CDN fallback and server-issued local-recognition lease independent from these public URLs.
