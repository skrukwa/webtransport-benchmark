# webtransport-benchmark

Code and data for **"Where Does WebTransport Fit? Profiling Browser Transports Across JavaScript Runtimes"** (AINTEC '26).

- Paper: [doi:10.1145/3858062.3858395](https://doi.org/10.1145/3858062.3858395) (available after the conference, December 1–3, 2026)
- Data: [doi:10.5281/zenodo.23127602](https://doi.org/10.5281/zenodo.23127602)

This work benchmarks and CPU-profiles WebSocket, SSE, short/long polling, and WebTransport (streams and datagrams) on Node.js v26.3.1, Bun v1.3.14 and Deno v2.8.3.

The raw results (`results/`, `logs/`) are too large for git and are included in the Zenodo data archive.

## License

Code: Apache 2.0. Data: CC BY 4.0.
