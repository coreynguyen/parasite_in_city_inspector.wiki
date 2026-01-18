# TPAG - Texture Page Items

The TPAG (Texture PAGe) chunk defines how sprites, backgrounds, and fonts are mapped to texture atlases. This is crucial for understanding Game Maker's sprite rendering system.

---

## Overview

Game Maker packs all graphical assets into **texture atlases** (also called texture pages or sprite sheets). The TPAG chunk maps rectangular regions on these atlases to individual sprite frames, background images, and font glyphs.

```
Texture Atlas (TXTR)              TPAG Entries
┌────────────────────────────┐    
│ ┌───┐ ┌─────┐ ┌──┐        │    TPAG[0] → Sprite frame 0
│ │ A │ │  B  │ │C │        │    TPAG[1] → Sprite frame 1
│ └───┘ └─────┘ └──┘        │    TPAG[2] → Sprite frame 2
│ ┌──────────┐ ┌───┐        │    TPAG[3] → Background
│ │    D     │ │ E │        │    TPAG[4] → Font glyph 'A'
│ └──────────┘ └───┘        │    ...
│ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐       │    
│ │F│ │G│ │H│ │I│ │J│ ...   │    ◄── Font glyphs
│ └─┘ └─┘ └─┘ └─┘ └─┘       │    
└────────────────────────────┘
```

---

## TPAG Chunk Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of TPAG entries
0x04    4*count ptr32[]     pointers     Pointers to entries
```

---

## TPAG Entry Structure (22 bytes)

Each TPAG entry describes one rectangular region:

```
Offset  Size  Type    Field     Description
────────────────────────────────────────────────────────────────
0x00    2     uint16  src_x     Source X on texture atlas
0x02    2     uint16  src_y     Source Y on texture atlas
0x04    2     uint16  src_w     Source width (cropped)
0x06    2     uint16  src_h     Source height (cropped)
0x08    2     uint16  tgt_x     Target X offset in sprite
0x0A    2     uint16  tgt_y     Target Y offset in sprite
0x0C    2     uint16  tgt_w     Target width (full sprite)
0x0E    2     uint16  tgt_h     Target height (full sprite)
0x10    2     uint16  bound_w   Bounding box width
0x12    2     uint16  bound_h   Bounding box height
0x14    2     uint16  tex_id    Texture page index
```

---

## Sprite Trimming Explained

Game Maker optimizes texture atlas space by **trimming transparent pixels** from sprites. The TPAG entry stores both the trimmed region and the information needed to reconstruct the full sprite.

### Example: A 64x64 Sprite with Transparency

**Original sprite in editor:**
```
Full sprite canvas: 64x64
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│                                                                │
│              ┌────────────────────────┐                        │
│              │████████████████████████│                        │
│              │██                    ██│                        │
│              │██   Actual pixels    ██│                        │
│              │██   (non-transparent)██│                        │
│              │██                    ██│                        │
│              │████████████████████████│                        │
│              └────────────────────────┘                        │
│                        ▲                                       │
│                   (tgt_x=12, tgt_y=8)                         │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

**Stored in texture atlas (cropped):**
```
┌────────────────────────┐
│████████████████████████│
│██                    ██│
│██   Actual pixels    ██│ ◄── Only this 40x28 region is stored
│██                    ██│
│████████████████████████│
└────────────────────────┘
```

**TPAG values:**
```
src_x = 256    (position on atlas)
src_y = 128    (position on atlas)
src_w = 40     (cropped width)
src_h = 28     (cropped height)
tgt_x = 12     (where to place on 64x64 canvas)
tgt_y = 8      (where to place on 64x64 canvas)
tgt_w = 64     (full sprite width)
tgt_h = 64     (full sprite height)
tex_id = 0     (which texture atlas)
```

---

## Reconstruction Algorithm

To reconstruct a full sprite frame from TPAG data:

