# DYNAVAL
This mod lets you use blocks in different states more conveniently!

---

## ⚠ Usage Requirements
- Game Mode: Creative Mode  
- Required Commands: `setblock`, `fill`, `sphere(fawe)`, `pos12+set`  
- Additional Notes: Use Minecraft Java Edition + Server must have FAWE installed + You need administrator permissions!

---

## ⚙ How to Use

### Key Bind
- Hotkey: "Get Target Block" (customizable in settings)  
- Tip: Sneak + Use "Get Target Block" to get the block with its state as an item!  

### Preview
- Bind Key Screenshot: [https://github.com/Bais-dynavla/ImagePublic/blob/main/bindkey.png](https://github.com/Bais-dynavla/ImagePublic/blob/main/bindkey.png)  
- Demo GIF: [https://github.com/Bais-dynavla/ImagePublic/blob/main/preview.gif](https://github.com/Bais-dynavla/ImagePublic/blob/main/preview.gif)  

### Commands
- Change hand item state: `/dynaval topBottom` or `/dynaval rotate`  

---

## User Manual

### Hotkeys
| Hotkey          | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| GetBlockItem    | Get crosshair item (Sneak = Get item with blockstate)                       |
| OpenConfigGui   | Open mod configuration menu                                                 |
| QueryBlockState | Query hand item (Sneak = Query crosshair block's state)                     |
| Replace         | Replace crosshair block directly                                             |

### Dynamic Parameters
| Parameter       | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| [TX][TY][TZ]    | Crosshair position (Example: `//pos1 [TX],[TY],[TZ]`)                       |
| [FX][FY][FZ]    | Your feet position (Example: `//pos1 [FX],[FY],[FZ]`)                       |
| [TID][TI][TD]   | Crosshair block ID (Example: `//rep [TID] hands`)                           |
| hands           | Custom name of the item in your hand (Example: `//rep hands [TID]`)         |
| [S1-9]          | Custom name of hotbar slot items (Example: `//rep [TID] [S1]`)              |

### Configuration (Bind "Open Config Gui" to access)
| Setting                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| ItemViewConfig           | Enable larger item rendering?                                               |
| TargetModel              | Draw outline of the crosshair block?                                        |
| SetModel                 | Block placement mode (auto/fill/sphere/setblock/pos12+set)                  |
| CommandBreak             | Break blocks via commands                                                   |
| ReplaceBlock             | Always replace crosshair block                                              |
| InvertGetItem            | Invert "Get Block Item" hotkey behavior                                     |
| BanOpenBlockGui          | Disable opening GUIs of blocks with interfaces (e.g., chests)                |
| AllowOpenDoorTypeGui     | Allow opening doors/trapdoors (GUI-compatible door-type blocks)              |
| Target_Max_Scan_Distance | Maximum distance for block detection (default: no limit)                    |
| RemotePlacement          | Place special blocks from a distance (not for regular items)                 |
| AlwaysRenderLightBarrier | Always render light blocks and barrier blocks (visible in-game)             |

---

For more details, check the Wiki! Report any bugs you find.  
If you enjoy this mod, support me on Patreon to get access to beta versions! Thank you!