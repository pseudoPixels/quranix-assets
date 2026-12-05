# Quranix assets

Files the Quranix app downloads at run time, mirrored here so the app does not depend on a third-party server.

## Tilawa v2 lite (release `tilawa-v2-lite-1`)

On-device recitation following in Quranix's Recite mode is powered by [Tilawa](https://tilawa.dev) by yazinsai.

| File | What it is | SHA-256 |
| --- | --- | --- |
| `tilawa-v2-lite-c16-l128-int8_1_model.onnx` | Tilawa v2 lite model (`tilawa-v2-lite-c16-l128-int8`, version 1) | `46a9eb19dd20174dd7236364202f98d6f35027c6aba9e1c550d4ad69f34557af` |
| `reference_ref-v3.json` | Tilawa Quran reference (`ref-v3`) | `e99a307aec4fd5d5d5bf8f3ad0d9dcb7f6f92c92f3e98c56a0ece874482d1c37` |

- Both files are redistributed **unmodified**, byte for byte as published at `https://tilawa.dev/v2/`.
- The model is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copyright (c) 2026 yazinsai. Source and notices: <https://github.com/yazinsai/tilawa> ([NOTICE.md](https://github.com/yazinsai/tilawa/blob/main/NOTICE.md)).
- The reference is built from the Tanzil Quran Text, copyright (c) Tanzil Project (<https://tanzil.net>), reproduced verbatim.