```python
def reconstruct_sprite_frame(tpag, texture_atlas):
    """
    Reconstruct a full sprite frame from TPAG entry.
    
    Args:
        tpag: TPAG entry with src/tgt coordinates
        texture_atlas: PIL Image of the texture page
    
    Returns:
        PIL Image of full sprite frame with transparency
    """
    # 1. Crop the stored region from the atlas
    cropped = texture_atlas.crop((
        tpag.src_x,
        tpag.src_y,
        tpag.src_x + tpag.src_w,
        tpag.src_y + tpag.src_h
    ))
    
    # 2. Create full-size transparent canvas
    full_frame = Image.new('RGBA', (tpag.tgt_w, tpag.tgt_h), (0, 0, 0, 0))
    
    # 3. Paste cropped image at target offset
    full_frame.paste(cropped, (tpag.tgt_x, tpag.tgt_y))
    
    return full_frame
```

### Visual Representation

```
Step 1: Get texture atlas          Step 2: Crop source region
┌──────────────────────────┐       ┌────────────────────────┐
│  ┌────┐                  │       │████████████████████████│
│  │████│ ◄── src region   │  ──►  │██                    ██│
│  │████│                  │       │██   Cropped Image    ██│
│  └────┘                  │       │██                    ██│
│                          │       │████████████████████████│
└──────────────────────────┘       └────────────────────────┘

Step 3: Create canvas              Step 4: Paste at offset
┌────────────────────────────┐     ┌────────────────────────────┐
│                            │     │                            │
│    (tgt_x, tgt_y)          │     │   ┌────────────────────┐   │
│    ▼                       │     │   │████████████████████│   │
│    ┌──────────────────┐    │     │   │██                ██│   │
│    │                  │    │ ──► │   │██  Final Frame  ██│   │
│    │  Empty Canvas    │    │     │   │██                ██│   │
│    │   64 x 64        │    │     │   │████████████████████│   │
│    │                  │    │     │   └────────────────────┘   │
│    └──────────────────┘    │     │                            │
└────────────────────────────┘     └────────────────────────────┘
```

---

## Edge Cases

### No Trimming (tgt_x = 0, tgt_y = 0)

If the sprite has no transparent border:
```
src_w = tgt_w
src_h = tgt_h
tgt_x = 0
tgt_y = 0
```
The cropped region IS the full frame.

### Fully Transparent Frame

Some sprites may have fully transparent frames:
```
src_w = 0
src_h = 0
```
Create an empty transparent canvas of `tgt_w × tgt_h`.

### Single Pixel Sprites

```
src_w = 1
src_h = 1
tgt_w = 1
tgt_h = 1
tgt_x = 0
tgt_y = 0
```

---

## TPAG Users

### Sprites (SPRT)

Each sprite frame has a TPAG pointer:
```
Sprite "spr_player"
├── Frame 0 → TPAG[142]
├── Frame 1 → TPAG[143]
├── Frame 2 → TPAG[144]
└── Frame 3 → TPAG[145]
```

The sprite definition also stores `width` and `height` which should match `tgt_w` and `tgt_h` of its TPAG entries.

### Backgrounds (BGND)

Each background has a single TPAG pointer:
```
Background "bg_tileset"
└── TPAG[256]
```

For backgrounds:
- `tgt_x` and `tgt_y` are typically 0
- `src_w` = `tgt_w` (no trimming)

### Fonts (FONT)

Fonts use TPAG for the entire glyph atlas:
```
Font "fnt_main"
└── TPAG[512]  (entire font texture region)
```

Individual glyphs are positioned using the font's glyph table, which contains coordinates relative to the font's TPAG region.

---

## Texture Atlas Layout

### Multiple Texture Pages

Large games may have multiple texture atlases:

```
TXTR[0] - 2048x2048 - Sprites, backgrounds
TXTR[1] - 2048x2048 - More sprites
TXTR[2] - 1024x1024 - Fonts, UI
TXTR[3] - 512x512   - Particles
```

The `tex_id` field in TPAG indicates which atlas contains the source region.

### Texture Page Sizes

Common sizes (power of 2):
- 256×256
- 512×512
- 1024×1024
- 2048×2048
- 4096×4096

