# Third-Party Notices

INFINITY.JS includes or links the following third-party components. Each component is licensed by its respective
owners under the license given below. The full license texts of the open source components are included in the
`licenses` folder of the release archive (`MuJS-ISC.txt`, `OpenSSL-Apache-2.0.txt`, `PDFium-BSD-3-Clause.txt`,
`FreeImage-FIPL-1.0.txt`, `Indy-BSD.txt`, `TaurusTLS-BSD.txt`).

| Component | Used for | License | Delivered as |
|---|---|---|---|
| [MuJS](https://mujs.com/) | JavaScript engine (ECMAScript 5) | ISC License | `libmujs.dll` / `libmujs.so` |
| [OpenSSL](https://www.openssl.org/) 3.5 | TLS, cryptography | Apache License 2.0 | `libcrypto`, `libssl`, `openssl.exe` / `openssl` |
| [PDFium](https://pdfium.googlesource.com/pdfium/) | PDF rendering and text extraction | BSD 3-Clause License (parts Apache License 2.0) | `pdfium.dll` (Windows) |
| [WINSOFT PDFium Component Suite](https://www.winsoft.sk/pdfium.htm) | Delphi binding for PDFium, build of `pdfium.dll` | Commercial license, royalty-free redistribution in applications | built in (Windows), `pdfium.dll` |
| [FreeImage](https://freeimage.sourceforge.io/) | Image formats | FreeImage Public License 1.0 (chosen from FIPL / GPL dual license) | `freeimage.dll` / `libfreeimage.so.3` |
| [Indy (Internet Direct)](https://www.indyproject.org/) | Networking | Indy Modified BSD License | built in |
| [TaurusTLS](https://github.com/TaurusTLS-Developers/TaurusTLS) | OpenSSL binding for Indy | Modified BSD License (chosen from BSD / MPL 1.1 dual license) | built in |
| [sgcWebSockets](https://www.esegece.com/websockets) | HTTP/2 server | Commercial license, royalty-free redistribution of compiled applications | built in |
| [Devart UniDAC](https://www.devart.com/unidac/) | Database access | Commercial license, royalty-free redistribution of compiled applications | built in |
| Embarcadero Delphi RTL | Runtime library | Embarcadero license, redistributable as part of compiled applications | built in |
| [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) | Windows runtime libraries | Microsoft Software License Terms | `redist/vc_redist.x64.exe` |

Compiled-in commercial components (WINSOFT PDFium Component Suite, sgcWebSockets, UniDAC, Delphi RTL) do not require any license from you to use or redistribute the
INFINITY.JS binaries.

## Notes

- **OpenSSL:** Copyright (c) The OpenSSL Project Authors, Copyright (c) 1995-1998 Eric A. Young, Tim J. Hudson.
  Licensed under the Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0); the OpenSSL binaries
  are delivered unmodified.
- **FreeImage:** "This software uses the FreeImage open source image library. See http://freeimage.sourceforge.net
  for details. FreeImage is used under the FIPL, version 1.0."

If you believe a component or notice is missing, please open an issue.
