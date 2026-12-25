# HTML Segment Renderer

Generic GitHub Actions pipeline that renders HTML compositions to MP4
(1920x1080), one matrix job per segment.

## Usage

1. Add a project directory with segment files (`seg01.html`, `seg02.html`, ...).
   Each composition declares `data-width`, `data-height`, `data-fps` on
   `<html>` and `data-duration` (seconds) on its scene element.
   See `examples/demo/seg01.html`.
2. Run the **render** workflow manually with:
   - `project`: the project directory
   - `segments`: JSON array of segment names, e.g. `["seg01","seg02"]`
   - `quality`: `draft` / `standard` / `high` / `max`
3. Download the per-segment MP4 artifacts (retained 7 days).

Rendering uses givemotion on Ubuntu 24.04 with Node 24, ffmpeg and
CJK fonts preinstalled in the workflow.
