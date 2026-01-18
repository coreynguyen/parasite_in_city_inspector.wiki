<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Game Maker data.win File Format</h1>
<h2>Overview</h2>
<p>The <code>data.win</code> file is the primary asset container used by <strong>Game Maker Studio</strong> games. It contains all game resources including sprites, sounds, backgrounds, objects, rooms, scripts, shaders, and more in a single binary file.</p>
<h3>File Names by Platform</h3>

Platform | File Name | Notes
-- | -- | --
Windows | data.win | Primary format
Linux | game.unx | Same format, different extension
macOS | game.ios | Same format, different extension
HTML5 | data.js | Base64 encoded or split
Android | game.droid | May be inside APK


<h3>Pointer Types</h3>
<p>Most chunks use <strong>absolute file offsets</strong> as pointers:</p>
<pre><code>┌─────────────────────────────────────────────────┐
│  name_ptr: 0x00012345  ──────────────────────┐  │
│  ...                                         │  │
│                                              │  │
│  @ 0x00012345:                               │  │
│  ┌─────────────────────────────────────┐    ◄┘  │
│  │ length: 11                          │        │
│  │ data: "Hello World"                 │        │
│  │ null: 0x00                          │        │
│  └─────────────────────────────────────┘        │
└─────────────────────────────────────────────────┘
</code></pre>
<h3>String Format</h3>
<p>Strings in the STRG chunk and elsewhere use this format:</p>
<pre><code>Offset  Size    Type     Description
──────────────────────────────────────────
0x00    4       uint32   String length (bytes, excluding null)
0x04    length  char[]   String data (UTF-8)
0x04+n  1       char     Null terminator
</code></pre>
<h3>List/Array Format</h3>
<p>Lists use a count followed by pointers:</p>
<pre><code>Offset  Size    Type       Description
──────────────────────────────────────────
0x00    4       uint32     Item count
0x04    4*count uint32[]   Pointers to items
</code></pre>
<hr>
<h2>Relationship Between Chunks</h2>
<h3>Texture System</h3>
<pre><code>TXTR (Texture Atlases)
  │
  │  Contains PNG image data
  │
  ▼
TPAG (Texture Page Items)
  │
  │  Maps regions on textures
  │  to sprites/backgrounds
  │
  ├──► SPRT (Sprites)
  │      Uses TPAG entries for frames
  │
  ├──► BGND (Backgrounds)
  │      Uses TPAG entries for image
  │
  └──► FONT (Fonts)
         Uses TPAG entries for glyphs
</code></pre>
<h3>Room Composition</h3>
<pre><code>ROOM (Rooms)
  │
  ├──► BGND (via bg_index)
  │      Background layers
  │
  ├──► OBJT (via obj_index)
  │      Object instances
  │      │
  │      └──► SPRT (via sprite_index)
  │             Instance sprites
  │
  └──► Tiles (embedded)
         Uses BGND as tilesets
</code></pre>
<h3>Sound System</h3>
<pre><code>SOND (Sound Definitions)
  │
  │  name, type, volume, pitch
  │  audio_id reference
  │
  ▼
AUDO (Audio Data)
  │
  │  Raw audio bytes
  │  (OGG, WAV, MP3)
  │
  └──► AGRP (Audio Groups)
         Groups sounds for
         streaming/loading
</code></pre>
<h3>Code Execution</h3>
<pre><code>SCPT (Script Names)
  │
  │  Maps names to code IDs
  │
  ▼
CODE (Bytecode)
  │
  │  GML compiled instructions
  │
  ├──► FUNC (Functions)
  │      Function references
  │
  ├──► VARI (Variables)
  │      Variable definitions
  │
  └──► STRG (Strings)
         String literals
