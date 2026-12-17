# API Reference

Open `/api-info` on the local workspace to inspect the running backend's operation catalog, inputs and server endpoints. The local HTTP contract is an STKCraft interface; it is not yet a complete implementation of NASA's WebGeocalc HTTP API.

[![GeoCalc API reference](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/api-zh-dark.jpg)](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/api-zh-dark.jpg)

Key endpoints are `GET /api/catalog`, `POST /api/calculate`, `POST /api/time`, `POST /api/time/convert`, `POST /api/scene`, and `POST /api/trajectories`. Epoch inputs use NAIF ET seconds past J2000 where documented. Kernel paths are supplied by server configuration rather than clients.

See [API.md](https://github.com/spacelibres/STKCraft-Geocalc/blob/main/docs/API.md), the [web workspace guide](https://github.com/spacelibres/STKCraft-Geocalc/blob/main/web/README.md), and [NAIF's API documentation](https://wgc2.jpl.nasa.gov:8443/webgeocalc/documents/api-info.html).

See [presentation and languages](Presentation) for multilingual reference text and the preserved English API schemas.
