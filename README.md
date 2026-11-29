# wing32

A replacement `wing32.dll` for old games that use Microsoft **WinG** (the
Windows 3.1/95 fast-graphics library), such as Heroes of Might and Magic II.
Each WinG call is mapped to plain GDI (`CreateDIBSection`, `BitBlt`, ...), so
these games run on modern Windows.

This repo is only the `wing/` folder of
[DxWnd/DxWnd.reloaded](https://github.com/DxWnd/DxWnd.reloaded), split out
with its history. The code is **unchanged**. Only this README and `COPYING`
were added.

## Origin and license

- `wing32.cpp` is Wine's WinG implementation, Copyright 2007 Dmitry
  Timoshkov, as adapted in DxWnd by its author (gho). It is licensed under the
  **GNU Lesser General Public License, version 2.1 or later**, as its header
  states. The full text is in `COPYING`.
- The build files (`wing32.def`, `wing32.sln`, `wing32.vcproj`,
  `wing32.suo`) come from DxWnd.reloaded unchanged, and are distributed
  together with `wing32.cpp` under the same terms.

Upstream: `wing/` as of DxWnd.reloaded commit `bd43384` (v2_04_11_src,
February 2017), the last change to that folder.

## Build

Open `wing32.sln` in Visual Studio. The project is in the old VS 2008 format,
so Visual Studio offers to upgrade it; accept. Then build **Release | Win32**.
Copy `Release\wing32.dll` into the game folder.
