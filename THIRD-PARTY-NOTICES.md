# Third-Party Notices

INFINITY.JS includes or links the following third-party components. Each component is licensed by its respective
owners under the license given below. The full license texts are available from the linked project pages and are
included in the `licenses` folder of the release.

| Component | Used for | License | Delivered as |
|---|---|---|---|
| [MuJS](https://mujs.com/) | JavaScript engine (ECMAScript 5) | ISC License | `libmujs.dll` / `libmujs.so` |
| [OpenSSL](https://www.openssl.org/) | TLS, cryptography | OpenSSL License and SSLeay License (1.1.x) | `libcrypto`, `libssl`, `openssl.exe` |
| [PDFium](https://pdfium.googlesource.com/pdfium/) | PDF rendering and text extraction | BSD 3-Clause License (parts Apache License 2.0) | `pdfium.dll` / built in |
| [FreeImage](https://freeimage.sourceforge.io/) | Image formats | FreeImage Public License 1.0 (chosen from FIPL / GPL dual license) | `freeimage.dll` / `libfreeimage.so.3` |
| [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) | Text recognition (OCR extension) | Apache License 2.0 | OCR extension |
| [Leptonica](http://www.leptonica.org/) | Image processing for Tesseract | BSD 2-Clause License | OCR extension |
| [Indy (Internet Direct)](https://www.indyproject.org/) | Networking, OpenSSL binding | Indy Modified BSD License | built in |
| [Devart UniDAC](https://www.devart.com/unidac/) | Database access | Commercial license, royalty-free redistribution of compiled applications | built in |
| Embarcadero Delphi RTL | Runtime library | Embarcadero license, redistributable as part of compiled applications | built in |
| [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) | Windows runtime libraries | Microsoft Software License Terms | `redist/vc_redist.x64.exe` |

Compiled-in commercial components (UniDAC, Delphi RTL) do not require any license from you to use or redistribute the
INFINITY.JS binaries.

## Notes

- **OpenSSL:** "This product includes software developed by the OpenSSL Project for use in the OpenSSL Toolkit
  (http://www.openssl.org/)" and "This product includes cryptographic software written by Eric Young
  (eay@cryptsoft.com)". A switch to OpenSSL 3.x (Apache License 2.0) is planned.
- **FreeImage:** "This software uses the FreeImage open source image library. See http://freeimage.sourceforge.net
  for details. FreeImage is used under the FIPL, version 1.0."

If you believe a component or notice is missing, please open an issue.
