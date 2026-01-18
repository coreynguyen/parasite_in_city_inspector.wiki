<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Chunk Reference</h1>
<p>This document provides detailed specifications for each chunk type in the <code>data.win</code> file format.</p>
<hr>
<h2>GEN8 - General Information</h2>
<p>Contains game metadata and configuration.</p>
<h3>Structure</h3>
<pre><code>Offset  Size  Type     Field              Description
────────────────────────────────────────────────────────────────
0x00    4     uint32   debug_disabled     Debug mode flag
0x04    4     uint32   format_version     Bytecode format version
0x08    4     uint32   unknown1           
0x0C    4     ptr32    filename_ptr       Pointer to filename string
0x10    4     ptr32    config_ptr         Pointer to config string
0x14    4     uint32   last_obj_id        Last object ID
0x18    4     uint32   last_tile_id       Last tile ID
0x1C    4     uint32   game_id            Unique game identifier
0x20    16    GUID     guid_1             DirectPlay GUID (legacy)
0x30    4     ptr32    game_name_ptr      Pointer to game name
0x34    4     uint32   major_version      Major version number
0x38    4     uint32   minor_version      Minor version number
0x3C    4     uint32   release_version    Release number
0x40    4     uint32   build_version      Build number
0x44    4     uint32   default_width      Default window width
0x48    4     uint32   default_height     Default window height
0x4C    4     uint32   info_flags         Info flags bitfield
0x50    24    bytes    license_md5        MD5 hash (GM licensing)
0x68    4     uint32   license_crc32      CRC32 checksum
0x6C    8     uint64   timestamp          Build timestamp
0x74    4     ptr32    display_name_ptr   Display name pointer
0x78    8     uint64   active_targets     Target platform flags
0x80    4     uint32   function_class     Function classification
0x84    4     int32    steam_app_id       Steam application ID
0x88    4     uint32   debugger_port      Debugger port number
</code></pre>
<h3>Info Flags (0x4C)</h3>

Bit | Flag | Description
-- | -- | --
0 | FULLSCREEN | Start in fullscreen
1 | SYNC_VERTEX | Synchronize vertex
2 | INTERPOLATE | Interpolate pixels
3 | SCALE | Use scaling
4 | SHOW_CURSOR | Show mouse cursor
5 | SIZEABLE | Resizable window
6 | SCREEN_KEY | Screenshot key enabled
8 | STUDIO_VERSION | GM:S version flag
14 | STEAM_ENABLED | Steam API enabled
15 | LOCAL_DATA | Use local app data


