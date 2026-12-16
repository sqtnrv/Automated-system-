# Video watermarking and scheduling prototype

A Python experiment with two independent pieces of a video publishing workflow. The OpenCV function draws a text overlay. The scheduling example registers five local times and selects a placeholder video from a list.

**Status** · The upload example is unfinished. It lacks an authenticated upload client and a media helper import. The scheduler does not call the watermark function. There is no working scraper or multi-platform integration.

## Try the local overlay

Use Python 3.11 in a virtual environment. Choose a short 640 × 480 clip at 20 frames per second that you own or have permission to edit. Put it in the working directory as `sample.avi`.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -c "from app import add_watermark; add_watermark('sample.avi', 'Sample')"
```

The function attempts to write `watermarked_sample.avi` using the XVID codec. Use a fresh directory to avoid overwriting a previous output. The output contains video only. Codec availability varies by system.

## Development

Run `python -m py_compile app.py` for a syntax check. This does not exercise codecs or remote services. Keep credentials outside source control. The example scheduler is not ready for deployment.
