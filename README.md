# DVDArt Plugin

MediaPortal 1.39 (x86 and x64) port of DVDArt Plugin.

The process plugin scans Moving Pictures, MyFilms, MyVideos, MP-TVSeries and music databases and downloads DVD art, clear art, clear logos, banners, backdrops and cover images from fanart.tv and themoviedb.org where supported.

## Package

`dist/DVDArt_Plugin-v1.0.5.999.mpe1` (9,790,998 bytes) installs:

- `DVDArt_Plugin.dll` (`%Plugins%\process`, AnyCPU, version 1.0.5.999)
- `tagnetlib.dll`, `System.Data.SQLite.dll` and architecture-specific `SQLite.Interop.dll` (x86/x64)
- `DVDArt_PluginLauncher.exe` (x86/x64), `convert.exe` and ImageMagick XML files

MyFilms is optional at runtime: the AntMovieCatalog schema (`AntMovieCatalog.xsd`) is embedded in the plugin and catalog files are read directly, so no MyFilms assembly reference is required. If MyFilms is installed, its `MyFilms.xml` configuration is read for catalog paths.

## Status

- Source retargeted to .NET Framework 4.7.2 and MediaPortal 1.39 references; MyFilms compile-time reference removed.
- x64 and x86 builds: 0 errors.
- MPE1 preflight against the clean MediaPortal 1.39 target: PASS (9 package files).
- Client smoke x64 and x86 with all released port packages installed: PASS.
- Not tested: live fanart.tv / themoviedb.org scraping (requires network and API access) and dialog interactions in the configuration window.

## Building

Open `DVDArt\DVDArt_Plugin\DVDArt_Plugin.vbproj` in Visual Studio with the .NET Framework 4.7.2 workload and the MediaPortal 1.39 assemblies. The plugin launcher is under `DVDArt_PluginLauncher`. Installer metadata is under `MPEI`.

## Licence

GNU General Public License v2 or later; see `LICENSE`. Upstream: https://github.com/Mediaportal-Plugin-Team/DVDArt