<hr>
<h2>BGND - Backgrounds</h2>
<p>Background and tileset definitions.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of backgrounds
0x04    4*count ptr32[]     pointers     Pointers to background entries
</code></pre>
<h3>Background Entry</h3>
<pre><code>Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr     Pointer to name
0x04    4     uint32  transparent  Transparent flag
0x08    4     uint32  smooth       Smooth edges flag
0x0C    4     uint32  preload      Preload flag
0x10    4     ptr32   tpag_ptr     Pointer to TPAG entry
</code></pre>
<hr>
<h2>OBJT - Objects</h2>
<p>Game object definitions.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of objects
0x04    4*count ptr32[]     pointers     Pointers to object entries
</code></pre>
<h3>Object Entry</h3>
<pre><code>Offset  Size  Type    Field         Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr      Pointer to object name
0x04    4     int32   sprite_idx    Default sprite index (-1 = none)
0x08    4     bool32  visible       Visible by default
0x0C    4     bool32  solid         Solid for collisions
0x10    4     int32   depth         Drawing depth
0x14    4     bool32  persistent    Persists between rooms
0x18    4     int32   parent_idx    Parent object index (-1 = none)
0x1C    4     int32   mask_idx      Collision mask sprite (-1 = sprite)
0x20    4     uint32  physics       Physics enabled flag
0x24    ...   varies  events        Event list (complex structure)
</code></pre>
<h3>Depth Values</h3>
<ul>
<li><strong>Negative</strong>: Drawn in front (closer to camera)</li>
<li><strong>Zero</strong>: Default layer</li>
<li><strong>Positive</strong>: Drawn behind (further from camera)</li>
</ul>
<hr>
<h2>ROOM - Rooms</h2>
<p>Level/room definitions.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of rooms
0x04    4*count ptr32[]     pointers     Pointers to room entries
</code></pre>
<h3>Room Entry</h3>
<pre><code>Offset  Size  Type    Field           Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr        Pointer to room name
0x04    4     ptr32   caption_ptr     Pointer to caption string
0x08    4     uint32  width           Room width in pixels
0x0C    4     uint32  height          Room height in pixels
0x10    4     uint32  speed           Game speed (FPS)
0x14    4     bool32  persistent      Room persists
0x18    4     uint32  color           Background color (ARGB)
0x1C    4     bool32  show_color      Draw background color
0x20    4     ptr32   code_ptr        Creation code pointer
0x24    4     uint32  flags           Room flags
0x28    4     ptr32   backgrounds_ptr Pointer to backgrounds list
0x2C    4     ptr32   views_ptr       Pointer to views list
0x30    4     ptr32   instances_ptr   Pointer to instances list
0x34    4     ptr32   tiles_ptr       Pointer to tiles list
</code></pre>
<p>See <a href="https://claude.ai/chat/Room-Structure.md">Room Structure</a> for detailed breakdown.</p>
<hr>
<h2>FONT - Fonts</h2>
<p>Bitmap font definitions.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of fonts
0x04    4*count ptr32[]     pointers     Pointers to font entries
</code></pre>
<h3>Font Entry</h3>
<pre><code>Offset  Size  Type    Field         Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr      Pointer to font name
0x04    4     ptr32   display_ptr   Pointer to display name
0x08    4     float32 size          Font size (points)
0x0C    4     bool32  bold          Bold style
0x10    4     bool32  italic        Italic style
0x14    2     uint16  range_start   First character code
0x16    2     uint16  range_end     Last character code
0x18    2     uint16  charset       Character set ID
0x1A    2     uint16  aa_level      Anti-aliasing level
0x1C    4     ptr32   tpag_ptr      Pointer to TPAG entry
0x20    4     float32 scale_x       Horizontal scale
0x24    4     float32 scale_y       Vertical scale
0x28    4     ptr32   glyphs_ptr    Pointer to glyph list
</code></pre>
<h3>Glyph Entry</h3>
<pre><code>Offset  Size  Type    Field    Description
────────────────────────────────────────────────────────────────
0x00    2     uint16  char     Character code
0x02    2     uint16  x        X position in texture
0x04    2     uint16  y        Y position in texture
0x06    2     uint16  w        Glyph width
0x08    2     uint16  h        Glyph height
0x0A    2     uint16  shift    Horizontal advance
0x0C    2     int16   offset   Vertical offset
</code></pre>
<hr>
<h2>PATH - Paths</h2>
<p>Movement path definitions.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of paths
0x04    4*count ptr32[]     pointers     Pointers to path entries
</code></pre>
<h3>Path Entry</h3>
<pre><code>Offset  Size       Type      Field       Description
────────────────────────────────────────────────────────────────
0x00    4          ptr32     name_ptr    Pointer to path name
0x04    4          bool32    smooth      Use smooth curves
0x08    4          bool32    closed      Path is closed loop
0x0C    4          uint32    precision   Curve precision
0x10    4          uint32    point_count Number of points
0x14    12*count   point[]   points      Path points (inline)
</code></pre>
<h3>Path Point (12 bytes)</h3>
<pre><code>Offset  Size  Type     Field  Description
────────────────────────────────────────────────────────────────
0x00    4     float32  x      X coordinate
0x04    4     float32  y      Y coordinate
0x08    4     float32  speed  Speed at this point
</code></pre>
<hr>
<h2>SCPT - Scripts</h2>
<p>Script name to code mappings.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of scripts
0x04    4*count ptr32[]     pointers     Pointers to script entries
</code></pre>
<h3>Script Entry</h3>
<pre><code>Offset  Size  Type    Field      Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr   Pointer to script name
0x04    4     int32   code_id    Index into CODE chunk
</code></pre>
<hr>
<h2>SHDR - Shaders</h2>
<p>GLSL shader programs.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of shaders
0x04    4*count ptr32[]     pointers     Pointers to shader entries
</code></pre>
<h3>Shader Entry</h3>
<pre><code>Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr     Pointer to shader name
0x04    4     ptr32   type_ptr     Pointer to type string
0x08    4     ptr32   vertex_ptr   Pointer to vertex shader
0x0C    4     ptr32   fragment_ptr Pointer to fragment shader
</code></pre>
<p>Shader strings are null-terminated GLSL source code.</p>
<hr>
<h2>TMLN - Timelines</h2>
<p>Timeline definitions.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of timelines
0x04    4*count ptr32[]     pointers     Pointers to timeline entries
</code></pre>
<h3>Timeline Entry</h3>
<pre><code>Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr     Pointer to timeline name
0x04    4     uint32  moment_count Number of moments
0x08    ...   varies  moments      Moment definitions
</code></pre>
<hr>
<h2>EXTN - Extensions</h2>
<p>External library/extension references.</p>
<h3>Structure</h3>
<pre><code>Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of extensions
0x04    4*count ptr32[]     pointers     Pointers to extension entries
</code></pre>
<h3>Extension Entry</h3>
<pre><code>Offset  Size  Type    Field       Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr    Pointer to extension name
0x04    4     ptr32   class_ptr   Pointer to class name
0x08    ...   varies  files       Extension files/functions
</code></pre>
<hr>
<h2>See Also</h2>
<ul>
<li><a href="https://claude.ai/chat/File-Format-Overview.md">File Format Overview</a></li>
<li><a href="https://claude.ai/chat/Room-Structure.md">Room Structure</a></li>
<li><a href="https://claude.ai/chat/TPAG-Texture-Pages.md">TPAG Texture Pages</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Chunk Reference

