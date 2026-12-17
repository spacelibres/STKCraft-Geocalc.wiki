# Getting Started

The GeoCalc workspace is a local Next.js server using the existing Rust geometry and STKCraft-time backends. Its kernel files and load order are configured by the server.

1. Obtain the reference kernels using the repository's bootstrap workflow.
2. From the repository root, build the release binaries and the time bridge.
3. Install the web dependencies and start the workspace.

```sh
cargo build --release --locked --features mcp --bins
cargo build --release --manifest-path web/native/Cargo.toml --locked
cd web
npm ci
npm run dev
```

Open `http://127.0.0.1:3000/` and select an example in a calculator. For the server configuration, kernel requirements, tests and production build, consult the [web workspace guide](https://github.com/spacelibres/STKCraft-Geocalc/blob/main/web/README.md).

The server binds to loopback and has no built-in authentication. Missing kernels or unavailable coverage produce errors. Instrument examples require their mission kernels and instrument ID.

[![Workspace](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/geocalc-zh-dark.jpg)](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-Geocalc/images/geocalc-zh-dark.jpg)
