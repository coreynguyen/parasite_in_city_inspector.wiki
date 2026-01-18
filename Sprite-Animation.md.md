# Sprite Animation

This document covers how sprites and animation frames are stored and rendered in Game Maker's data.win format.

---

## Overview

Sprites in Game Maker consist of:
- **Metadata** - Name, dimensions, origin, collision bounds
- **Frames** - One or more images (TPAG references)
- **Collision Mask** - Per-frame or shared collision data

```
Sprite: spr_player_walk
├── Properties
│   ├── Width: 64
│   ├── Height: 64
│   ├── Origin: (32, 60)
│   └── BBox: (8, 4, 56, 64)
│
└── Frames
    ├── Frame 0 → TPAG[100]
    ├── Frame 1 → TPAG[101]
    ├── Frame 2 → TPAG[102]
    ├── Frame 3 → TPAG[103]
    ├── Frame 4 → TPAG[104]
    └── Frame 5 → TPAG[105]
```

---

## SPRT Chunk Structure

### Sprite List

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
0x0C    4       int32     margin_left    Bounding box left edge
0x10    4       int32     margin_right   Bounding box right edge
0x14    4       int32     margin_bottom  Bounding box bottom edge
0x18    4       int32     margin_top     Bounding box top edge
0x1C    4       uint32    transparent    Transparent color (legacy)
0x20    4       uint32    smooth         Smooth edges flag
0x24    4       uint32    preload        Preload texture flag
0x28    4       uint32    bbox_mode      Bounding box mode
0x2C    4       uint32    sep_masks      Separate collision masks
0x30    4       int32     origin_x       Origin X coordinate
0x34    4       int32     origin_y       Origin Y coordinate
0x38    4       uint32    frame_count    Number of frames
0x3C    4*count ptr32[]   frame_ptrs     Pointers to TPAG entries
```

---

## Sprite Properties

### Dimensions (width, height)

The **full canvas size** of the sprite in pixels. All frames share these dimensions.

```
┌────────────────────────┐
│                        │
│    Full Canvas         │ height
│    (64 x 64)           │
│                        │
└────────────────────────┘
         width
```

### Origin (origin_x, origin_y)

The **pivot point** for positioning, rotation, and scaling. Coordinates are relative to top-left.

```
Common Origins:
                                     
Top-Left (0, 0)        Center (w/2, h/2)      Bottom-Center (w/2, h)
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│●              │      │               │      │               │
│               │      │       ●       │      │               │
│               │      │               │      │       ●       │
└───────────────┘      └───────────────┘      └───────────────┘

● = Origin point
```

**Usage:**
- `draw_sprite(spr, img, x, y)` draws with origin at (x, y)
- Rotation pivots around origin
- Scaling scales from origin

### Bounding Box (margins)

Collision detection bounds. Stored as margins from sprite edges:

```
                margin_top
                    │
        ┌───────────▼───────────┐
        │   ┌───────────────┐   │
margin_ │   │               │   │ margin_
 left ──┼──►│  Bounding Box │◄──┼── right
        │   │               │   │
        │   └───────────────┘   │
        └───────────▲───────────┘
                    │
              margin_bottom

Actual bbox coordinates:
  left   = margin_left
  top    = margin_top
  right  = width - margin_right
  bottom = height - margin_bottom
