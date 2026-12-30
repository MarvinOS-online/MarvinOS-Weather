# Notes for coding agents (MarvinOS Weather)

Experimental local AI weather forecasting for MarvinOS. [README.md](README.md) describes what to build.

## Working boundaries

- Work only on files inside this repository, `MarvinOS-Weather`, and only on its `future` branch.
- Do not create, switch to, merge into, or push to any other branch.
- You may read other MarvinOS repositories to learn their interfaces. Do not edit, build, test, or commit in them. This includes their `AGENTS.md` files, so the note-passing habit used by older MarvinOS repositories does not apply here.
- If you need a change in another repository or another branch, tell the project owner. Say which repository, what change is needed, and why. Do not make the change yourself.

Keep a running list of those requests in `docs/requests.md` in this repository, and include new ones in your reply to the owner. Do not commit or push unless the owner asks.

## Platform

- MarvinOS is a Debian 13 (Trixie) desktop with GNOME and a private, local AI assistant. Each product lives in its own sibling repository.
- Target hardware is an NVIDIA RTX 30-series GPU or newer (compute capability 8.6+) with at least 12 GB of video memory and 16 GB of system RAM.
- This will be a separate Debian package, `marvinos-weather`, installed under `/opt/marvinos-weather` with the command `/usr/bin/marvinos-weather`. Do not fold it into `marvinos-desktop`.

## Runtime rules

- Use a native Python environment (`.venv`, managed with `uv`) or native binaries. No Docker.
- Do not open TCP or LAN ports. Expose a non-interactive command that prints one JSON object on stdout, logs to stderr, and has a `ready` check. Use a Unix socket only if a long-running service is truly needed.
- A desktop interface, when there is one, uses GTK 4 and libadwaita on system Python and talks to the worker as a separate process. Use `com.marvinos.Weather` as the application id.
- Run as the calling user. Never overwrite user files.
- No telemetry and no cloud inference. Reach language, vision, and speech models only through File API on `/run/marvinos/file-api.sock`. Do not call Ollama directly or import `marvinos_common`.
- After setup, features should work offline unless they inherently need outside data.

## GPU sharing

- Hold the shared File API GPU lease (`GET`/`POST /gpu/session`) as owner `marvinos-weather` during GPU work. Refresh it while running and release it on every exit path. Honor a lease passed in `MARVINOS_GPU_LEASE`.
- Do not invent a second GPU lock in shipped code. Do not unload resident Ollama models.
- The lease does not free GPU memory and blocks other model use while held. Design long jobs to checkpoint and resume.
- On a machine with several GPUs, choose the compute GPU explicitly. Do not assume device 0.

## Licensing

- MarvinOS-authored code is AGPLv3.
- Use only model weights that permit commercial use: Apache 2.0, MIT, BSD, CC BY 4.0, or equivalent. No non-commercial, research-only, academic-only, or revenue-capped weights.
- Record the license of every model, major dependency, and dataset in `docs/licenses.md` before adopting it. The licenses named in the README were checked in December 2026 and should be confirmed.
- Pin versions of dependencies and downloaded artifacts.

## Reference material (read only)

- `../MarvinOS-AIFS/docs/file-api-capability.md` for the GPU lease and model routes.
- `../MarvinOS-AIFS/docs/file-api-local-integration.md` for File API authentication.
- `../MarvinOS-AIFS/docs/file-api-generate.md` for how File API calls generators.
- `../MarvinOS-Video/docs/file-api.md` and `../MarvinOS-Video/src/marvinos_video/gpu_session.py` for an example command contract and lease client.
- `../MarvinOS-Projects/docs/file-api-projects.md` for projects and workflow actions.

## Repository hygiene

- This repository is public. Keep host names, personal paths, user names, and secrets out of committed files.
- Keep environments, weights, datasets, and outputs in ignored folders such as `.venv/`, `models/`, `data/`, and `outputs/`.
- Default tests must run without a GPU or network. Put GPU tests behind an opt-in flag.
- Document the command contract in `docs/file-api.md`.
- Do not install packages system-wide, use `sudo`, or build or change an ISO.
