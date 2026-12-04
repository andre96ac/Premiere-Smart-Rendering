# Third-Party Software Notices

Premiere Smart Rendering is licensed under the **GNU Affero General Public License (AGPL)**. The exact SPDX expression (for example, `AGPL-3.0` or `AGPL-3.0-or-later`) must match the terms stated in the repository-root `LICENSE` file. See that file for the complete license text governing Premiere Smart Rendering itself.

Premiere Smart Rendering can distribute the following third-party command-line programs as separate executables. Each program remains subject to its own license. These notices do not change the license of the third-party programs or of Premiere Smart Rendering.

## FFmpeg

- **Project:** FFmpeg
- **Website:** <https://ffmpeg.org/>
- **Executable observed:** `ffmpeg.exe`
- **Version reported by executable:** `2025-01-15-git-4f3c9f2f03-full_build-www.gyan.dev`
- **Build provider identified in version string:** Gyan Doshi / Gyan.dev
- **License reported by `ffmpeg.exe -L`:** GNU General Public License, version 3 or (at your option) any later version (**GPL-3.0-or-later**).
- **Relevant build options reported by `ffmpeg.exe -buildconf`:** `--enable-gpl`, `--enable-version3`, `--enable-static`.
- **`--enable-nonfree`:** not present in the configuration output supplied for this build.
- **FFmpeg source revision indicated by the version string:** `4f3c9f2f03`.
- **Upstream source revision:** <https://github.com/FFmpeg/FFmpeg/commit/4f3c9f2f03>
- **FFmpeg licensing guidance:** <https://ffmpeg.org/legal.html>
- **Gyan Windows builds:** <https://www.gyan.dev/ffmpeg/builds/>

The executable is invoked by Premiere Smart Rendering as a separate operating-system process. It is not linked into the Premiere Smart Rendering application executable.

**Build-specific source and dependency note:** this is a static `full_build` with numerous optional external libraries enabled. The FFmpeg source commit above identifies the FFmpeg code revision, but it does not by itself provide the source for every external library included in the static executable. The exact dependency versions and corresponding source archives for this January 2025 Gyan package have not yet been verified from the original package archive/README. See `third-party/ffmpeg/BUILD-INFO.md` and the maintainer checklist before redistribution.

## GPAC / MP4Box

- **Project:** GPAC
- **Website:** <https://gpac.io/>
- **Executable observed:** `MP4Box.exe`
- **Version reported by executable:** `MP4Box - GPAC version 26.07-rev0-ga07cbfff-master`
- **License reported by executable:** GNU Lesser General Public License, version 2.1 or later (**LGPL-2.1-or-later**).
- **Upstream release:** GPAC v26.07.0, released 2026-07-24.
- **Upstream release page:** <https://github.com/gpac/gpac/releases/tag/v26.07.0>
- **Upstream source repository:** <https://github.com/gpac/gpac>
- **GPAC licensing page:** <https://gpac.io/licensing/>

The version banner supplied for this executable includes the revision text `ga07cbfff`. The official GitHub release page identifies GPAC v26.07.0 at commit `a07cbff`; this is consistent with the first seven characters of the banner hash `a07cbfff`. Verify the original GPAC package when assembling the release source bundle.

The executable reports the feature set documented in `third-party/gpac/BUILD-INFO.md`, including `GPAC_HAS_FFMPEG`. That feature flag alone does not identify all included dependencies, their versions, or their linking method. Those details must be checked against the exact GPAC package/build materials.

GPAC's licensing page asks redistributors to acknowledge GPAC publicly and not impose restrictions on reverse engineering that conflict with the LGPL. Keep this notice available to users and ensure that any EULA or other terms shipped with Premiere Smart Rendering do not remove rights granted by the applicable LGPL.

## Source code and license texts

For each distributed third-party executable, make the applicable license text and the corresponding source materials available to users in accordance with that component's license. Source materials must correspond to the actual binaries being shipped, including relevant patches, build scripts/configuration, and the source of included third-party libraries where required.

See `licenses/README.md` for official license-text links and `COMPLIANCE-CHECKLIST.it.md` for the items that remain to be verified before a release.

## No endorsement

FFmpeg and GPAC are independent upstream projects. Their names and trademarks are used only to identify the third-party software included with Premiere Smart Rendering. This notice does not imply endorsement by either project.
