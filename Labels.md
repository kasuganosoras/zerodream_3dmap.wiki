You can add new labels in the `config.lua` file.

### Format
```lua
{
	name       = "lobby",        -- The label name, only use in the internal, not display name.
	text       = "Game Lobby",   -- The text should be display on the label, support emoji
	x          = -272.18,        -- World position X
	y          = -955.78,        -- World position Y
	z          = 165.0,          -- World position Z
	font       = "Arial",        -- Label font name
	fontSize   = 80,             -- Label font size, unit is "px"
	width      = nil,            -- Label width, unit is "px", leave this as nil to calculate the width automatically.
	height     = nil,            -- Label height, unit is "px", leave this as nil to calculate the height automatically.
	color      = nil,            -- Label text color, support the css format like #FFFFFF, rgb(255,0,0) or rgba(255,255,255,0.6).
	background = nil             -- Label background color, support the css format too.
}
```

### Using API
Add new label:
```lua
TriggerEvent("3DMap:AddMark", name, text, x, y, z, font, fontSize, width, height, color, background)
```
Delete a label:
```lua
TriggerEvent("3DMap:DelMark", name)
```
Move a label:
```lua
TriggerEvent("3DMap:SetMark", name, x, y, z)
```