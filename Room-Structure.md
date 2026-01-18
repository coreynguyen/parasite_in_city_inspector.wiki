<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Room Structure</h1>
<p>Rooms in Game Maker represent individual levels, scenes, or screens. This document details the internal structure of room data in <code>data.win</code>.</p>
<hr>
<h2>Overview</h2>
<p>A room consists of:</p>
<ul>
<li><strong>Metadata</strong> - Name, dimensions, speed, flags</li>
<li><strong>Backgrounds</strong> - Up to 8 background layers</li>
<li><strong>Views</strong> - Camera/viewport definitions</li>
<li><strong>Instances</strong> - Object instances placed in the room</li>
<li><strong>Tiles</strong> - Tile layer instances from tilesets</li>
</ul>
<pre><code>Room "rm_level1"
┌──────────────────────────────────────────────────┐
│  Background Layer 0 (parallax sky)               │
│  ┌────────────────────────────────────────────┐  │
│  │  Tile Layer (depth 1000)                   │  │
│  │  ┌──────────────────────────────────────┐  │  │
│  │  │  Instance: obj_player @ (100, 200)   │  │  │
│  │  │  Instance: obj_enemy @ (300, 200)    │  │  │
│  │  │  Tile Layer (depth -100)             │  │  │
│  │  └──────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────┘  │
│  Foreground Layer 7 (HUD frame)                  │
└──────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Room Entry Structure</h2>
<pre><code>Offset  Size  Type    Field           Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr        Pointer to room name
0x04    4     ptr32   caption_ptr     Pointer to window caption
0x08    4     uint32  width           Room width in pixels
0x0C    4     uint32  height          Room height in pixels
0x10    4     uint32  speed           Game speed (steps/second)
0x14    4     bool32  persistent      Room persists when leaving
0x18    4     uint32  bg_color        Background color (0xAARRGGBB)
0x1C    4     bool32  draw_bg_color   Whether to draw bg color
0x20    4     ptr32   creation_ptr    Pointer to creation code
0x24    4     uint32  flags           Room flags bitfield
0x28    4     ptr32   backgrounds_ptr Pointer to backgrounds list
0x2C    4     ptr32   views_ptr       Pointer to views list
0x30    4     ptr32   instances_ptr   Pointer to instances list
0x34    4     ptr32   tiles_ptr       Pointer to tiles list
</code></pre>
<h3>Room Flags (0x24)</h3>

Bit | Flag | Description
-- | -- | --
0 | ENABLE_VIEWS | Views are enabled
1 | CLEAR_DISPLAY | Clear display buffer
2 | CLEAR_VIEW | Clear view background


<hr>
<h2>Room Rendering Algorithm</h2>
<pre><code class="language-python">def render_room(room):
    # 1. Clear with background color
    if room.draw_bg_color:
        fill(room.bg_color)
    
    # 2. Draw non-foreground backgrounds
    for i, bg in enumerate(room.backgrounds):
        if bg.visible and not bg.foreground:
            draw_background(bg)
    
    # 3. Collect all depth-sorted elements
    elements = []
    for tile in room.tiles:
        elements.append(('tile', tile.depth, tile))
    for inst in room.instances:
        obj = get_object(inst.obj_index)
        elements.append(('inst', obj.depth, inst, obj))
    
    # 4. Sort by depth (highest first = drawn first = behind)
    elements.sort(key=lambda e: -e[1])
    
    # 5. Draw elements
    for elem in elements:
        if elem[0] == 'tile':
            draw_tile(elem[2])
        else:
            if elem[3].visible:
                draw_instance(elem[2], elem[3])
    
    # 6. Draw foreground backgrounds
    for i, bg in enumerate(room.backgrounds):
        if bg.visible and bg.foreground:
            draw_background(bg)
