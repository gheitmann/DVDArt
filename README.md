# DVDArt Plugin

## Original project

- Original repository: https://github.com/m3rcury/DVDArt
- Original author(s): m3rcury
- Licence: GNU General Public License v2.0 or later (see LICENSE).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

MediaPortal 1.39 (x86 and x64) port of DVDArt Plugin.

The process plugin scans Moving Pictures, MyFilms, MyVideos, MP-TVSeries and music databases and downloads DVD art, clear art, clear logos, banners, backdrops and cover images from fanart.tv and themoviedb.org where supported.

## Package

`dist/DVDArt_Plugin-v1.0.6.0.mpe1` (10,289,063 bytes) installs:

- `DVDArt_Plugin.dll` (`%Plugins%\process`, x86 and x64 builds, version 1.0.6.0)
- `tagnetlib.dll`
- `System.Data.SQLite.dll` and `SQLite.Interop.dll` (x86 only)
- `DVDArt_PluginLauncher.exe` (x86/x64), `convert.exe` and ImageMagick XML files

The x64 build of `DVDArt_Plugin.dll` references the System.Data.SQLite 1.0.117 assembly that MediaPortal 1.39 x64 loads from its base folder, so the package installs no SQLite files on x64. The x86 build references System.Data.SQLite 1.0.118 and ships the managed wrapper with the matching `SQLite.Interop.dll`.

MyFilms is optional at runtime: the AntMovieCatalog schema (`AntMovieCatalog.xsd`) is embedded in the plugin and catalog files are read directly, so no MyFilms assembly reference is required. If MyFilms is installed, its `MyFilms.xml` configuration is read for catalog paths.

## Status

- Source retargeted to .NET Framework 4.7.2 and MediaPortal 1.39 references; MyFilms compile-time reference removed.
- Per-architecture plugin builds: x64 against System.Data.SQLite 1.0.117 (MediaPortal 1.39 x64 base), x86 against System.Data.SQLite 1.0.118.
- x64 and x86 builds: 0 errors.
- MPE1 preflight against the clean MediaPortal 1.39 target: PASS (7 package files on x64, 9 on x86).
- Client smoke x64 and x86 with all released port packages installed: PASS.
- Not tested: live fanart.tv / themoviedb.org scraping (requires network and API access) and dialog interactions in the configuration window.

## Building

Open `DVDArt\DVDArt_Plugin\DVDArt_Plugin.vbproj` in Visual Studio with the .NET Framework 4.7.2 workload and the MediaPortal 1.39 assemblies. The plugin launcher is under `DVDArt_PluginLauncher`. Installer metadata is under `MPEI`.

## Licence

GNU General Public License v2 or later; see `LICENSE`. Upstream: https://github.com/Mediaportal-Plugin-Team/DVDArt
