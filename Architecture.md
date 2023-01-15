# Scan Pipeline

The NAPS2 scanning architecture is fairly complicated as it needs to support multiple platforms, differing process architectures, and driver types. Core scanning functionality lives in `NAPS2.Sdk` while functionality specific to the NAPS2 desktop app is in `NAPS2.Lib`.

- `ScanPerformer` - This contains business logic for the NAPS2 desktop application. It converts `ScanProfile` (user profile settings) + `ScanParams` (contextual settings) into `ScanOptions`, prompts for a device if needed, does Auto Save, records scan events, etc.
- `ScanController` - This is the entry point for scanning in `NAPS2.Sdk`, and encompasses all core scanning functionality.
- `InProcScanBridge`/`WorkerScanBridge` - Abstracts communication as either in-process or with a worker process, chosen by the logic in `ScanBridgeFactory`. (At one point `NetworkScanBridge` was also part of this design, but that's been superseded by ESCL, which is an open standard for network scanning.)
- `RemoteScanController` - Does the actual scanning operation, possibly inside a worker process.
- `LocalPostProcessor` - This currently only does OCR, which is a long running operation that is owned by the calling process.
- `RemotePostProcessor` - This does most post-processing (e.g. thumbnail generation, auto deskew, etc.). It is done in the scanning process, which is more efficient as we already have the image in memory.

<img src="https://docs.google.com/drawings/d/e/2PACX-1vQz3EZu7JXenN5rQ_bicJEMD1hqyBwumUPA6c9cyywqv80S0C-TS_CHVg6JFYJMr4tB5Her0Kln_vhH/pub?w=1100">

<sup>1</sup> Note that images (aside from thumbnails) are stored on the filesystem, not transferred across the pipe.<br/>
<sup>2</sup> When using 32-bit TWAIN (the default) from a 64-bit process, the ITwainSesssionController abstraction also does IPC. This is used instead of WorkerScanBridge so that, when using TwainTransferMode.Memory for incremental transfer, the TwainScanDriver process building the image can operate in 64-bit mode and avoid out-of-memory errors for large images.<br/>
<sup>3</sup> The intention is for the SANE native wrapper to live in the NAPS2.Sane package eventually, but currently it's just in the NAPS2.Scan.Internal.Sane.Native namespace in NAPS2.Sdk.<br/>
<sup>4</sup> ESCL can also operate over USB, although on Windows this requires a particular driver to be installed.<br/>
<sup>5</sup> When using TwainDsm.Old, this is twain_32.dll instead.<br/>
<sup>6</sup> On Mac this is libsane.dylib.