### Packing Algorithm

Game Maker uses a bin-packing algorithm to fit sprites efficiently:

```
┌─────────────────────────────────────────────────────┐
│████████│████████████│██│                            │
│████████│████████████│██│                            │
│████████│████████████│──┴──────────────────────────┐ │
│────────┴────────────│                             │ │
│█████│███│██████████││                             │ │
│█████│███│██████████││                             │ │
│█████│───┴──────────┘│                             │ │
│─────┘               │       (empty space)         │ │
│███████████│█████████│                             │ │
│███████████│█████████│                             │ │
│███████████│█████████│                             │ │
│───────────┴─────────┴─────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

---

## Bounds vs Target Dimensions

The `bound_w` and `bound_h` fields represent the **bounding box** dimensions, which may differ from `tgt_w` and `tgt_h`:

```
bound_w/bound_h = Collision bounding box
tgt_w/tgt_h     = Visual sprite dimensions
```

For most sprites, these are the same. They differ when:
- Manual bounding box is set in GM
- Collision mask differs from visual

---

## Performance Considerations

### Why Texture Atlases?

1. **Reduced Draw Calls** - Single texture bind for multiple sprites
2. **GPU Efficiency** - Power-of-2 textures are optimized
3. **Memory Alignment** - Better memory access patterns

### Trimming Benefits

1. **Smaller Atlas Size** - Less wasted space
2. **Faster Loading** - Less data to transfer
3. **More Sprites Per Atlas** - Efficient packing

---

## Code Examples

### Python: Extract All TPAG Entries

```python
def parse_tpag_chunk(data, chunk_offset):
    count = struct.unpack_from('<I', data, chunk_offset)[0]
    entries = []
    
    for i in range(count):
        ptr = struct.unpack_from('<I', data, chunk_offset + 4 + i*4)[0]
        entry = {
            'src_x':   struct.unpack_from('<H', data, ptr)[0],
            'src_y':   struct.unpack_from('<H', data, ptr + 2)[0],
            'src_w':   struct.unpack_from('<H', data, ptr + 4)[0],
            'src_h':   struct.unpack_from('<H', data, ptr + 6)[0],
            'tgt_x':   struct.unpack_from('<H', data, ptr + 8)[0],
            'tgt_y':   struct.unpack_from('<H', data, ptr + 10)[0],
            'tgt_w':   struct.unpack_from('<H', data, ptr + 12)[0],
            'tgt_h':   struct.unpack_from('<H', data, ptr + 14)[0],
            'bound_w': struct.unpack_from('<H', data, ptr + 16)[0],
            'bound_h': struct.unpack_from('<H', data, ptr + 18)[0],
            'tex_id':  struct.unpack_from('<H', data, ptr + 20)[0],
        }
        entries.append(entry)
    
    return entries
```

### Python: Batch Export Sprites

```python
def export_sprite_frames(sprite, tpag_list, textures, output_dir):
    for i, frame_ptr in enumerate(sprite.frame_pointers):
        tpag = tpag_list[frame_ptr]
        texture = textures[tpag['tex_id']]
        
        # Crop from atlas
        cropped = texture.crop((
            tpag['src_x'],
            tpag['src_y'],
            tpag['src_x'] + tpag['src_w'],
            tpag['src_y'] + tpag['src_h']
        ))
        
        # Create full frame
        frame = Image.new('RGBA', (sprite.width, sprite.height), (0,0,0,0))
        frame.paste(cropped, (tpag['tgt_x'], tpag['tgt_y']))
        
        # Save
        frame.save(f"{output_dir}/{sprite.name}_frame_{i:04d}.png")
```

---

## See Also

- [[Chunk Reference](https://claude.ai/chat/Chunk-Reference.md)](Chunk-Reference.md) - SPRT, BGND, FONT structures
- [[Room Structure](https://claude.ai/chat/Room-Structure.md)](Room-Structure.md) - How tiles use backgrounds
- [[File Format Overview](https://claude.ai/chat/File-Format-Overview.md)](File-Format-Overview.md) - General format info