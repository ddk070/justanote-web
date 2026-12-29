---
title: 'blender基礎快捷鍵'
description: 'blender基礎快捷鍵'
pubDate: '2026-12-21'
outline: 'B3D基礎'
tags:
      - blender
      - 基礎 
      - 快捷鍵
---


以 Blender 預設 Keymap 為基準，整理日常操作最常用的基礎快捷鍵。快捷鍵會依目前滑鼠所在的編輯器、操作模式與 Keymap 設定而有所不同。

> **格式說明**
> - `+` 表示同時按住組合鍵，例如 `Ctrl` + `S`。
> - `→` 表示依序操作，例如先按 `Z`，再按 `S`。
> - `Numpad` 代表數字鍵盤；不是鍵盤上方的一般數字鍵。
> - 本文件以基礎操作為主，不包含完整的建模工具清單。

# 檔案操作（File）

## 檔案管理

**新增檔案（New）：** `Ctrl` + `N`<br>

**開啟檔案（Open）：** `Ctrl` + `O`<br>

**儲存檔案（Save）：** `Ctrl` + `S`<br>

**另存新檔（Save As）：** `Shift` + `Ctrl` + `S`<br>

**開啟最近使用檔案選單（Open Recent）：** `F4` → File<br>

**退出 Blender（Quit）：** `Ctrl` + `Q`<br>

## 復原與重做

**還原上一步（Undo）：** `Ctrl` + `Z`<br>

**重做（Redo）：** `Shift` + `Ctrl` + `Z`<br>

# 通用介面操作（Interface）

## 面板與版面

**切換工具列（Toolbar）：** `T`<br>

**切換側邊欄（Sidebar）：** `N`<br>

**最大化／還原目前編輯區域（Maximize Area）：** `Ctrl` + `Space`<br>

**切換全螢幕區域（Fullscreen Area）：** `Ctrl` + `Alt` + `Space`<br>

**切換工作區（Workspace）：** `Ctrl` + `PageUp` / `PageDown`<br>

**切換編輯器類型：** `Shift` + `F4` 至 `Shift` + `F12`（依對應編輯器而定）<br>

## 指令與確認

**搜尋指令（Search）：** `F3`<br>

**調整上一次操作（Adjust Last Operation）：** `F9`<br>

**關閉彈出視窗或取消操作：** `Esc`<br>

**確認操作：** `Enter`<br>

# 選取操作（Selection）

## 基本選取

**全選（Select All）：** `A`<br>

**取消全選（Deselect All）：** `Alt` + `A`<br>

**反向選取（Invert Selection）：** `Ctrl` + `I`<br>

## 選取工具

**框選（Box Select）：** `B`<br>

**圓形選取（Circle Select）：** `C`<br>

**套索選取（Lasso Select）：** `Ctrl` + `滑鼠右鍵` 拖曳（依工具與 Keymap 而定）<br>

## 進階與範圍選取

**選取連接元素（Select Linked）：** `L`（Edit Mode，滑鼠指向幾何元素）<br>

**選取相似元素（Select Similar）：** `Shift` + `G`（Edit Mode）<br>

**選取更多（Select More）：** `Ctrl` + `Numpad +`（Edit Mode）<br>

**減少選取（Select Less）：** `Ctrl` + `Numpad -`（Edit Mode）<br>

## 顯示與隱藏

**隱藏選取物件／元素（Hide）：** `H`<br>

**顯示所有隱藏物件／元素（Reveal）：** `Alt` + `H`<br>

# 模式切換（Modes）

## 主模式切換

**切換物件模式與編輯模式（Object / Edit Mode）：** `Tab`<br>

**切換雕刻模式（Sculpt Mode）：** `Ctrl` + `Tab` → Sculpt（模式選單）<br>

**切換物件模式（Object Mode）：** `Ctrl` + `Tab` → Object（模式選單）<br>

**開啟模式選單（Mode Pie）：** `Ctrl` + `Tab`<br>

## 網格元素模式

**頂點選取模式（Vertex Select）：** `1`（Edit Mode）<br>

**邊選取模式（Edge Select）：** `2`（Edit Mode）<br>

**面選取模式（Face Select）：** `3`（Edit Mode）<br>

**切換多種網格選取模式：** `Shift` + `1` / `2` / `3`（Edit Mode）<br>

# 物件變換（Transform）

## 基礎變換

**移動（Move）：** `G`<br>

**旋轉（Rotate）：** `R`<br>

**縮放（Scale）：** `S`<br>

**確認變換：** `Enter`<br>

**取消變換：** `Esc`<br>

## 軸向限制變換

**沿 X 軸移動：** `G` + `X`+ `6`+ `enter` (X移動6)<br>

**沿 Y 軸移動：** `G` + `Y`<br>

**沿 Z 軸移動：** `G` + `Z`<br>

**沿 X 軸旋轉：** `R` + `X`<br>

**沿 Y 軸旋轉：** `R` + `Y`<br>

**沿 Z 軸旋轉：** `R` + `Z`<br>

**沿 X 軸縮放：** `S` + `X`<br>

**沿 Y 軸縮放：** `S` + `Y`<br>

**沿 Z 軸縮放：** `S` + `Z`<br>

> XYZ軸向按兩次：物件軸向<br>
> XYZ後面接數字：移動多少

