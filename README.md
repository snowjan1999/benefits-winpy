# benefits claim check for Windows Python

Verifies a claimant when a benefit is first requested. This repo is the Windows Python version (Python).

The claimant uploads an ID and selfie once, and the match is filed with the claim.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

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

## Going further

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Lift whatever's useful here into your own project.