</code></pre>
<hr>
<h2>Reading the File (Pseudocode)</h2>
<pre><code class="language-python">def read_data_win(path):
    data = read_file(path)
    
    # Verify FORM header
    assert data[0:4] == "FORM"
    total_size = read_uint32(data, 4)
    
    # Parse chunks
    chunks = {}
    pos = 8
    
    while pos &lt; len(data) - 8:
        chunk_id = read_uint32(data, pos)
        chunk_size = read_uint32(data, pos + 4)
        chunk_data_start = pos + 8
        
        chunks[chunk_id] = {
            'offset': pos,
            'size': chunk_size,
            'data_start': chunk_data_start
        }
        
        pos += 8 + chunk_size
    
    return chunks
</code></pre>
<hr>
<h2>Notes for Implementers</h2>
<h3>Alignment</h3>
<ul>
<li>Some chunks may have padding for 4-byte alignment</li>
<li>Texture data is often aligned to larger boundaries (e.g., 128 bytes)</li>
</ul>
<h3>Version Detection</h3>
<ul>
<li>Check GEN8 chunk for version info</li>
<li>Byte size of structures varies between versions</li>
<li>Use chunk presence to detect features</li>
</ul>
<h3>Compression</h3>
<ul>
<li>Standard data.win is uncompressed</li>
<li>Some games use external compression (UPX, etc.)</li>
<li>YYC (YoYo Compiler) builds have different structure</li>
</ul>
<h3>Endianness</h3>
<ul>
<li>All multi-byte values are <strong>little-endian</strong></li>
<li>Chunk IDs read as ASCII appear reversed when viewed as uint32</li>
</ul>
<hr>
<h2>See Also</h2>
<ul>
<li><a href="https://claude.ai/chat/Chunk-Reference.md">Chunk Reference</a> - Detailed chunk documentation</li>
<li><a href="https://claude.ai/chat/TPAG-Texture-Pages.md">TPAG Texture Pages</a> - Texture atlas system</li>
<li><a href="https://claude.ai/chat/Room-Structure.md">Room Structure</a> - Room format details</li>
<li><a href="https://claude.ai/chat/Sprite-Animation.md">Sprite Animation</a> - Sprite frame system</li>
</ul>
<hr>
<h2>References</h2>
<ul>
<li><a href="https://github.com/krzys-h/UndertaleModTool">UndertaleModTool</a> - Comprehensive GM modding tool</li>
<li><a href="https://manual.yoyogames.com/">GM:S Documentation</a> - Official documentation</li>
<li><a href="https://github.com/OpenGMK/OpenGMK">OpenGMK</a> - Open source GM runtime</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Game Maker data.win File Format

## Overview

The `data.win` file is the primary asset container used by **Game Maker Studio** games. It contains all game resources including sprites, sounds, backgrounds, objects, rooms, scripts, shaders, and more in a single binary file.

### File Names by Platform

| Platform | File Name | Notes |
|----------|-----------|-------|
| Windows | `data.win` | Primary format |
| Linux | `game.unx` | Same format, different extension |
| macOS | `game.ios` | Same format, different extension |
| HTML5 | `data.js` | Base64 encoded or split |
| Android | `game.droid` | May be inside APK |

### Version History

| Engine Version | Format Changes |
|----------------|----------------|
| GM:S 1.x | Original IFF-based format |
| GM:S 2.0 | Added new chunks (TGIN, ACRV) |
| GM:S 2.2 | Extended room format |
| GM:S 2.3+ | Sequence support, extended sprites |
| GM 2022+ | Additional bytecode changes |

---

## File Structure

The data.win file uses an **IFF-like (Interchange File Format)** chunk-based structure. The file begins with a FORM header followed by sequential chunks.

### Basic Layout

```
┌─────────────────────────────────────────┐
│  FORM Header (8 bytes)                  │
├─────────────────────────────────────────┤
│  Chunk 1: GEN8 (General Info)           │
├─────────────────────────────────────────┤
│  Chunk 2: OPTN (Options)                │
├─────────────────────────────────────────┤
│  Chunk 3: EXTN (Extensions)             │
├─────────────────────────────────────────┤
│  ...                                    │
├─────────────────────────────────────────┤
│  Chunk N: TXTR (Textures)               │
├─────────────────────────────────────────┤
│  Chunk N+1: AUDO (Audio Data)           │
└─────────────────────────────────────────┘
```

