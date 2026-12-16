# Use Velocity's API

The base URL is `https://api.vty.dev`. There is no account and no worker key for an editor.

`GET /v1/health` should answer with `"ok": true` and `"accounts": false`. That means the queue is up. It does not mean a worker is waiting. A job stays `queued` until a velocity-engine worker claims it.

## Editor

Submit the job with no bearer. The reply includes `job_id`, `state: "holding"`, and a `read_token`. Send the save to `POST /v1/artifacts` with that token, `X-Velocity-Job`, and `X-Velocity-Name`. The job then becomes `queued`.

Poll `GET /v1/jobs/{job_id}/result` with the same token until `state` is `completed`, `failed`, or `cancelled`. Download `save-tree` after decrypt, or `save-image` after encrypt, from `GET /v1/jobs/{job_id}/outputs/{name}`.

The `read_token` works for that job only. It cannot submit another job.

Full request shapes are in the [contract](contract.md).

## Desktop

Desktop uses the same URL for pairing and for save jobs. Settings calls it the Velocity API. Leave it on `https://api.vty.dev` unless you are deliberately using your own broker. An empty value saves the default again. The URL has to be HTTPS. Loopback HTTP is only for a broker on that same computer. Desktop does not store a submit token.

## Console worker

A jailbroken PS5 running velocity-engine enrolls itself with `https://api.vty.dev`. It calls `POST /v1/workers/enroll` with no shared secret, stores the device token, and claims jobs with `POST /v1/workers/claim`. Nothing dials in to the console.

Save jobs are claimed while API help is on. Pairing-key jobs are a separate claim to the same host, with `"capabilities": ["pairing-keys"]`.

To aim that console at a different broker, set `broker_url` on the manager's API help. Any URL other than loopback has to be `https://`. The console then enrolls there instead. See [Run your own](your-own-api.md).
