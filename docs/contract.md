# Contract

Version: `v1`

HTTP JSON, plus raw artifact bytes. No Velocity account.

The recommended base URL is `https://api.vty.dev`. Another broker uses the same paths under its own origin.

## Errors

```json
{"error":{"message":"submit token required"}}
```

| HTTP | When |
| --- | --- |
| 400 | Malformed job, missing artifact name, file could not be attached |
| 401 | Bearer required and missing or wrong |
| 404 | Unknown job or output |
| 409 | Queue refused the job, or cancel is not allowed in this state |
| 429 | This client address is rate limited |
| 503 | Queue or a helper the broker needs is unavailable |

## `GET /v1/health`

Public. No bearer.

```json
{"ok":true,"accounts":false,"version":"0.3.0","tls":false,"queue":{"queued":0,"claimed":0,"completed":0,"failed":0,"cancelled":0,"total":0,"max_jobs":100000}}
```

`tls` here is the broker process. HTTPS may still stop at the proxy in front of it.

## `POST /v1/jobs`

No bearer. If a bearer is sent, it must match the broker's submit token.

Operations: `inspect`, `validate`, `decrypt`, `encrypt`, `resign`, `reregion`, `pairing-keys`.

A save job:

```json
{
  "platform": "ps5",
  "operation": "decrypt",
  "inputs": [{"id": "save", "artifact_id": "pending"}]
}
```

Encrypt, resign, and reregion add `options` when they need them. `account_id` is 16 hex characters. `title_id` is the new title id for reregion. Resign that should return an image sets `"output_image": "true"`.

```json
{"job_id":"api-1","state":"holding","read_token":"0123456789abcdef0123456789abcdef"}
```

`state` is `holding` until the file is attached. A pairing job is `queued` immediately and still returns `read_token`.

Pairing body:

```json
{
  "platform": "ps5",
  "operation": "pairing-keys",
  "client_value": "00112233445566778899aabbccddeeff",
  "server_value": "ffeeddccbbaa99887766554433221100",
  "address": "192.168.1.10",
  "host_id": "68286C12B3D0"
}
```

`client_value` and `server_value` are 32 hex characters. `address` is the PlayStation IPv4 address. `host_id` is optional.

A job submitted with the submit token is `queued` and the reply omits `read_token`. Editors should not do that.

## `POST /v1/artifacts`

Attaches the save for a holding job.

- `Authorization: Bearer <read_token>`
- `X-Velocity-Job: <job_id>`
- `X-Velocity-Name`: file name, letters, numbers, `.`, `-`, `_`, at most 60 characters
- Optional `X-Velocity-Sha256`. A mismatch is rejected.
- Body: raw bytes. Decrypt sends the sealed image. Encrypt sends a stored zip (method 0, not deflated) of the decrypted folder, including `sce_sys`, `PS5IMAGE`, and `chives.json`.

```json
{"artifact_id":"art-1","size":8388608,"sha256":"..."}
```

After a successful attach, the save job is `queued` and a worker may claim it.

## `GET /v1/jobs/{id}/result`

Bearer is the job's `read_token`.

```json
{"job_id":"api-1","state":"queued","result":null}
```

`state` is `holding`, `queued`, `claimed`, `completed`, `failed`, or `cancelled`. `result` is the worker JSON once the worker has posted one, and `null` before that. A failed worker still returns HTTP 200 with `state` `failed`. The worker error is inside `result`.

`completed` means the worker reported `state` `completed`. Any other worker result state is stored as `failed`.

## `GET /v1/jobs/{id}/outputs/{name}`

Same bearer. `{name}` is an output id from the result, usually `save-tree`, `save-image`, or `transform-report`. A directory output is sent as a zip. The response includes `X-Velocity-Sha256`.

Decrypt's folder is `save-tree`. Encrypt's sealed image is `save-image`.

## `POST /v1/jobs/{id}/cancel`

Same bearer. Cancels a queued or claimed job.

```json
{"ok":true,"state":"cancelled"}
```

## `POST /v1/workers/enroll`

No bearer. The reply is a device token and a worker id. The token is that worker's credential. It is not a pairing code and not a user account.

```json
{"device_token":"...","worker_id":"..."}
```

## `POST /v1/workers/claim`

`Authorization: Bearer <device_token>`.

```json
{
  "wait_ms": 250,
  "address": "192.168.1.10",
  "host_id": "68286C12B3D0",
  "capabilities": ["inspect", "validate", "decrypt", "encrypt", "resign", "reregion"]
}
```

Pairing claims send `"capabilities": ["pairing-keys"]` and the worker's address. `wait_ms` may wait up to 5000 ms. An empty claim is `{"job":null}`.

The broker prefers a pairing job over a save job, and prefers a worker on the PlayStation named in the job. Any enrolled worker that offers `pairing-keys` may claim one, so a stock console can pair while a jailbroken worker derives the keys. Host workers omit `encrypt` and do not offer `pairing-keys`. At most 8 capability names.

A claimed job has a lease. If the worker disappears, the job returns to the queue.

A completed pairing result includes 80 hex `keys`. After 180 seconds the broker redacts the handshake values and the keys.

## `POST /v1/workers/jobs/{id}/result`

Device token. Body is the worker result JSON. The job is `completed` only when that JSON has `"state": "completed"`. Anything else is `failed`.

## Worker artifacts

- `GET /v1/workers/jobs/{id}/artifacts/{artifact_id}` reads a file for a job this worker holds
- `POST /v1/workers/jobs/{id}/artifacts` writes an output for that job

## `POST /v1/accounts/lookup`

Optional. No bearer. Body is `{"psn":"PlayerOne"}`. The reply is `{"psn","accountId"}` with the decimal account id. An account id in the request is rejected. Unknown name is 404. Resolver down is 503.

## Bounds Velocity uses

These are the limits on `api.vty.dev`. A compatible broker should stay in the same range so clients do not have to special-case it.

- JSON body: 64 KiB
- One artifact: 512 MiB
- Artifact store: 16 GiB, then files expire (default TTL one day)
- Live queue: 100000 queued, claimed, or holding jobs
- Finished jobs kept: 5000
- Submit: 600 per minute per client address
- Artifact uploads: 180 per minute
- Requests overall: 4000 per minute
- Failed auth: 20 per minute, then 429

## Listing the whole queue

`GET /v1/queue` and `GET /v1/jobs` need the submit token. Editors do not get that token. They follow one job with its `read_token`.
