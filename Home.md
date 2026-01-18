<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GM Asset Viewer Wiki</h1>
<p>Welcome to the Game Maker Asset Viewer documentation wiki. This wiki provides comprehensive technical documentation for the <code>data.win</code> file format used by Game Maker Studio games.</p>
<hr>
<h2>Quick Links</h2>

Page | Description
-- | --
File Format Overview | Introduction to data.win structure
Chunk Reference | Detailed specification of all chunks
TPAG Texture Pages | Texture atlas mapping system
Room Structure | Room/level format details
Sprite Animation | Sprite frame system


<h3>Notation</h3>
<ul>
<li>All multi-byte values are <strong>little-endian</strong></li>
<li>Offsets shown in hexadecimal (0x00)</li>
<li>Sizes in bytes unless noted</li>
</ul>
<hr>
<p><em>Last updated: 2024</em></p></body></html><!--EndFragment-->
</body>
</html># GM Asset Viewer Wiki

Welcome to the Game Maker Asset Viewer documentation wiki. This wiki provides comprehensive technical documentation for the `data.win` file format used by Game Maker Studio games.

---

## Quick Links

| Page | Description |
|------|-------------|
| [[File Format Overview](https://claude.ai/chat/File-Format-Overview.md)](File-Format-Overview.md) | Introduction to data.win structure |
| [[Chunk Reference](https://claude.ai/chat/Chunk-Reference.md)](Chunk-Reference.md) | Detailed specification of all chunks |
| [[TPAG Texture Pages](https://claude.ai/chat/TPAG-Texture-Pages.md)](TPAG-Texture-Pages.md) | Texture atlas mapping system |
| [[Room Structure](https://claude.ai/chat/Room-Structure.md)](Room-Structure.md) | Room/level format details |
| [[Sprite Animation](https://claude.ai/chat/Sprite-Animation.md)](Sprite-Animation.md) | Sprite frame system |

---

## File Format Quick Reference

### File Header
```
Offset  Size  Type    Description
0x00    4     char[]  "FORM" magic
0x04    4     uint32  File size - 8
0x08    ...   chunks  Data chunks
```

### Chunk Header
```
Offset  Size  Type    Description
0x00    4     char[]  Chunk ID (e.g., "GEN8")
0x04    4     uint32  Chunk data size
0x08    ...   data    Chunk contents
```

### Common Chunks

| Chunk | Description |
|-------|-------------|
| GEN8 | Game metadata |
| STRG | String table |
| TXTR | Texture images |
| TPAG | Texture regions |
| SPRT | Sprites |
| SOND | Sounds |
| AUDO | Audio data |
| BGND | Backgrounds |
| OBJT | Objects |
| ROOM | Rooms |
| FONT | Fonts |
| PATH | Movement paths |
| SCPT | Scripts |
| CODE | Bytecode |

---

## Understanding the Format

### Data Flow

```
data.win
    │
    ├── GEN8 (metadata)
    │
    ├── STRG (all text strings)
    │       ▲
    │       │ referenced by
    │       │
    ├── TXTR (PNG images) ◄────────────────┐
    │       ▲                              │
    │       │ tex_id                       │
    │       │                              │
    ├── TPAG (texture regions) ◄───────────┤
    │       ▲                              │
    │       │ frame pointers               │
    │       │                              │
    ├── SPRT (sprites) ─────────┬──────────┘
    │       ▲                   │
    │       │ sprite_index      │ tpag_ptr
    │       │                   │
    ├── OBJT (objects)          │
    │       ▲                   │
    │       │ obj_index         │
    │       │                   ▼
    ├── ROOM (rooms) ──────► BGND (backgrounds)
    │
    ├── SOND (sound definitions)
    │       │
    │       │ audio_id
    │       ▼
    └── AUDO (raw audio data)
```

### Key Concepts

1. **Pointers** - Most data uses absolute file offsets
2. **Indices** - Resources referenced by array index
3. **Trimming** - Sprites store only non-transparent pixels
4. **Atlases** - All graphics packed into texture pages

---

## Tools & Resources

### Related Projects

- [[UndertaleModTool](https://github.com/krzys-h/UndertaleModTool)](https://github.com/krzys-h/UndertaleModTool) - Full-featured modding tool
- [[OpenGMK](https://github.com/OpenGMK/OpenGMK)](https://github.com/OpenGMK/OpenGMK) - Open source GM runtime
- [[GM:S Documentation](https://manual.yoyogames.com/)](https://manual.yoyogames.com/) - Official docs

### File Extensions

| Extension | Platform |
|-----------|----------|
| .win | Windows |
| .unx | Linux |
| .ios | macOS/iOS |
| .droid | Android |

---

## Contributing to Documentation

Found an error or want to add information? Contributions are welcome!

1. Fork the repository
2. Edit wiki pages in the `wiki/` directory
3. Submit a pull request

---

## Document Conventions

### Data Types

| Type | Size | Description |
|------|------|-------------|
| uint8 | 1 | Unsigned byte |
| int16 | 2 | Signed 16-bit |
| uint16 | 2 | Unsigned 16-bit |
| int32 | 4 | Signed 32-bit |
| uint32 | 4 | Unsigned 32-bit |
| float32 | 4 | IEEE 754 float |
| ptr32 | 4 | File offset pointer |
| bool32 | 4 | Boolean (0/non-0) |

### Notation

- All multi-byte values are **little-endian**
- Offsets shown in hexadecimal (0x00)
- Sizes in bytes unless noted

---

*Last updated: 2024*