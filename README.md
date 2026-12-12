# Windows Python — Driver identity check

Confirms the driver who starts a rideshare shift. This repo is the Windows Python version (Python).

The driver takes a selfie at shift start, matched to the account photo, with liveness on.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Related

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Small PRs welcome. Nothing here is set in stone.