</code></pre>
<hr>
<h2>GM:S 2.x Extensions</h2>
<p>Game Maker Studio 2.x adds additional room features:</p>
<h3>Layer System (GM:S 2.0+)</h3>
<p>Rooms use an explicit layer system instead of depth values:</p>
<ul>
<li>Asset Layers (sprites, tiles)</li>
<li>Instance Layers</li>
<li>Tile Layers (new tilemap system)</li>
<li>Background Layers</li>
<li>Effect Layers</li>
</ul>
<h3>Room Data Structure (GM:S 2.3+)</h3>
<p>Additional fields after standard structure:</p>
<pre><code>0x38    4     ptr32   layers_ptr      Pointer to layers list
0x3C    4     bool32  physics_world   Enable physics
0x40    4     float32 physics_gx      Gravity X
0x44    4     float32 physics_gy      Gravity Y
0x48    4     float32 physics_ppm     Pixels per meter
</code></pre>
<hr>
<h2>See Also</h2>
<ul>
<li><a href="https://claude.ai/chat/Chunk-Reference.md">Chunk Reference</a> - All chunk types</li>
<li><a href="https://claude.ai/chat/TPAG-Texture-Pages.md">TPAG Texture Pages</a> - Texture atlas system</li>
<li><a href="https://claude.ai/chat/File-Format-Overview.md">File Format Overview</a> - General format info</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Room Structure

Rooms in Game Maker represent individual levels, scenes, or screens. This document details the internal structure of room data in `data.win`.

---

## Overview

A room consists of:
- **Metadata** - Name, dimensions, speed, flags
- **Backgrounds** - Up to 8 background layers
- **Views** - Camera/viewport definitions
- **Instances** - Object instances placed in the room
- **Tiles** - Tile layer instances from tilesets

```
Room "rm_level1"
┌──────────────────────────────────────────────────┐
│  Background Layer 0 (parallax sky)               │
│  ┌────────────────────────────────────────────┐  │
│  │  Tile Layer (depth 1000)                   │  │
│  │  ┌──────────────────────────────────────┐  │  │
│  │  │  Instance: obj_player @ (100, 200)   │  │  │
│  │  │  Instance: obj_enemy @ (300, 200)    │  │  │
│  │  │  Tile Layer (depth -100)             │  │  │
│  │  └──────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────┘  │
│  Foreground Layer 7 (HUD frame)                  │
└──────────────────────────────────────────────────┘
```

---

## Room Entry Structure

```
Offset  Size  Type    Field           Description
────────────────────────────────────────────────────────────────
0x00    4     ptr32   name_ptr        Pointer to room name
0x04    4     ptr32   caption_ptr     Pointer to window caption
0x08    4     uint32  width           Room width in pixels
0x0C    4     uint32  height          Room height in pixels
0x10    4     uint32  speed           Game speed (steps/second)
0x14    4     bool32  persistent      Room persists when leaving
0x18    4     uint32  bg_color        Background color (0xAARRGGBB)
0x1C    4     bool32  draw_bg_color   Whether to draw bg color
0x20    4     ptr32   creation_ptr    Pointer to creation code
0x24    4     uint32  flags           Room flags bitfield
0x28    4     ptr32   backgrounds_ptr Pointer to backgrounds list
0x2C    4     ptr32   views_ptr       Pointer to views list
0x30    4     ptr32   instances_ptr   Pointer to instances list
0x34    4     ptr32   tiles_ptr       Pointer to tiles list
```

### Room Flags (0x24)

| Bit | Flag | Description |
|-----|------|-------------|
| 0 | ENABLE_VIEWS | Views are enabled |
| 1 | CLEAR_DISPLAY | Clear display buffer |
| 2 | CLEAR_VIEW | Clear view background |

---

## Background Layers

Rooms can have up to 8 background layers (indices 0-7).

### Background List Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of bg definitions
0x04    4*count ptr32[]     pointers     Pointers to bg definitions
```

### Background Definition (per layer)

```
Offset  Size  Type    Field       Description
────────────────────────────────────────────────────────────────
0x00    4     bool32  visible     Layer is visible
0x04    4     bool32  foreground  Draw in front (not behind)
0x08    4     int32   bg_index    Background resource index (-1 = none)
0x0C    4     int32   x           X offset
0x10    4     int32   y           Y offset
0x14    4     bool32  tile_h      Tile horizontally
0x18    4     bool32  tile_v      Tile vertically
0x1C    4     float32 speed_h     Horizontal scroll speed
0x20    4     float32 speed_v     Vertical scroll speed
0x24    4     bool32  stretch     Stretch to fill room
```

### Layer Order

Backgrounds are drawn in this order:
1. Background color (if enabled)
2. Backgrounds with `foreground = false` (indices 0-7, back to front)
3. Tiles (sorted by depth, highest first)
4. Instances (sorted by depth, highest first)
5. Backgrounds with `foreground = true` (indices 0-7, back to front)

---

## Views

Views define camera regions and viewport areas.

### View List Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of views (usually 8)
0x04    4*count ptr32[]     pointers     Pointers to view definitions
```