### Chunk Header Format

Every chunk follows this structure:

```
Offset  Size  Type    Description
──────────────────────────────────────────
0x00    4     char[4] Chunk ID (ASCII, e.g., "GEN8")
0x04    4     uint32  Chunk size (not including header)
0x08    ...   data    Chunk data
```

**Important**: The chunk ID is stored as a **little-endian 32-bit integer**, so "GEN8" appears as bytes `47 45 4E 38` but reads as `0x384E4547`.

### FORM Container

The entire file is wrapped in a FORM chunk:

```
Offset  Size  Type    Description
──────────────────────────────────────────
0x00    4     char[4] "FORM" (0x4D524F46)
0x04    4     uint32  Total file size - 8
0x08    ...   chunks  All other chunks
```

---

## Chunk Order

Chunks typically appear in this order (though order may vary):

| Order | Chunk ID | Name | Description |
|-------|----------|------|-------------|
| 1 | GEN8 | General | Game metadata, settings |
| 2 | OPTN | Options | Runtime options |
| 3 | LANG | Language | Localization (GM:S 2.3+) |
| 4 | EXTN | Extensions | External libraries |
| 5 | SOND | Sounds | Sound definitions |
| 6 | AGRP | Audio Groups | Audio grouping (GM:S 2.0+) |
| 7 | SPRT | Sprites | Sprite definitions |
| 8 | BGND | Backgrounds | Background/tileset definitions |
| 9 | PATH | Paths | Movement paths |
| 10 | SCPT | Scripts | Script references |
| 11 | GLOB | Globals | Global scripts (GM:S 2.3+) |
| 12 | SHDR | Shaders | Shader programs |
| 13 | FONT | Fonts | Bitmap fonts |
| 14 | TMLN | Timelines | Timeline definitions |
| 15 | OBJT | Objects | Game objects |
| 16 | ROOM | Rooms | Room/level definitions |
| 17 | DAFL | Data Files | Included files |
| 18 | TPAG | Texture Pages | Texture atlas entries |
| 19 | CODE | Code | GML bytecode |
| 20 | VARI | Variables | Variable definitions |
| 21 | FUNC | Functions | Function definitions |
| 22 | STRG | Strings | String table |
| 23 | TXTR | Textures | Texture atlas images |
| 24 | AUDO | Audio | Raw audio data |

---

## Data Types

### Primitive Types

| Type | Size | Description |
|------|------|-------------|
| int8 | 1 | Signed 8-bit integer |
| uint8 | 1 | Unsigned 8-bit integer |
| int16 | 2 | Signed 16-bit integer (little-endian) |
| uint16 | 2 | Unsigned 16-bit integer (little-endian) |
| int32 | 4 | Signed 32-bit integer (little-endian) |
| uint32 | 4 | Unsigned 32-bit integer (little-endian) |
| float32 | 4 | IEEE 754 single-precision float |
| float64 | 8 | IEEE 754 double-precision float |
| bool32 | 4 | Boolean (0 = false, non-zero = true) |

### Pointer Types

Most chunks use **absolute file offsets** as pointers:

```
┌─────────────────────────────────────────────────┐
│  name_ptr: 0x00012345  ──────────────────────┐  │
│  ...                                         │  │
│                                              │  │
│  @ 0x00012345:                               │  │
│  ┌─────────────────────────────────────┐    ◄┘  │
│  │ length: 11                          │        │
│  │ data: "Hello World"                 │        │
│  │ null: 0x00                          │        │
│  └─────────────────────────────────────┘        │
└─────────────────────────────────────────────────┘
```

### String Format

Strings in the STRG chunk and elsewhere use this format:

```
Offset  Size    Type     Description
──────────────────────────────────────────
0x00    4       uint32   String length (bytes, excluding null)
0x04    length  char[]   String data (UTF-8)
0x04+n  1       char     Null terminator
```

### List/Array Format

Lists use a count followed by pointers:

