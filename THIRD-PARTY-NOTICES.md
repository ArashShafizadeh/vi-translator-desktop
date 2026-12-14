# Third-party notices

Learnit | VI Translator is a modified build of VI Translator. It is distributed under the GNU Affero General
Public License v3.0 (see `VI-Translator-LICENSE.txt`), the same licence as the original project. The components
below are included in, or downloaded by, this build. Each one remains under its own licence and copyright.

## The original project

- **VI Translator** — <https://vitranslator.app/> · <https://github.com/vi-translator>
  Desktop `v2.1.0`, Android `v2.0.11`, shared client core.
  Licence: GNU AGPL-3.0. Copyright belongs to the VI Translator authors.
  This build keeps the original licence and copyright notices; the list of changes made for Learnit is in the
  desktop repository's README.

## Translation models

- **marian-en-fa** (English → Persian, ONNX int8) — <https://huggingface.co/omid1989ahmadi/marian-en-fa>
  Licence: MIT. Bundled in `profile/com.vitranslator.app/models/`.
- **PaddleOCR PP-OCRv6 (medium)** detection and recognition models — <https://github.com/PaddlePaddle/PaddleOCR>
  Licence: Apache-2.0. Bundled in `profile/com.vitranslator.app/ocr-models/`.
- **Xenova/opus-mt-en-ar** — the Arabic model the official Windows build downloads from Hugging Face on first use.
  It is not bundled here and is not needed for Persian.

## Runtime libraries

- **ONNX Runtime** — <https://github.com/microsoft/onnxruntime> — MIT.
- **DirectML** (`DirectML.dll`) — <https://github.com/microsoft/DirectML> — MIT.
- **Microsoft Visual C++ runtime** (`msvcp140*.dll`, `vcruntime140*.dll`) — redistributable runtime files.
- **Tauri** — <https://tauri.app/> — MIT or Apache-2.0.

## Fonts (in `app`'s embedded interface)

Cairo, Changa, Lalezar, Tajawal, Noto Sans Arabic and Noto Color Emoji, each with its own `*-OFL.txt` file in the
source tree. Licence: SIL Open Font License 1.1.

## Submodules of the source tree

These are not part of the Windows ZIP; they are built from the source repositories.

- **chiaki-ng** — <https://github.com/streetpea/chiaki-ng> — AGPL-3.0 (PS5 remote play).
- **libusb** — <https://github.com/libusb/libusb> — LGPL-2.1.
- **libuvc** — <https://github.com/libuvc/libuvc> — LGPL-2.1.
- **Mbed TLS** — <https://github.com/Mbed-TLS/mbedtls> — Apache-2.0.

## Data from the official service

The app can download public game data (the shared translation memory and game profiles) from the official
VI Translator service, exactly as the official app does. That data is not redistributed in this ZIP; the bundled
`shared-gta6-fa.bin` is a local cache created by the app itself.

---

If you believe something here is missing or mis-attributed, open an issue on the fork and it will be corrected.