### View Definition

```
Offset  Size  Type    Field       Description
────────────────────────────────────────────────────────────────
0x00    4     bool32  visible     View is active
0x04    4     int32   view_x      View X in room
0x08    4     int32   view_y      View Y in room
0x0C    4     int32   view_w      View width
0x10    4     int32   view_h      View height
0x14    4     int32   port_x      Viewport X on screen
0x18    4     int32   port_y      Viewport Y on screen
0x1C    4     int32   port_w      Viewport width
0x20    4     int32   port_h      Viewport height
0x24    4     int32   border_h    Horizontal border
0x28    4     int32   border_v    Vertical border
0x2C    4     int32   speed_h     Horizontal follow speed
0x30    4     int32   speed_v     Vertical follow speed
0x34    4     int32   obj_id      Object to follow (-1 = none)
```

### View Diagram

```
Room (1920x1080)
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│    View (view_x, view_y)                                    │
│    ┌─────────────────────────┐                              │
│    │                         │ view_h                       │
│    │      Visible Area       │                              │
│    │                         │                              │
│    └─────────────────────────┘                              │
│           view_w                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘

                        ▼ Renders to

Screen/Window
┌───────────────────────────────────┐
│  ┌─────────────────────────┐      │
│  │                         │      │
│  │    Viewport             │      │ (port_x, port_y)
│  │    port_w x port_h      │      │
│  │                         │      │
│  └─────────────────────────┘      │
└───────────────────────────────────┘
```

---

## Instances

Object instances placed in the room.

### Instance List Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of instances
0x04    4*count ptr32[]     pointers     Pointers to instance entries
```

### Instance Entry

```
Offset  Size  Type    Field        Description
────────────────────────────────────────────────────────────────
0x00    4     int32   x            X position in room
0x04    4     int32   y            Y position in room
0x08    4     int32   obj_index    Object resource index
0x0C    4     uint32  inst_id      Unique instance ID
0x10    4     ptr32   creation_ptr Creation code pointer
0x14    4     float32 scale_x      Horizontal scale
0x18    4     float32 scale_y      Vertical scale
0x1C    4     uint32  color        Blend color (0xAARRGGBB)
0x20    4     float32 rotation     Rotation angle (degrees)
```

### Instance IDs

- Instance IDs are globally unique across the entire game
- IDs typically start at 100000 and increment
- Used for `instance_find()`, `instance_exists()`, etc.

---

## Tiles

Tile instances from tilesets (backgrounds).

### Tile List Structure

```
Offset  Size    Type        Field        Description
────────────────────────────────────────────────────────────────
0x00    4       uint32      count        Number of tiles
0x04    4*count ptr32[]     pointers     Pointers to tile entries
```

### Tile Entry

```
Offset  Size  Type    Field       Description
────────────────────────────────────────────────────────────────
0x00    4     int32   x           X position in room
0x04    4     int32   y           Y position in room
0x08    4     int32   bg_index    Background/tileset index
0x0C    4     int32   src_x       Source X in tileset
0x10    4     int32   src_y       Source Y in tileset
0x14    4     int32   width       Tile width
0x18    4     int32   height      Tile height
0x1C    4     int32   depth       Drawing depth
0x20    4     uint32  inst_id     Unique tile instance ID
0x24    4     float32 scale_x     Horizontal scale (negative = flip)
0x28    4     float32 scale_y     Vertical scale (negative = flip)
0x2C    4     uint32  color       Blend color (0xAARRGGBB)
```

### Tile Coordinates

```
Tileset (bg_index)
┌───────────────────────────────────────┐
│   │   │   │   │   │   │   │   │   │   │
│───┼───┼───┼───┼───┼───┼───┼───┼───┼───│
│   │   │ X │   │   │   │   │   │   │   │  ◄── (src_x, src_y)
│───┼───┼───┼───┼───┼───┼───┼───┼───┼───│
│   │   │   │   │   │   │   │   │   │   │
└───────────────────────────────────────┘

