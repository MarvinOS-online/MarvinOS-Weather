# MarvinOS Weather

MarvinOS Weather runs a global weather forecast on the local GPU. It downloads the current state of the atmosphere, runs an AI forecast model, and shows the result on a map.

Status: planning and early development. This is not a released part of MarvinOS.

## What it should do

- **Fetch starting conditions.** Download the atmospheric data the model needs, cache it, and show how old it is.
- **Run a forecast.** Produce a global forecast for a chosen number of days.
- **Run small ensembles.** Produce several forecast members to show uncertainty, within the limits of the GPU.
- **Show maps.** Display temperature, wind, pressure, and precipitation over time.
- **Look up a place.** Show a simple forecast chart for a chosen location.
- **Track cyclones.** Draw cyclone tracks when the model finds them.
- **Work offline from cache.** Previously downloaded data and finished forecasts stay usable without a network.
- **Label results as experimental.** Every view and export says this is an experimental forecast and does not replace official forecasts or warnings.

## Software

- [WeatherNext Cyclones Mini](https://github.com/google-deepmind/weathernext). The code is Apache 2.0 and the weights are CC BY 4.0, which requires attribution. It runs on a 1 degree grid, about 110 km. Pin a release, because upstream calls it research code.
- On a GPU the attention implementation must be switched, as the upstream demo notebook shows. The full-size models need an H100 and are out of scope.
- JAX with CUDA. Stop JAX from reserving most of the GPU memory up front.

Finding a dependable, openly licensed source of current starting conditions is the main open question. Investigate it first, for example ECMWF Open Data, and record which variables are missing and how they are converted to the model's grid.

## First milestone

A written assessment of available starting data and its terms, then a command-line forecast from the upstream sample data that writes a NetCDF or Zarr file and a map image.

## Later

- Live forecasts from current data.
- A GNOME window with a map and a time slider.

## Expected needs from other repositories

- MarvinOS-AIFS: a way to free GPU memory, and a File API route if Chat should request forecasts.
- MarvinOS-Projects: a workflow action for scheduled forecasts.

## Working boundaries

- Work only on files inside this repository, `MarvinOS-Weather`, and only on its `future` branch.
- Do not create, switch to, merge into, or push to any other branch.
- You may read other MarvinOS repositories to learn their interfaces. Do not edit, build, test, or commit in them. This includes their `AGENTS.md` files, so the note-passing habit used by older MarvinOS repositories does not apply here.
- If you need a change in another repository or another branch, tell the project owner. Say which repository, what change is needed, and why. Do not make the change yourself.

See [AGENTS.md](AGENTS.md) for the full development rules.

## License

MarvinOS-authored code is licensed under AGPLv3. See [LICENSE](LICENSE) and [AS-IS.txt](AS-IS.txt). Third-party software, models, and data keep their own licenses.