```
Offset  Size    Type       Description
──────────────────────────────────────────
0x00    4       uint32     Item count
0x04    4*count uint32[]   Pointers to items
```

---

## Relationship Between Chunks

### Texture System

```
TXTR (Texture Atlases)
  │
  │  Contains PNG image data
  │
  ▼
TPAG (Texture Page Items)
  │
  │  Maps regions on textures
  │  to sprites/backgrounds
  │
  ├──► SPRT (Sprites)
  │      Uses TPAG entries for frames
  │
  ├──► BGND (Backgrounds)
  │      Uses TPAG entries for image
  │
  └──► FONT (Fonts)
         Uses TPAG entries for glyphs
```

### Room Composition

```
ROOM (Rooms)
  │
  ├──► BGND (via bg_index)
  │      Background layers
  │
  ├──► OBJT (via obj_index)
  │      Object instances
  │      │
  │      └──► SPRT (via sprite_index)
  │             Instance sprites
  │
  └──► Tiles (embedded)
         Uses BGND as tilesets
```

### Sound System

```
SOND (Sound Definitions)
  │
  │  name, type, volume, pitch
  │  audio_id reference
  │
  ▼
AUDO (Audio Data)
  │
  │  Raw audio bytes
  │  (OGG, WAV, MP3)
  │
  └──► AGRP (Audio Groups)
         Groups sounds for
         streaming/loading
```

### Code Execution

```
SCPT (Script Names)
  │
  │  Maps names to code IDs
  │
  ▼
CODE (Bytecode)
  │
  │  GML compiled instructions
  │
  ├──► FUNC (Functions)
  │      Function references
  │
  ├──► VARI (Variables)
  │      Variable definitions
  │
  └──► STRG (Strings)
         String literals
```

---

## Reading the File (Pseudocode)

```python
def read_data_win(path):
    data = read_file(path)
    
    # Verify FORM header
    assert data[0:4] == "FORM"
    total_size = read_uint32(data, 4)
    
    # Parse chunks
    chunks = {}
    pos = 8
    
    while pos < len(data) - 8:
        chunk_id = read_uint32(data, pos)
        chunk_size = read_uint32(data, pos + 4)
        chunk_data_start = pos + 8
        
        chunks[chunk_id] = {
            'offset': pos,
            'size': chunk_size,
            'data_start': chunk_data_start
        }
        
        pos += 8 + chunk_size
    
    return chunks
```

---

## Notes for Implementers

### Alignment

- Some chunks may have padding for 4-byte alignment
- Texture data is often aligned to larger boundaries (e.g., 128 bytes)

### Version Detection

- Check GEN8 chunk for version info
- Byte size of structures varies between versions
- Use chunk presence to detect features

### Compression

- Standard data.win is uncompressed
- Some games use external compression (UPX, etc.)
- YYC (YoYo Compiler) builds have different structure

### Endianness

- All multi-byte values are **little-endian**
- Chunk IDs read as ASCII appear reversed when viewed as uint32

---

## See Also

- [[Chunk Reference](https://claude.ai/chat/Chunk-Reference.md)](Chunk-Reference.md) - Detailed chunk documentation
- [[TPAG Texture Pages](https://claude.ai/chat/TPAG-Texture-Pages.md)](TPAG-Texture-Pages.md) - Texture atlas system
- [[Room Structure](https://claude.ai/chat/Room-Structure.md)](Room-Structure.md) - Room format details
- [[Sprite Animation](https://claude.ai/chat/Sprite-Animation.md)](Sprite-Animation.md) - Sprite frame system

---

## References

- [[UndertaleModTool](https://github.com/krzys-h/UndertaleModTool)](https://github.com/krzys-h/UndertaleModTool) - Comprehensive GM modding tool
- [[GM:S Documentation](https://manual.yoyogames.com/)](https://manual.yoyogames.com/) - Official documentation
- [[OpenGMK](https://github.com/OpenGMK/OpenGMK)](https://github.com/OpenGMK/OpenGMK) - Open source GM runtime