This document provides detailed specifications for each chunk type in the `data.win` file format.

---

## GEN8 - General Information

Contains game metadata and configuration.

### Structure

```
Offset  Size  Type     Field              Description
────────────────────────────────────────────────────────────────
0x00    4     uint32   debug_disabled     Debug mode flag
0x04    4     uint32   format_version     Bytecode format version
0x08    4     uint32   unknown1           
0x0C    4     ptr32    filename_ptr       Pointer to filename string
0x10    4     ptr32    config_ptr         Pointer to config string
0x14    4     uint32   last_obj_id        Last object ID
0x18    4     uint32   last_tile_id       Last tile ID
0x1C    4     uint32   game_id            Unique game identifier
0x20    16    GUID     guid_1             DirectPlay GUID (legacy)
0x30    4     ptr32    game_name_ptr      Pointer to game name
0x34    4     uint32   major_version      Major version number
0x38    4     uint32   minor_version      Minor version number
0x3C    4     uint32   release_version    Release number
0x40    4     uint32   build_version      Build number
0x44    4     uint32   default_width      Default window width
0x48    4     uint32   default_height     Default window height
0x4C    4     uint32   info_flags         Info flags bitfield
0x50    24    bytes    license_md5        MD5 hash (GM licensing)
0x68    4     uint32   license_crc32      CRC32 checksum
0x6C    8     uint64   timestamp          Build timestamp
0x74    4     ptr32    display_name_ptr   Display name pointer
0x78    8     uint64   active_targets     Target platform flags
0x80    4     uint32   function_class     Function classification
0x84    4     int32    steam_app_id       Steam application ID
0x88    4     uint32   debugger_port      Debugger port number
```

### Info Flags (0x4C)

| Bit | Flag | Description |
|-----|------|-------------|
| 0 | FULLSCREEN | Start in fullscreen |
| 1 | SYNC_VERTEX | Synchronize vertex |
| 2 | INTERPOLATE | Interpolate pixels |
| 3 | SCALE | Use scaling |
| 4 | SHOW_CURSOR | Show mouse cursor |
| 5 | SIZEABLE | Resizable window |
| 6 | SCREEN_KEY | Screenshot key enabled |
| 8 | STUDIO_VERSION | GM:S version flag |
| 14 | STEAM_ENABLED | Steam API enabled |
| 15 | LOCAL_DATA | Use local app data |

