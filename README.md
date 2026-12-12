# sim activation check for Node liveness

A small Node liveness project (JavaScript) for this. Verifies the buyer during SIM activation.

The customer takes a selfie that is matched to the ID scan before the number goes live.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Gotchas

There is no auth on this endpoint. Put it behind something before you expose it.

## Full pipeline

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Small PRs welcome. Nothing here is set in stone.
