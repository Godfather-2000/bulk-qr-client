# BulkQR Python SDK (`bulk-qr-client`)

Generate print-ready bulk QR code sheets and PDF labels in one API call—without wrestling with PDF grid math, DPI scaling, or local image-processing libraries.

> **Benchmark:** Generates and paginates **100 print-ready labeled QR codes** into a ready-to-print PDF in **1–2 seconds max** with zero heavy client dependencies.

---

## ⚡ Quickstart

### 1. Installation
```bash
pip install git+[https://github.com/Godfather-2000/bulk-qr-client.git@main](https://github.com/Godfather-2000/bulk-qr-client.git@main)
```
For local editable development: 
```Bash 
pip install -e .
```
2. Generate Labels
 ```Python
from bulkqr import BulkQRClient

client = BulkQRClient(api_key="your_api_key_here")

items = [
    {"data": "[https://example.com/item/001](https://example.com/item/001)", "label": "SKU-001: Widget A"},
    {"data": "[https://example.com/item/002](https://example.com/item/002)", "label": "SKU-002: Widget B"},
]

client.generate_labels(items=items, output_file="inventory_labels.pdf")
print("Saved inventory_labels.pdf")
```
Supports up to `100 QR labels` per request.                                                                                                                              

## Using Cursor, Claude, or Windsurf? 
Paste this into your AI coding assistant to wire BulkQR into your project automatically:                                                                   
```
Install git+https://github.com/Godfather-2000/bulk-qr-client.git@main and use BulkQRClient(api_key=os.environ["BULKQR_API_KEY"]) from bulkqr to call client.generate_labels(items=[{"data": ..., "label": ...}], output_file="labels.pdf"). Catch OutOfCreditsError, RateLimitError, and BulkQRError from bulkqr.exceptions.      
```
### 🛡️ Error Handling:
bulk-qr-client maps HTTP status codes and network failures directly to clean, descriptive Python exceptions: P
```Python
from bulkqr import BulkQRClient
from bulkqr.exceptions import (
    BulkQRError,
    InvalidAPIKeyError,
    OutOfCreditsError,
    RateLimitError,
    ServiceBusyError,
)

client = BulkQRClient(api_key="your_api_key_here")

try:
    client.generate_labels(items=items, output_file="inventory_labels.pdf")
except InvalidAPIKeyError:
    print("Error: Invalid or missing API key.")
except OutOfCreditsError:
    print("Error: Out of credits. Please top up your account.")
except RateLimitError:
    print("Error: Rate limit exceeded. Slow down your requests.")
except ServiceBusyError:
    print("Error: Server is busy handling concurrent requests. Retry shortly.")
except BulkQRError as e:
    print(f"SDK/Network Error: {e}")
 ```   

| Exception | HTTP Status | Cause |
| --- | --- | --- |
| `InvalidAPIKeyError` | 401 | API key is missing, revoked, or invalid |
| `OutOfCreditsError` | 402 | Account has exhausted available credits |
| `NotFoundError` | 404 | Endpoint path or resource not found |
| `InvalidInputError` | 422 | Malformed payload or input formatting issue |
| `RateLimitError` | 429 | Request rate limit exceeded |
| `ServiceBusyError` | 503 | Service is busy handling concurrent requests |
| `InternalServerError` | 500–599 | Unhandled server error |
| `BulkQRError` | — | Base class; also raised on network disconnections or timeouts |


>*🔑 Getting an API Key* :
To request a free trial API key with test credits included, open an issue in this repository (I'll keep a google form later ).

## ⚖️ License
### Distributed under the `MIT License`. See `LICENSE` for details.