---

## STRG - String Table

Contains all string literals and resource names.

### Structure

```
Offset  Size    Type       Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32     count        Number of strings
0x04    4*count ptr32[]    pointers     Pointers to string entries
```

### String Entry

```
Offset  Size    Type     Field    Description
────────────────────────────────────────────────────────────────
0x00    4       uint32   length   String length (excluding null)
0x04    length  char[]   data     UTF-8 string data
0x04+n  1       char     null     Null terminator (0x00)
```

---

## TXTR - Textures

Contains texture atlas PNG images.

### Structure

```
Offset  Size    Type       Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32     count        Number of texture pages
0x04    4*count ptr32[]    pointers     Pointers to texture entries
```

### Texture Entry

```
Offset  Size  Type     Field       Description
────────────────────────────────────────────────────────────────
0x00    4     uint32   unknown1    Scaling? (usually 0 or 1)
0x04    4     ptr32    data_ptr    Pointer to PNG data
```

### PNG Data

Raw PNG file starting with signature `89 50 4E 47 0D 0A 1A 0A`.

---

## TPAG - Texture Page Items

Maps rectangular regions on texture atlases to sprites/backgrounds.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of entries
0x04    4*count ptr32[]     pointers     Pointers to TPAG entries
```

### TPAG Entry (22 bytes)

```
Offset  Size  Type    Field     Description
────────────────────────────────────────────────────────────────
0x00    2     uint16  src_x     Source X on texture atlas
0x02    2     uint16  src_y     Source Y on texture atlas
0x04    2     uint16  src_w     Source width (cropped)
0x06    2     uint16  src_h     Source height (cropped)
0x08    2     uint16  tgt_x     Target X offset in sprite frame
0x0A    2     uint16  tgt_y     Target Y offset in sprite frame
0x0C    2     uint16  tgt_w     Target width (original)
0x0E    2     uint16  tgt_h     Target height (original)
0x10    2     uint16  bound_w   Bounding box width
0x12    2     uint16  bound_h   Bounding box height
0x14    2     uint16  tex_id    Texture page index
```

### Sprite Trimming

Game Maker trims transparent pixels from sprites:

```
Original Sprite (32x32)          Stored in Atlas
┌────────────────────────┐       ┌──────────────┐
│                        │       │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
│    ┌──────────────┐    │       │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
│    │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│    │  ───► │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
│    │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│    │       │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
│    │▓▓▓▓▓▓▓▓▓▓▓▓▓▓│    │       └──────────────┘
│    └──────────────┘    │       src: 14x10
│                        │       tgt: (9, 8) = offset
└────────────────────────┘       Full sprite: 32x32
```

To reconstruct:
1. Create transparent canvas of `tgt_w × tgt_h`
2. Crop `src_w × src_h` from atlas at `(src_x, src_y)`
3. Paste at position `(tgt_x, tgt_y)` on canvas

---

## SPRT - Sprites

Defines animated sprites and their frames.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of sprites
0x04    4*count ptr32[]     pointers     Pointers to sprite entries
```

### Sprite Entry

```
Offset  Size    Type      Field          Description
────────────────────────────────────────────────────────────────
0x00    4       ptr32     name_ptr       Pointer to sprite name
0x04    4       uint32    width          Full sprite width
0x08    4       uint32    height         Full sprite height
0x0C    4       int32     margin_left    Bounding box left
0x10    4       int32     margin_right   Bounding box right
0x14    4       int32     margin_bottom  Bounding box bottom
0x18    4       int32     margin_top     Bounding box top
0x1C    4       uint32    transparent    Transparent color (legacy)
0x20    4       uint32    smooth         Smooth edges flag
0x24    4       uint32    preload        Preload flag
0x28    4       uint32    bbox_mode      Bounding box mode
0x2C    4       uint32    sep_masks      Separate collision masks
0x30    4       int32     origin_x       Origin X coordinate
0x34    4       int32     origin_y       Origin Y coordinate
0x38    4       uint32    frame_count    Number of frames
0x3C    4*count ptr32[]   frame_ptrs     Pointers to TPAG entries
```

