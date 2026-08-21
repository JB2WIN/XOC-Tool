# Third-party notices

Xbox Controller Tool is licensed under the **GNU General Public License v3.0 or later**
(see [LICENSE](LICENSE)). It uses the following third-party components.

---

## Bundled with the build

### Nefarius.ViGEm.Client

- **Version:** 1.21.256
- **Licence:** MIT
- **Copyright:** © Nefarius Software Solutions e.U. 2017–2023
- **Author:** Benjamin Höglinger-Stelzer
- **Project:** https://github.com/ViGEm/ViGEm.NET

Managed client library for the ViGEmBus driver. Pulled in as a NuGet package and shipped inside
the published executable.

The MIT licence is compatible with the GPLv3; the combined work is distributed under the GPLv3.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software
and associated documentation files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING
BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

### Microsoft .NET / Windows Forms / Windows SDK projections

- **Licence:** MIT
- **Copyright:** © Microsoft Corporation
- **Project:** https://github.com/dotnet/runtime, https://github.com/dotnet/winforms

The runtime itself is not redistributed by this project; the published build is
framework-dependent and expects an installed .NET Desktop Runtime.

---

## External programs — not bundled, not installed by this project

These are **optional** and only needed for the bridge on the *In games* page. This program
detects whether they are present and can open their official download pages. It never downloads
or installs them. You obtain and install them yourself, under their own licences.

### ViGEmBus

- **Purpose:** kernel driver providing the virtual controller
- **Project:** https://github.com/nefarius/ViGEmBus
- **Author:** Nefarius Software Solutions e.U.
- Licence and terms: see that project. Please check them before installing.

### HidHide

- **Purpose:** kernel driver hiding HID devices from selected applications
- **Project:** https://github.com/nefarius/HidHide
- **Author:** Nefarius Software Solutions e.U.
- Licence and terms: see that project. Please check them before installing.

This program invokes the `HidHideCLI.exe` shipped with HidHide as a separate process, using its
documented command-line interface. No HidHide code is linked into this program.

---

## Operating system interfaces

`xinput1_4.dll`, `Windows.Gaming.Input`, `pnputil.exe` and the Win32 API are components of
Microsoft Windows and are used through their public — and in the case of the ordinal exports
described in the README, undocumented — interfaces. No Microsoft code is redistributed.

---

## Trademarks

*Xbox* is a trademark of Microsoft Corporation. *Windows* is a trademark of Microsoft
Corporation. They are used here solely to describe compatibility. This project is not
affiliated with, endorsed by, or supported by Microsoft Corporation or Nefarius Software
Solutions e.U.
