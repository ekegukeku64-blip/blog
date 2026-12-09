---
title: "veristack-ai/id-document-verification-api-python"
owner: "veristack-ai"
name: "id-document-verification-api-python"
fullName: "veristack-ai/id-document-verification-api-python"
description: "ID document verification API examples for Python: OCR, MRZ and barcode reading, document liveness, ID + selfie verification and CSV batch export."
sourceUrl: "https://github.com/veristack-ai/id-document-verification-api-python"
stars: 240
forks: 108
language: "Python"
topics: ["api-client", "document-liveness", "document-verification", "drivers-license", "id-verification", "identity-verification", "kyc", "mrz"]
license: "MIT"
homepage: "https://veristack.id/apis/id-document-recognition"
defaultBranch: "main"
snapshotDate: "2026-12-09"
pushedAt: "2026-12-08T23:42:50Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# ID document verification API examples for Python: OCR, MRZ, barcode, document liveness and ID + selfie verification

*图片：License: MIT*
*图片：Python 3.9+*
[*图片：API docs*](https://veristack.id/docs?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=badge#document)

Runnable Python examples and a browser demo for the [Veristack ID document recognition API](https://veristack.id/apis/id-document-recognition?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=intro). Recognise passports, ID cards and driver's licenses and read their data from the printed zone, the MRZ and barcodes, check that a document is a genuine original (printed copies, screen replays, swapped portraits) with document liveness, and verify a person in one call: read the ID, check the selfie is live and match it to the photo on the ID. Python 3.9+, only `requests`.

**[Get an API key](https://veristack.id/get-api-key?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=quicklinks)** |
**[API reference](https://veristack.id/docs?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=quicklinks#document)** |
**[Try it in the browser](https://veristack.id/playground?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=quicklinks)** |
**[Step-by-step guide](https://veristack.id/guides/read-id-document-mrz?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=quicklinks)**

| Endpoint | What it does | Client method |
|---|---|---|
| `POST /documents/read` | Recognises the ID and reads its printed, MRZ and barcode fields (`front`, optional `back`) | `read_document(front, back=None)`, `read_document_base64()` |
| `POST /documents/liveness` | Scores one document photo for printed copies, screen replays and portrait swaps (`image`) | `document_liveness(image)` |
| `POST /verify` | Reads the ID, checks the selfie is live and matches it to the ID photo, optionally with document liveness | `verify_identity(front, selfie)` |

## Setup

```bash
python -m venv .venv && .venv\Scripts\activate      # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env                              # macOS/Linux: cp; then set VERISTACK_API_KEY
```

## Command-line examples

With no arguments, each script uses the specimen documents in `samples/`.

```bash
python examples/read.py                              # NV license front + back
python examples/read.py id_front.jpg id_back.jpg     # add --json for the raw response
python examples/liveness.py id_front.jpg id_back.jpg # one check per image
python examples/verify.py id_front.jpg selfie.jpg    # one call: document, selfie liveness, face match
python examples/verify.py id_front.jpg selfie.jpg id_back.jpg --document-liveness
python examples/batch.py ./my-scans                  # every image in a folder -> out/documents.csv
```

`read.py` prints the document type, the holder fields with an expiry flag, and every field
grouped by where it was read: the printed zone, the MRZ and the barcode. With no arguments,
`verify.py` uses a sample document and a sample selfie of someone else, so its face match fails.
Use your own ID and selfie to see a pass.

## Browser demo

```bash
python web/server.py      # http://localhost:3042
```

It has three tabs. **Read document** shows the document type, expiry and specimen badges, the
holder fields and the printed, MRZ and barcode fields. **Document liveness** shows the decision
and each score. **Verify identity** sends an ID and a selfie to `/verify` and shows each check.
`web/server.py` forwards only these three endpoints and adds `X-API-Key` on the server. The page
(`web/public/`) is HTML and JavaScript. It uses `web/lib/parse.js`, the JavaScript twin of
`veristack/parse.py`.

## Using the client

```python
from veristack import Veristack, VeristackError, split_fields, summarize

vs = Veristack(api_key="...")

doc = vs.read_document("front.jpg", "back.jpg")      # paths, bytes or file objects
s = summarize(doc)                 # {"document", "name", "number", "expiry", "expired", "masked", ...}
mrz = split_fields(doc["fields"]).get("MRZ", {})

live = vs.document_liveness("front.jpg")
live["decision"]                   # "genuine" or "suspected_attack"

try:
    res = vs.verify_identity("front.jpg", "selfie.jpg", check_document_liveness=True)
    res["decision"]                # "pass", "review" or "fail"
except VeristackError as e:
    print(e.status, e.code, e.request_id)
```

## Reading the responses

- `/documents/read`: `status` is `ok` or `not_recognized`. `fields` holds every text field found, under the engine's own names, which vary by document. Names with an `MRZ.` or `Barcode.` prefix come from those zones. The top-level values (`full_name`, `date_of_expiry`, `is_expired`, ...) can be `None`, so `summarize()` falls back to `fields`.
- Identifying values are masked (`pii_redacted: true`, for example `D*******9`). Document name, issuing state, and issue and expiry dates are not masked. Portrait crops are not returned: to match a selfie, send the document photo itself to face compare, or use `/verify`.
- `/documents/liveness`: `decision` is `genuine` or `suspected_attack`. For each score, higher means that attack is less likely. `flagged` lists the scores below the threshold (default 0.5), and a `None` score was not checked.
- `/verify`: `decision` is `fail` if any check failed, `review` if a check could not run, otherwise `pass`. Each check's `passed` is `True`, `False` or `None`. It is priced as the sum of the checks it runs.
- Errors look like `{"error": {"code", "message"}, "request_id"}` and raise `VeristackError`. `401` means a bad key, `402` a balance that is too low, `413` an image over 10 MB or 40 megapixels, `422` an unreadable image, and `503` an engine that can't serve the request right now. Failed requests are not charged.

The `doc-*.jpg` images are specimen documents with sample data. `selfie-sample.jpg` comes from
Wikimedia Commons under CC BY-SA. See `samples/ATTRIBUTION.txt`.

## Learn more

- [Product page](https://veristack.id/apis/id-document-recognition?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=learn-more)
- [Guide: Read an ID document and its MRZ](https://veristack.id/guides/read-id-document-mrz?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=learn-more)
- [Document Liveness API](https://veristack.id/apis/document-liveness?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=learn-more)
- [KYC onboarding use case](https://veristack.id/use-cases/kyc-onboarding?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=learn-more)
- [Marketplace user verification use case](https://veristack.id/use-cases/marketplace-user-verification?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=learn-more)
- [API reference](https://veristack.id/docs?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=learn-more#document)
- [Pricing](https://veristack.id/pricing?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=learn-more)

## Other Veristack examples

- Face recognition (JavaScript)
- Face recognition (Python)
- ID document verification (JavaScript)
- Synthetic test documents (JavaScript)
- Synthetic test documents (Python)

## About Veristack

[Veristack](https://veristack.id/?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=about) provides developer APIs for face recognition, face liveness,
ID document verification and synthetic test documents, all behind one API key.
Questions or integration help: [veristack.id](https://veristack.id/?utm_source=github&utm_medium=readme&utm_campaign=id-document-verification-api-python&utm_content=contact).
