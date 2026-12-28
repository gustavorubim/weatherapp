# RadarVault · weatherapp

[![Offline checks](https://github.com/gustavorubim/weatherapp/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gustavorubim/weatherapp/actions/workflows/ci.yml)

**Local-first NWS radar archive and high-resolution time-lapse generator.** Cache new scans from NOAA opengeo, scrub frames on an interactive map, and export MP4s without uploading your archive.

![RadarVault showing its georeferenced weather radar overlay](docs/screenshots/ui-overlay-ktbw.png)

## What it does

- Archive selected WSR-88D / TDWR sites with deduplication and polite polling.
- Explore cached frames, playback timing, and georeferenced map overlays.
- Generate MP4s through a UI or headless command; monitor background export jobs.
- Manage disk usage and dry-run retention plans, with optional clearly labelled experimental analysis.

## Quick start

Python 3.9+ is the advertised baseline. Install ffmpeg separately if you plan to export video.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m app
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Select a supported radar (e.g. KTBW), start archiving, then play the cached frames on the map. Set a UTC time range and FPS to export an MP4. Copy `.env.example` to `.env` for optional settings.

For headless collection:

```bash
python -m app.cache_cli start KTBW --once
python -m app.cache_cli status
```

## Documentation

- [Full user and technical reference](docs/guide.md): architecture, control flows, CLI, UI, storage, API and configuration.
- [Playback engine](docs/playback-engine.md), [storage codecs](docs/storage-codecs.md), [video export](docs/video-export.md), and [analysis methods](docs/analysis-methods.md).
- [Project roadmap](PLAN.md).
- [Contributing](CONTRIBUTING.md) and [Security](SECURITY.md).

The CI runs selected offline tests for local storage, codecs and helpers; it does not contact NOAA, collect radar data, or establish operational forecast accuracy.

## Data and use

Source: [NOAA opengeo](https://opengeo.ncep.noaa.gov/geoserver/). Coverage depends on published radar layers. Keep polling intervals conservative. Experimental analysis is not a severe-weather warning; consult the authorized weather agency for decisions.

Use freely for personal research and education. Radar imagery remains subject to NOAA / NWS terms of use. See [LICENSE](LICENSE) for the existing usage statement; it is not a standard open-source license.