```

### Bounding Box Modes

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Automatic | Calculated from non-transparent pixels |
| 1 | Full Image | Uses entire sprite dimensions |
| 2 | Manual | User-defined in IDE |

---

## Animation Frames

### Frame Storage

Each frame is stored as a pointer to a TPAG entry:

```python
sprite.frame_count = 6
sprite.frame_ptrs = [
    0x00012340,  # Frame 0 TPAG
    0x00012354,  # Frame 1 TPAG
    0x00012368,  # Frame 2 TPAG
    0x0001237C,  # Frame 3 TPAG
    0x00012390,  # Frame 4 TPAG
    0x000123A4,  # Frame 5 TPAG
]
```

### Frame Reconstruction

See [TPAG Texture Pages](TPAG-Texture-Pages.md) for details on reconstructing frames from texture atlases.

```python
def get_sprite_frame(sprite, frame_index, tpag_list, textures):
    # Get TPAG entry for this frame
    tpag_ptr = sprite.frame_ptrs[frame_index]
    tpag = tpag_list[tpag_ptr]
    
    # Get texture atlas
    texture = textures[tpag.tex_id]
    
    # Crop from atlas
    cropped = texture.crop((
        tpag.src_x, tpag.src_y,
        tpag.src_x + tpag.src_w,
        tpag.src_y + tpag.src_h
    ))
    
    # Create full frame with transparency
    frame = Image.new('RGBA', (sprite.width, sprite.height), (0,0,0,0))
    frame.paste(cropped, (tpag.tgt_x, tpag.tgt_y))
    
    return frame
```

---

## Animation Playback

### Image Index

In Game Maker, animation is controlled via `image_index`:
- **Integer part**: Current frame (0 to frame_count-1)
- **Fractional part**: Progress to next frame

```
image_index = 2.5

Frame: 2      Progress: 50% to frame 3
  │               │
  ▼               ▼
┌───┬───┬───┬───┬───┬───┐
│ 0 │ 1 │ 2●│ 3 │ 4 │ 5 │
└───┴───┴───┴───┴───┴───┘
```

### Image Speed

`image_speed` controls animation rate:
- `1.0` - One frame per game step
- `0.5` - Half speed (2 steps per frame)
- `0.0` - Paused
- `2.0` - Double speed

```
image_index += image_speed  // Each step
image_index %= frame_count  // Wrap around
```

### Typical Animation Loop

```gml
// In Game Maker GML:
// Automatic animation (default)
image_speed = 1;  // Animate at room speed

// Manual animation
image_speed = 0;
image_index = floor(my_timer / 10);  // Custom timing

// Ping-pong animation
if (image_index >= image_number - 1) {
    image_speed = -image_speed;
}
```

---

## Sprite Flags

### Smooth Edges

When enabled, uses bilinear filtering:
- **Off (0)**: Nearest-neighbor (pixel-perfect)
- **On (1)**: Bilinear interpolation (smooth)

```
Nearest (smooth=0)          Bilinear (smooth=1)
┌───┬───┬───┬───┐          ┌───────────────┐
│███│███│   │   │          │▓▓▓▓▓▒▒░░░░░░░│
│███│███│   │   │          │▓▓▓▓▓▒▒░░░░░░░│
│   │   │   │   │   vs     │▒▒▒▒▒▒▒░░░░░░░│
│   │   │   │   │          │░░░░░░░░░░░░░░│
└───┴───┴───┴───┘          └───────────────┘
   Sharp edges              Smooth gradients
```

### Preload

When enabled, texture is loaded at game start instead of on first use.

### Separate Collision Masks

| Value | Mode | Description |
|-------|------|-------------|
| 0 | Shared | Single mask for all frames |
| 1 | Separate | Per-frame collision masks |

---

## Collision Masks

### Mask Types

Game Maker supports various collision precision levels:

| Type | Description |
|------|-------------|
| Rectangle | Bounding box only |
| Ellipse | Oval shape |
| Diamond | Rotated square |
| Precise | Per-pixel collision |

### Precise Collision Data

For precise collision, mask data may be stored after frame pointers:

```
Offset            Size        Description
────────────────────────────────────────────────────────────────
0x3C + 4*frames   varies      Collision mask data (if sep_masks)
```

Mask format:
- 1 bit per pixel
- Packed into bytes
- One mask per frame (if sep_masks=1) or one shared mask

---

## Multi-Frame Sprites Example

### Walk Cycle (8 frames)

```
Frame 0    Frame 1    Frame 2    Frame 3
┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐
│  ○   │   │  ○   │   │  ○   │   │  ○   │
│ /│\  │   │ /│\  │   │  │\  │   │  │   │
│ / \  │   │ │ │  │   │ / │  │   │ / \  │
└──────┘   └──────┘   └──────┘   └──────┘

