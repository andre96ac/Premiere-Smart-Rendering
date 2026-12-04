# GPAC / MP4Box build information

This record is based on the output of `MP4Box -version` supplied by the maintainer.

## Identified executable

| Field | Reported value |
|---|---|
| Executable | `MP4Box.exe` |
| Version string | `MP4Box - GPAC version 26.07-rev0-ga07cbfff-master` |
| License text shown by executable | LGPL v2.1+ |
| Release identified upstream | GPAC v26.07.0 |
| Release date shown upstream | 2026-07-24 |
| Abbreviated commit shown on GitHub release | `a07cbff` |

Official release: <https://github.com/gpac/gpac/releases/tag/v26.07.0>

Source repository: <https://github.com/gpac/gpac>

Licensing: <https://gpac.io/licensing/>

## Feature list reported by `MP4Box -version`

```text
GPAC_CONFIG_WIN32
GPAC_64_BITS
GPAC_MEMORY_TRACKING
GPAC_HAS_SSL
GPAC_MINIMAL_ODF
GPAC_HAS_QJS
GPAC_HAS_FAAD
GPAC_HAS_MAD
GPAC_HAS_LIBA52
GPAC_HAS_JPEG
GPAC_HAS_PNG
GPAC_HAS_FFMPEG
GPAC_HAS_OPENSVC
GPAC_HAS_JP2
GPAC_HAS_OPENHEVC
GPAC_HAS_THEORA
GPAC_HAS_VORBIS
GPAC_HAS_XVID
GPAC_HAS_GLU
GPAC_HAS_HTTP2
```

The executable also prints:

```text
GPAC Configuration: (static configuration file)
```

This wording identifies a static configuration file; it does **not** prove that every library in the executable is statically linked.

## License assessment from the available evidence

The MP4Box banner explicitly states that GPAC is distributed under LGPL v2.1 or later. GPAC's official licensing page identifies GPAC as LGPL-licensed and asks distributors to publicly acknowledge GPAC usage and not impose conflicting restrictions on reverse engineering.

Premiere Smart Rendering invokes `MP4Box.exe` as a separate command-line process; it does not link GPAC libraries into the Electron/Node.js application based on the architecture described by the maintainer.

## Required follow-up before redistribution

**OPEN — exact package and dependency audit.** `MP4Box -version` does not provide a complete list of linked or bundled dependencies, their exact versions, or their license terms. The `GPAC_HAS_FFMPEG` feature flag indicates an FFmpeg-related feature was enabled, but does not by itself establish which FFmpeg components are included or how they are linked.

Retain the original GPAC Windows installer/archive used to obtain this executable. Inspect its notices, configuration, bundled DLLs and source/build materials. Confirm that the source revision matches the executable's `ga07cbfff` version string and the upstream v26.07.0 release/commit information before publishing a corresponding-source archive.

For each additional dependency in the distributed package, record its name, exact version, license, source location and applicable notices. Do not infer the full dependency inventory from the `Features` line alone.
