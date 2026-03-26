# FontProvider (WebCanvas)
(place holder)

# Default Font

ThorVG Web adopts default font, enabling essential glyph rendering even in environments where no font is explicitly loaded.

## Default Font Information

- DM Sans : https://fonts.google.com/specimen/DM+Sans
- LICENSE : https://fonts.google.com/specimen/DM+Sans/license
- Included Glyphs
```
ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789 +-=().
```

## Default Font Embedding

A tool for embedding the default font into the WASM binary.
Converts a TTF file into a C++ header with LZSS-compressed data.

- Source Code : [font_to_hex.py](https://github.com/user-attachments/files/26173984/font_to_hex.py)

- Usage


```bash
# Extract glyphs (fonttools)
$ pyftsubset DMSans-Regular.ttf \
    --text="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789 +-=()." \
    --output-file=DMSans-subset.ttf

# Convert to code
$ python3 font_to_hex.py <input.ttf> <output.h>

# Replace wasm/common/tvgWasmDefaultFont.h with the generated header data.
```



  

