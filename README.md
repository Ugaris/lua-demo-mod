# Ugaris Demo Mod

A comprehensive demonstration mod for the Ugaris Client that showcases all available Lua API features.

## Features

This mod provides interactive overlays demonstrating:

- **Player Info Overlay** (F9) - Username, world position, tick, FPS, HP/MP bars
- **Stats Panel** (F10) - Character sheet with base/modified stats, gear bonuses
- **Mouse Tracker** - Coordinate conversion (screen -> local -> world), cursor crosshair
- **World Scanner** - Tile information, items on ground nearby
- **Character Radar** - Scan map tiles for NPCs/players, target brackets
- **Target Info** - Selection details, look/inspect, equipment check
- **Skills & Items** - Raise costs, containers, quest progress, inventory

## Installation

### Via Ugaris Launcher (Recommended)

1. Open the Ugaris Launcher
2. Go to **Options > Developer > Enable Mod Manager**
3. Navigate to the **Mods** section
4. Click **Install from URL**
5. Enter: `ugaris/ugaris-demo-mod`

### Manual Installation

1. Download the `src/init.lua` file
2. Create a folder at `<game_directory>/mods/demo/`
3. Copy `init.lua` into that folder

## Usage

Once in-game, type `#demo` in chat to see all available commands:

| Command | Description |
|---------|-------------|
| `#demo_overlay` | Toggle player info panel (or press F9) |
| `#demo_stats` | Toggle stats panel (or press F10) |
| `#demo_mouse` | Toggle cursor coordinates + crosshair |
| `#demo_map` | Toggle world scanner (tile info, items) |
| `#demo_players` | Toggle nearby characters radar |
| `#demo_select` | Toggle target info, inspect details |
| `#demo_skills` | Toggle skills, quests, inventory |
| `#demo_all` | Enable all overlays |
| `#demo_off` | Disable all overlays |
| `#demo_info` | Show mod state info |
| `#demo_copy` | Copy all stats to clipboard |
| `#demo_say <msg>` | Send chat message via API |
| `#demo_test` | Run comprehensive API tests |

### Stats Panel Navigation

When the stats panel is open:
- Press `,` or `.` to cycle through stat pages
- Press `c` to copy all stats to clipboard

## API Reference

This mod demonstrates the complete Lua mod API. See the source code comments for detailed documentation of all available functions:

### Callback Registration
```lua
register(event_name, callback_function)
-- Events: on_init, on_exit, on_gamestart, on_tick, on_frame,
--         on_mouse_move, on_mouse_click, on_keydown, on_keyup,
--         on_client_cmd, on_areachange, on_before_reload, on_after_reload
```

### Rendering
```lua
client.render_text(x, y, color, flags, text) -> width
client.render_rect(sx, sy, ex, ey, color)
client.render_line(fx, fy, tx, ty, color)
client.render_pixel(x, y, color)
client.render_sprite(sprite, x, y, light, align)
client.rgb(r, g, b) -> color  -- r,g,b: 0-31
```

### Game Data
```lua
client.get_hp(), get_mana(), get_rage(), get_endurance(), get_lifeshield()
client.get_experience(), get_gold(), get_tick()
client.get_username() -> string
client.get_origin() -> x, y
client.get_player_world_pos() -> worldx, worldy
client.get_value(type, idx) -> value  -- type: 0=modified, 1=base
```

### Coordinate Conversion
```lua
client.get_mouse() -> x, y (screen coords)
client.stom(scrx, scry) -> mapx, mapy (screen to map)
client.mtos(mapx, mapy) -> scrx, scry (map to screen)
client.get_world_pos(mapx, mapy) -> worldx, worldy
```

### Selection & Targeting
```lua
client.get_chrsel() -> mn or nil
client.get_itmsel() -> mn or nil
client.get_mapsel() -> mn or nil
client.get_action() -> {act, x, y}
```

### Constants

Available via the `C` table:
- **Stats**: `C.V_HP`, `C.V_MANA`, `C.V_STR`, `C.V_AGI`, `C.V_INT`, `C.V_WIS`
- **Combat**: `C.V_ARMOR`, `C.V_WEAPON`, `C.V_ATTACK`, `C.V_PARRY`
- **Magic**: `C.V_BLESS`, `C.V_HEAL`, `C.V_FREEZE`, `C.V_FIREBALL`
- **UI**: `C.DOT_TL`, `C.DOT_BR`, `C.DOT_INV`, `C.DOT_SKL`
- **Map**: `C.MAPDX`, `C.MAPDY`, `C.DIST`, `C.MAXCHARS`

## Development

### Hot Reload

The mod supports hot-reloading. Make changes to `init.lua` and the client will automatically reload the mod (if hot-reload is enabled).

### Testing

Run `#demo_test` in-game to execute a comprehensive test suite that validates all API functions are working correctly.

## License

MIT License - See [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.