## 複製、刪除與整理

**複製（Duplicate）：** `Shift` + `D`<br>

**連結複製（Duplicate Linked）：** `Alt` + `D`<br>

**刪除（Delete）：** `X` 或 `Delete`<br>

**重新命名（Rename）：** `F2`<br>

**套用變換（Apply Transform）：** `Ctrl` + `A`<br>

**鏡像（Mirror）：** `Ctrl` + `M`<br>

# 3D 視角控制（Viewport Navigation）

## 視窗操作

**旋轉視角（Orbit View）：** `Numpad 2` / `4` / `6` / `8`<br>

**旋轉視角（Orbit View）：** `滑鼠中鍵` 拖曳<br>

**平移視角（Pan View）：** `Shift` + `滑鼠中鍵` 拖曳<br>

**縮放視角（Zoom View）：** `Ctrl` + `滑鼠中鍵` 拖曳<br>

**縮放視角（Zoom View）：** `Numpad +` / `Numpad -`<br>

## 視角切換

**前視圖（Front View）：** `Numpad 1`<br>

**後視圖（Back View）：** `Ctrl` + `Numpad 1`<br>

**右視圖（Right View）：** `Numpad 3`<br>

**左視圖（Left View）：** `Ctrl` + `Numpad 3`<br>

**頂視圖（Top View）：** `Numpad 7`<br>

**底視圖（Bottom View）：** `Ctrl` + `Numpad 7`<br>

**透視／正交切換（Perspective / Orthographic）：** `Numpad 5`<br>

**攝影機視角（Camera View）：** `Numpad 0`<br>

## 獨立選取

**聚焦選取物件（Frame Selected）：** `Numpad .`<br>

**聚焦所有物件（Frame All）：** `Home`<br>

**開啟視角導航選單（View Navigation Pie）：** `` ` ``<br>

# 物件新增與管理（Object Management）

## 建立與結構

**新增物件選單（Add）：** `Shift` + `A`<br>

**移動物件至集合（Move to Collection）：** `M`<br>

**合併選取物件（Join）：** `Ctrl` + `J`<br>
**分離幾何（Separate）：** `P`（Edit Mode）<br>

## 顯示與隱藏

**隱藏選取物件（Hide）：** `H`<br>

**隱藏未選取物件（Hide Unselected）：** `Shift` + `H`<br>

**顯示隱藏物件（Reveal）：** `Alt` + `H`<br>

## 著色與檢視

**切換線框顯示（Wireframe）：** `Shift` + `Z`<br>

**開啟視窗著色模式選單（Viewport Shading）：** `Z`<br>

**實體顯示（Solid）：** `Z` → `S`<br>

**材質預覽（Material Preview）：** `Z` → `M`<br>

**渲染預覽（Rendered）：** `Z` → `R`<br>

**切換 X-Ray：** `Alt` + `Z`<br>

# 常用編輯模式操作（Edit Mode Basics）

## 建構與切割

**擠出（Extrude）：** `E`<br>

**內插面（Inset Faces）：** `I`<br>

**倒角（Bevel）：** `Ctrl` + `B`<br>

**環形切割（Loop Cut）：** `Ctrl` + `R`<br>

**填充面（Make Edge/Face）：** `F`<br>

## 合併與微調

**合併（Merge）：** `M`<br>

**滑動頂點／邊（Vertex / Edge Slide）：** `G` + `G`<br>

**沿法線調整位置（Shrink/Fatten）：** `Alt` + `S`<br>

## 輔助編輯

**切換比例編輯（Proportional Editing）：** `O`<br>

**切換比例編輯衰減類型：** `Shift` + `O`<br>

**切換吸附（Snap）：** `Shift` + `Tab`<br>

# 顯示與輔助操作（Display & Utilities）

## 檢視模式

**切換線框模式（Wireframe）：** `Shift` + `Z`<br>

**切換 X-Ray：** `Alt` + `Z`<br>

## 面板與工具

**切換工具列（Toolbar）：** `T`<br>

**切換側邊欄（Sidebar）：** `N`<br>

## 吸附與比例

**開啟吸附選單（Snap Pie）：** `Shift` + `S`<br>

**切換比例編輯（Proportional Editing）：** `O`<br>

**切換吸附（Snapping）：** `Shift` + `Tab`<br>

# 使用提醒

1. **先確認滑鼠所在區域**：Blender 的快捷鍵通常會依滑鼠所在的編輯器而變化。
2. **注意操作模式**：例如 `E` 在 Edit Mode 中常用於擠出網格；在其他模式可能有不同用途。
3. **數字鍵盤與一般數字列不同**：視角快捷鍵通常使用 `Numpad`。
4. **F3 搜尋是很重要的替代方式**：找不到快捷鍵時，可以先按 `F3` 搜尋功能名稱。
5. **以實際 Keymap 為準**：若快捷鍵無效，請到 Preferences → Keymap 檢查目前設定。

# 官方文件

- [Blender Manual：Default Keymap](https://docs.blender.org/manual/en/latest/interface/keymap/blender_default.html)
- [Blender Manual：Keymap Preferences](https://docs.blender.org/manual/en/latest/editors/preferences/keymap.html)
- [Blender Manual：3D Viewport](https://docs.blender.org/manual/en/latest/editors/3dview/index.html)
