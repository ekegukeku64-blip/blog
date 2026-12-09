---
title: "veristack-ai/id-document-verification-api-javascript"
owner: "veristack-ai"
name: "id-document-verification-api-javascript"
fullName: "veristack-ai/id-document-verification-api-javascript"
description: "ID document verification API examples for Node.js: OCR, MRZ and barcode reading, document liveness and ID + selfie verification, with a browser demo."
sourceUrl: "https://github.com/veristack-ai/id-document-verification-api-javascript"
stars: 241
forks: 109
language: "JavaScript"
topics: ["api-client", "document-liveness", "document-verification", "drivers-license", "id-verification", "identity-verification", "javascript", "kyc"]
license: "MIT"
homepage: "https://veristack.id/apis/id-document-recognition"
defaultBranch: "main"
snapshotDate: "2026-12-09"
pushedAt: "2026-12-08T23:42:45Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# ID document verification API examples for Node.js: OCR, MRZ, barcode, document liveness and ID + selfie verification

*图片：License: MIT*
*图片：Node.js 20+*
[*图片：API docs*](https://veristack.id/docs?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=badge#document)

Runnable Node.js examples and a browser demo for the [Veristack ID document recognition API](https://veristack.id/apis/id-document-recognition?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=intro). Recognise passports, ID cards and driver's licenses and read their data from the printed zone, the MRZ and barcodes, check that a document is a genuine original (printed copies, screen replays, swapped portraits) with document liveness, and verify a person in one call: read the ID, check the selfie is live and match it to the photo on the ID. No dependencies, Node.js 20+.

**[Get an API key](https://veristack.id/get-api-key?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=quicklinks)** |
**[API reference](https://veristack.id/docs?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=quicklinks#document)** |
**[Try it in the browser](https://veristack.id/playground?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=quicklinks)** |
**[Step-by-step guide](https://veristack.id/guides/read-id-document-mrz?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=quicklinks)**

| Endpoint | What it does | Client method |
|---|---|---|
| `POST /documents/read` | Recognises the ID and reads its printed, MRZ and barcode fields (`front`, optional `back`) | `readDocument(front, back?)`, `readDocumentBase64()` |
| `POST /documents/liveness` | Scores one document photo for printed copies, screen replays and portrait swaps (`image`) | `documentLiveness(image)` |
| `POST /verify` | Reads the ID, checks the selfie is live and matches it to the ID photo, optionally with document liveness | `verifyIdentity({ documentFront, selfie })` |

## Setup

```bash
cp .env.example .env     # set VERISTACK_API_KEY
```

## Command-line examples

With no arguments, each script uses the specimen documents in `samples/`.

```bash
npm run read                                  # NV license front + back
npm run read -- id_front.jpg id_back.jpg      # your own (add --json for the raw response)
npm run liveness -- id_front.jpg id_back.jpg  # one check per image
npm run verify -- id_front.jpg selfie.jpg     # one call: document, selfie liveness, face match
npm run verify -- id_front.jpg selfie.jpg id_back.jpg --document-liveness
npm run batch -- ./my-scans                   # every image in a folder -> out/documents.csv
```

`read` prints the document type, the holder fields with an expiry flag, and every field grouped
by where it was read: the printed zone, the MRZ and the barcode. With no arguments, `verify`
uses a sample document and a sample selfie of someone else, so its face match fails. Use your own
ID and selfie to see a pass.

## Browser demo

```bash
npm run web       # http://localhost:3032
```

- **Read document:** shows the document type, expiry and specimen badges, the holder fields, and the printed, MRZ and barcode fields.
- **Document liveness:** shows the genuine or suspected-attack decision and a bar for each score, with the flagged ones marked.
- **Verify identity:** sends an ID and a selfie to `/verify` and shows the decision, each check with its detail, and the document it read.

The browser only talks to `web/server.js`, which adds `X-API-Key` and forwards only these three
endpoints. The page and the CLI share the result helpers in `src/shared/parse.js`, which the
server publishes at `/lib/parse.js`.

## Using the client

```js
import { Veristack, summarize, splitFields } from "./src/veristack.js";

const vs = new Veristack({ apiKey: process.env.VERISTACK_API_KEY });

const doc = await vs.readDocument("front.jpg", "back.jpg");
const s = summarize(doc);           // { document, name, number, expiry, expired, masked, ... }
const { printed, MRZ } = splitFields(doc.fields);

const live = await vs.documentLiveness("front.jpg");
live.decision;                      // "genuine" or "suspected_attack"

const res = await vs.verifyIdentity({ documentFront: "front.jpg", selfie: "selfie.jpg" });
res.decision;                       // "pass", "review" or "fail"
res.checks;                         // [{ name: "face_match", passed: true, detail: "..." }, ...]
```

## Reading the responses

- `/documents/read`: `status` is `ok` or `not_recognized`. `fields` holds every text field found, under the engine's own names, which vary by document. Names with an `MRZ.` or `Barcode.` prefix come from those zones. The top-level values (`full_name`, `date_of_expiry`, `is_expired`, ...) can be `null`, so `summarize()` falls back to `fields`.
- Identifying values are masked (`pii_redacted: true`, for example `D*******9`). Document name, issuing state, and issue and expiry dates are not masked. Portrait crops are not returned: to match a selfie, send the document photo itself to face compare, or use `/verify`.
- `/documents/liveness`: `decision` is `genuine` or `suspected_attack`. For each score, higher means that attack is less likely. `flagged` lists the scores below the threshold (default 0.5), and a `null` score was not checked.
- `/verify`: `decision` is `fail` if any check failed, `review` if a check could not run, otherwise `pass`. Each check's `passed` is `true`, `false` or `null`. It is priced as the sum of the checks it runs.
- Errors look like `{"error": {"code", "message"}, "request_id"}`. `401` means a bad key, `402` a balance that is too low, `413` an image over 10 MB or 40 megapixels, `422` an unreadable image, and `503` an engine that can't serve the request right now. Failed requests are not charged. Quote the `request_id` if you contact support.

The `doc-*.jpg` images are specimen documents with sample data. `selfie-sample.jpg` comes from
Wikimedia Commons under CC BY-SA. See `samples/ATTRIBUTION.txt`.

## Learn more

- [Product page](https://veristack.id/apis/id-document-recognition?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=learn-more)
- [Guide: Read an ID document and its MRZ](https://veristack.id/guides/read-id-document-mrz?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=learn-more)
- [Document Liveness API](https://veristack.id/apis/document-liveness?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=learn-more)
- [KYC onboarding use case](https://veristack.id/use-cases/kyc-onboarding?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=learn-more)
- [Marketplace user verification use case](https://veristack.id/use-cases/marketplace-user-verification?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=learn-more)
- [API reference](https://veristack.id/docs?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=learn-more#document)
- [Pricing](https://veristack.id/pricing?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=learn-more)

## Other Veristack examples

- Face recognition (JavaScript)
- Face recognition (Python)
- ID document verification (Python)
- Synthetic test documents (JavaScript)
- Synthetic test documents (Python)

## About Veristack

[Veristack](https://veristack.id/?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=about) provides developer APIs for face recognition, face liveness,
ID document verification and synthetic test documents, all behind one API key.
Questions or integration help: [veristack.id](https://veristack.id/?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-javascript&utm_content=contact).
