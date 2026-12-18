# Origin and licence

This repository contains a port for **MediaPortal 1.39** (x86 and x64).

* **Original project:** https://github.com/Mediaportal-Plugin-Team/DVDArt
* **Original licence:**  GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007 Copyright (C) 2007 Free Software Foundation, Inc. <https://fsf.org/>
* **Changes in this repository:** target framework set to .NET Framework 4.7.2,
  references switched to the MediaPortal 1.39 assemblies, references to
  assemblies that no longer exist removed (`WindowPlugins`,
  `Microsoft.DirectX*`), SVN placeholders (`$WCREV$`) replaced in
  `AssemblyInfo.cs`, build events that require an SVN/ILMerge toolchain disabled.
* Per-architecture plugin builds: the x64 build references the System.Data.SQLite
  1.0.117 assembly shipped with MediaPortal 1.39 x64, the x86 build references
  System.Data.SQLite 1.0.118; the package installs the SQLite assemblies for x86
  only.

The original code is licensed as stated above; these changes are distributed under
the same licence.
