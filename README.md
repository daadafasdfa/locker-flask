# Linux Flask — Smart locker access

Opens a parcel locker for the person who placed the order. Built for Linux Flask in Python.

The collector looks at the locker camera, the match runs, and the right door pops open.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

## Going further

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Small PRs welcome. Nothing here is set in stone.