### Bounding Box Modes

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Automatic | Calculated from pixels |
| 1 | Full Image | Entire sprite bounds |
| 2 | Manual | User-defined bounds |

---

## SOND - Sound Definitions

Sound metadata and references.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of sounds
0x04    4*count ptr32[]     pointers     Pointers to sound entries
```

### Sound Entry

```
Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr     Pointer to sound name
0x04    4     uint32  flags        Sound flags
0x08    4     ptr32   type_ptr     Pointer to type string
0x0C    4     ptr32   file_ptr     Pointer to filename
0x10    4     float32 volume       Volume (0.0 - 1.0)
0x14    4     float32 pitch        Pitch multiplier
0x18    4     int32   group_id     Audio group ID
0x1C    4     int32   audio_id     Index into AUDO chunk
```

### Sound Flags

| Bit | Flag | Description |
|-----|------|-------------|
| 0 | EMBEDDED | Audio embedded in AUDO |
| 1 | COMPRESSED | Compressed audio |
| 2 | STREAMED | Streamed from disk |
| 4 | UNCOMPRESS_ON_LOAD | Decompress on load |

---

## AUDO - Audio Data

Raw audio file data.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of audio files
0x04    4*count ptr32[]     pointers     Pointers to audio entries
```

### Audio Entry

```
Offset  Size    Type     Field    Description
────────────────────────────────────────────────────────────────
0x00    4       uint32   length   Audio data length
0x04    length  bytes    data     Raw audio (OGG/WAV/MP3)
```

### Format Detection

| Magic Bytes | Format |
|-------------|--------|
| `4F 67 67 53` | OGG Vorbis |
| `52 49 46 46` | WAV (RIFF) |
| `FF FB` or `49 44 33` | MP3 |

---

## BGND - Backgrounds

Background and tileset definitions.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of backgrounds
0x04    4*count ptr32[]     pointers     Pointers to background entries
```

### Background Entry

```
Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr     Pointer to name
0x04    4     uint32  transparent  Transparent flag
0x08    4     uint32  smooth       Smooth edges flag
0x0C    4     uint32  preload      Preload flag
0x10    4     ptr32   tpag_ptr     Pointer to TPAG entry
```

---

## OBJT - Objects

Game object definitions.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of objects
0x04    4*count ptr32[]     pointers     Pointers to object entries
```

### Object Entry

```
Offset  Size  Type    Field         Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr      Pointer to object name
0x04    4     int32   sprite_idx    Default sprite index (-1 = none)
0x08    4     bool32  visible       Visible by default
0x0C    4     bool32  solid         Solid for collisions
0x10    4     int32   depth         Drawing depth
0x14    4     bool32  persistent    Persists between rooms
0x18    4     int32   parent_idx    Parent object index (-1 = none)
0x1C    4     int32   mask_idx      Collision mask sprite (-1 = sprite)
0x20    4     uint32  physics       Physics enabled flag
0x24    ...   varies  events        Event list (complex structure)
```

### Depth Values

- **Negative**: Drawn in front (closer to camera)
- **Zero**: Default layer
- **Positive**: Drawn behind (further from camera)

---

## ROOM - Rooms

Level/room definitions.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of rooms
0x04    4*count ptr32[]     pointers     Pointers to room entries
```

### Room Entry

```
Offset  Size  Type    Field           Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr        Pointer to room name
0x04    4     ptr32   caption_ptr     Pointer to caption string
0x08    4     uint32  width           Room width in pixels
0x0C    4     uint32  height          Room height in pixels
0x10    4     uint32  speed           Game speed (FPS)
0x14    4     bool32  persistent      Room persists
0x18    4     uint32  color           Background color (ARGB)
0x1C    4     bool32  show_color      Draw background color
0x20    4     ptr32   code_ptr        Creation code pointer
0x24    4     uint32  flags           Room flags
0x28    4     ptr32   backgrounds_ptr Pointer to backgrounds list
0x2C    4     ptr32   views_ptr       Pointer to views list
0x30    4     ptr32   instances_ptr   Pointer to instances list
0x34    4     ptr32   tiles_ptr       Pointer to tiles list
```

See [[Room Structure](https://claude.ai/chat/Room-Structure.md)](Room-Structure.md) for detailed breakdown.

---

## FONT - Fonts

Bitmap font definitions.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of fonts
0x04    4*count ptr32[]     pointers     Pointers to font entries
```