Frame 4    Frame 5    Frame 6    Frame 7
┌──────┐   ┌──────┐   ┌──────┐   ┌──────┐
│  ○   │   │  ○   │   │  ○   │   │  ○   │
│ /│   │   │ /│\  │   │ /│\  │   │  │\  │
│  │ \ │   │  │ │ │   │ / \  │   │ / │  │
└──────┘   └──────┘   └──────┘   └──────┘

All frames share:
- width: 32
- height: 48
- origin: (16, 47)  // Bottom center
```

### Sprite Sheet Layout (in TXTR)

```
Texture Atlas
┌─────────────────────────────────────────────────┐
│                                                 │
│  ┌────┬────┬────┬────┬────┬────┬────┬────┐     │
│  │ F0 │ F1 │ F2 │ F3 │ F4 │ F5 │ F6 │ F7 │     │
│  └────┴────┴────┴────┴────┴────┴────┴────┘     │
│  ▲                                              │
│  └── TPAG entries point here                    │
│                                                 │
│  ┌─────────────┐ ┌──────────────────────┐      │
│  │ Other       │ │ Other sprites...     │      │
│  │ sprites     │ │                      │      │
│  └─────────────┘ └──────────────────────┘      │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## Exporting Animations

### Export as Individual Frames

```python
def export_sprite(sprite, tpag_list, textures, output_dir):
    os.makedirs(output_dir, exist_ok=True)
    
    for i in range(sprite.frame_count):
        frame = get_sprite_frame(sprite, i, tpag_list, textures)
        frame.save(f"{output_dir}/{sprite.name}_{i:04d}.png")
```

### Export as Sprite Sheet

```python
def export_spritesheet(sprite, tpag_list, textures, output_path):
    # Create horizontal strip
    sheet_width = sprite.width * sprite.frame_count
    sheet_height = sprite.height
    sheet = Image.new('RGBA', (sheet_width, sheet_height), (0,0,0,0))
    
    for i in range(sprite.frame_count):
        frame = get_sprite_frame(sprite, i, tpag_list, textures)
        sheet.paste(frame, (i * sprite.width, 0))
    
    sheet.save(output_path)
```

### Export as GIF

```python
def export_gif(sprite, tpag_list, textures, output_path, fps=15):
    frames = []
    for i in range(sprite.frame_count):
        frame = get_sprite_frame(sprite, i, tpag_list, textures)
        frames.append(frame)
    
    frames[0].save(
        output_path,
        save_all=True,
        append_images=frames[1:],
        duration=1000//fps,
        loop=0
    )
```

---

## GM:S 2.x Extensions

### Nine-Slice (GM:S 2.3+)

Sprites can define nine-slice scaling regions:

```
┌─────┬───────────┬─────┐
│  1  │     2     │  3  │  Corners (1,3,7,9) don't scale
├─────┼───────────┼─────┤  Edges (2,4,6,8) scale in 1 axis
│  4  │     5     │  6  │  Center (5) scales in both axes
├─────┼───────────┼─────┤
│  7  │     8     │  9  │
└─────┴───────────┴─────┘
```

### Sprite Sequences (GM:S 2.3+)

Sequences allow complex animation with:
- Multiple tracks (sprite, audio, instance)
- Keyframe interpolation
- Nested sequences

---

## See Also

- [TPAG Texture Pages](TPAG-Texture-Pages.md) - Frame reconstruction
- [Chunk Reference](Chunk-Reference.md) - SPRT chunk details
- [Room Structure](Room-Structure.md) - Instance sprites in rooms