Room
┌─────────────────────────────────────────┐
│                                         │
│                                         │
│           ┌───┐                         │
│           │ X │  ◄── (x, y) in room     │
│           └───┘                         │
│                                         │
└─────────────────────────────────────────┘
```

### Tile Transformations

**Scale Values:**
- `scale_x = 1.0` - Normal
- `scale_x = -1.0` - Horizontally flipped
- `scale_x = 2.0` - Doubled width
- `scale_y = -1.0` - Vertically flipped

**Position with Negative Scale:**
When `scale_x` is negative, the tile is flipped and the position represents the **right edge** instead of left:

```
scale_x = 1.0                scale_x = -1.0
   x                            x - width
   ▼                            ▼
   ┌─────┐                      ┌─────┐
   │ A B │                      │ B A │  (flipped)
   │ C D │                      │ D C │
   └─────┘                      └─────┘
```

---

## Depth Sorting

All drawable elements (tiles, instances) are sorted by depth:

| Depth | Draw Order |
|-------|------------|
| +1000 | First (behind) |
| +100 | ... |
| 0 | Default |
| -100 | ... |
| -1000 | Last (in front) |

### Depth Ranges by Convention

| Range | Typical Use |
|-------|-------------|
| 10000+ | Far backgrounds |
| 1000-9999 | Background tiles |
| 100-999 | Background objects |
| 0-99 | Main game objects |
| -100 to -999 | Foreground objects |
| -1000 to -9999 | Foreground tiles |
| -10000- | UI/HUD elements |

---

## Room Rendering Algorithm

```python
def render_room(room):
    # 1. Clear with background color
    if room.draw_bg_color:
        fill(room.bg_color)
    
    # 2. Draw non-foreground backgrounds
    for i, bg in enumerate(room.backgrounds):
        if bg.visible and not bg.foreground:
            draw_background(bg)
    
    # 3. Collect all depth-sorted elements
    elements = []
    for tile in room.tiles:
        elements.append(('tile', tile.depth, tile))
    for inst in room.instances:
        obj = get_object(inst.obj_index)
        elements.append(('inst', obj.depth, inst, obj))
    
    # 4. Sort by depth (highest first = drawn first = behind)
    elements.sort(key=lambda e: -e[1])
    
    # 5. Draw elements
    for elem in elements:
        if elem[0] == 'tile':
            draw_tile(elem[2])
        else:
            if elem[3].visible:
                draw_instance(elem[2], elem[3])
    
    # 6. Draw foreground backgrounds
    for i, bg in enumerate(room.backgrounds):
        if bg.visible and bg.foreground:
            draw_background(bg)
```

---

## GM:S 2.x Extensions

Game Maker Studio 2.x adds additional room features:

### Layer System (GM:S 2.0+)

Rooms use an explicit layer system instead of depth values:
- Asset Layers (sprites, tiles)
- Instance Layers
- Tile Layers (new tilemap system)
- Background Layers
- Effect Layers

### Room Data Structure (GM:S 2.3+)

Additional fields after standard structure:
```
0x38    4     ptr32   layers_ptr      Pointer to layers list
0x3C    4     bool32  physics_world   Enable physics
0x40    4     float32 physics_gx      Gravity X
0x44    4     float32 physics_gy      Gravity Y
0x48    4     float32 physics_ppm     Pixels per meter
```

---

## See Also

- [[Chunk Reference](https://claude.ai/chat/Chunk-Reference.md)](Chunk-Reference.md) - All chunk types
- [[TPAG Texture Pages](https://claude.ai/chat/TPAG-Texture-Pages.md)](TPAG-Texture-Pages.md) - Texture atlas system
- [[File Format Overview](https://claude.ai/chat/File-Format-Overview.md)](File-Format-Overview.md) - General format info