### Font Entry

```
Offset  Size  Type    Field         Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr      Pointer to font name
0x04    4     ptr32   display_ptr   Pointer to display name
0x08    4     float32 size          Font size (points)
0x0C    4     bool32  bold          Bold style
0x10    4     bool32  italic        Italic style
0x14    2     uint16  range_start   First character code
0x16    2     uint16  range_end     Last character code
0x18    2     uint16  charset       Character set ID
0x1A    2     uint16  aa_level      Anti-aliasing level
0x1C    4     ptr32   tpag_ptr      Pointer to TPAG entry
0x20    4     float32 scale_x       Horizontal scale
0x24    4     float32 scale_y       Vertical scale
0x28    4     ptr32   glyphs_ptr    Pointer to glyph list
```

### Glyph Entry

```
Offset  Size  Type    Field    Description
────────────────────────────────────────────────────────────────
0x00    2     uint16  char     Character code
0x02    2     uint16  x        X position in texture
0x04    2     uint16  y        Y position in texture
0x06    2     uint16  w        Glyph width
0x08    2     uint16  h        Glyph height
0x0A    2     uint16  shift    Horizontal advance
0x0C    2     int16   offset   Vertical offset
```

---

## PATH - Paths

Movement path definitions.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of paths
0x04    4*count ptr32[]     pointers     Pointers to path entries
```

### Path Entry

```
Offset  Size       Type      Field       Description
────────────────────────────────────────────────────────────────
0x00    4          ptr32     name_ptr    Pointer to path name
0x04    4          bool32    smooth      Use smooth curves
0x08    4          bool32    closed      Path is closed loop
0x0C    4          uint32    precision   Curve precision
0x10    4          uint32    point_count Number of points
0x14    12*count   point[]   points      Path points (inline)
```

### Path Point (12 bytes)

```
Offset  Size  Type     Field  Description
────────────────────────────────────────────────────────────────
0x00    4     float32  x      X coordinate
0x04    4     float32  y      Y coordinate
0x08    4     float32  speed  Speed at this point
```

---

## SCPT - Scripts

Script name to code mappings.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of scripts
0x04    4*count ptr32[]     pointers     Pointers to script entries
```

### Script Entry

```
Offset  Size  Type    Field      Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr   Pointer to script name
0x04    4     int32   code_id    Index into CODE chunk
```

---

## SHDR - Shaders

GLSL shader programs.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of shaders
0x04    4*count ptr32[]     pointers     Pointers to shader entries
```

### Shader Entry

```
Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr     Pointer to shader name
0x04    4     ptr32   type_ptr     Pointer to type string
0x08    4     ptr32   vertex_ptr   Pointer to vertex shader
0x0C    4     ptr32   fragment_ptr Pointer to fragment shader
```

Shader strings are null-terminated GLSL source code.

---

## TMLN - Timelines

Timeline definitions.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of timelines
0x04    4*count ptr32[]     pointers     Pointers to timeline entries
```

### Timeline Entry

```
Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr     Pointer to timeline name
0x04    4     uint32  moment_count Number of moments
0x08    ...   varies  moments      Moment definitions
```

---

## EXTN - Extensions

External library/extension references.

### Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of extensions
0x04    4*count ptr32[]     pointers     Pointers to extension entries
```

### Extension Entry

```
Offset  Size  Type    Field       Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr    Pointer to extension name
0x04    4     ptr32   class_ptr   Pointer to class name
0x08    ...   varies  files       Extension files/functions
```

---

## See Also

- [[File Format Overview](https://claude.ai/chat/File-Format-Overview.md)](File-Format-Overview.md)
- [[Room Structure](https://claude.ai/chat/Room-Structure.md)](Room-Structure.md)
- [[TPAG Texture Pages](https://claude.ai/chat/TPAG-Texture-Pages.md)](TPAG-Texture-Pages.md)