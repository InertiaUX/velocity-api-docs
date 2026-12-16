# Run your own API

Use [https://api.vty.dev](https://api.vty.dev) unless you have a reason to run a queue yourself. Your own API only helps if you also run a velocity-engine worker that enrolls with it. The queue does not decrypt or encrypt.

A compatible API implements the [contract](contract.md). Clients do not care which program is behind the URL. They care that the routes, the states, and the tokens behave the same way.

## The shape Velocity uses

Keep the broker on loopback. Put HTTPS in front of it. Do not open the broker port on the public firewall.

- Broker bind: `127.0.0.1:8790`
- Public URL: `https://` plus your hostname, proxying to that loopback port
- Data directory: a durable folder for the queue and the artifact files
- Health: `GET /v1/health` on the public URL

If the name is a public DNS record, point it straight at the host. Terminate TLS on that host. Do not put the API behind a proxy that rewrites or caches the body.

A non-loopback listener needs TLS and a submit token. Velocity's own deploy does not listen on a public port. The HTTPS server on the host forwards to loopback, and a save job with no bearer is still accepted. That is the path editors use. Keep the submit token for your own operator tools. Do not put it in an editor, a console payload, or a log.

## What you have to accept

- Workers enroll with `POST /v1/workers/enroll` and no shared secret. Each worker stores only its own device token. A bearer sent to enroll, if you require one, must match. A wrong bearer is rejected.
- A save job with no bearer returns `read_token` and stays `holding` until `POST /v1/artifacts` attaches the file with `X-Velocity-Job` and that token. Then it is `queued`.
- A pairing-keys job with no bearer returns `read_token` and is `queued` immediately. There is no save file.
- Claim, result, and worker artifact routes need `Authorization: Bearer <device_token>`.
- The read token for a job can read that job's result, cancel it, attach its file, and download its outputs. It cannot submit a different job.
- Rate-limit noisy clients. A limited client gets HTTP 429.
- Artifact files expire. The broker is not a save vault.
- Host workers do not offer `encrypt` or `pairing-keys`. Those jobs need a console worker.
- `hardware_verified` is not this API's job. A finished encrypt is not proof a game will load the save.

## Point clients at it

Use the same base URL everywhere you want that queue to be used.

- An editor replaces `https://api.vty.dev` with your `https://` origin and keeps the `/v1/...` paths.
- Desktop: Settings, Velocity API. Paste the origin with no path, for example `https://api.example.com`. Save. Pairing and save jobs both use it.
- A console manager: `POST /v1/api-help` with `{"enabled": true, "broker_url": "https://api.example.com"}`. The worker enrolls against that URL and claims from it. Local jobs on that console still run if the broker is down.

Check it the same way you check Velocity:

```sh
curl -fsS https://api.example.com/v1/health
```

You want `"ok": true`. Then submit a pairing-keys or decrypt job with no bearer, confirm you received a `read_token`, and confirm a worker you enrolled is the one that claims it.
