# NASA Comparison

For operations with a verified request mapping, **Calculate** runs a local computation and requests a comparison from NASA NAIF WGC2. The panel identifies the server, selected kernel-set IDs, comparison status and mapped cells.

[![Local and NASA displayed values](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/02-state-nasa.jpg)](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/02-state-nasa.jpg)

`DISPLAY MATCH` means that mapped local values agree with NASA's returned values after the verified WGC output serialization. It does not prove equality to NASA's undisclosed binary values or prove that the two kernel sets have identical bytes. `PARTIAL`, `UNSUPPORTED`, and unavailable or failed requests are shown explicitly. A successful comparison for one case does not establish full parity.

The default endpoint is NASA WGC2. Additional verified NASA HTTPS endpoints and their kernel-set IDs can be configured on the server; consult the [workspace guide](https://github.com/spacelibres/STKCraft-Geocalc/blob/main/web/README.md). NAIF describes its original WGC instance as GUI-only and WGC2 as providing the API.

The embedded numerical-workflow capture records the earlier 0.2.1 development UI. See [current presentation screenshots](Screenshots#version-023-presentation) for the 0.2.3 bilingual design.
