# RoverScope Drive

In-car gauge dashboard that reads live data from an ELM327-compatible Bluetooth LE OBD adapter, using Web Bluetooth in Chrome.

Open the published page in Chrome, switch the ignition on, tap **Connect to car** and pick the adapter.

`index.html` is a single self-contained file; it stores nothing and sends nothing anywhere.

`full.html` is the full diagnostics app: live data, fault codes per module, snapshots, and the data finder.
