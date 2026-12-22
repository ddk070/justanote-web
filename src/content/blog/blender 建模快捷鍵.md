---
title: 'blender 建模快捷鍵'
description: 'blender 建模快捷鍵'
pubDate: '2026-12-21'
outline: 'B3DModel'
tags:
      - blender
      - Model
      - 快捷鍵
---

以 Blender 5.x 預設快捷鍵（Default Keymap）為基準。依操作情境分類，方便查找。

> **格式說明**
> - `F3` → 功能名稱表示開啟搜尋後輸入功能名稱，該功能沒有獨立預設快捷鍵。<br>
> - `Numpad` 指數字鍵盤；一般數字列按鍵與數字鍵盤按鍵不同。<br>
> - 部分快捷鍵會依目前模式、選取內容或 Keymap 設定而改變。

# 物件操作（Object Mode）

## 新增、複製與刪除
**新增物件（Add Object）：** `Shift` + `A`<br>
**複製物件（Duplicate）：** `Shift` + `D`<br>
**連結複製物件（Duplicate Linked）：** `Alt` + `D`<br>
**刪除物件（Delete）：** `X` 或 `Delete`<br>
**重新命名物件（Rename）：** `F2`<br>
**合併物件（Join）：** `Ctrl` + `J`<br>
**移動物件至集合（Move to Collection）：** `M`<br>
**套用變換（Apply Transform）：** `Ctrl` + `A`<br>

## 移動、旋轉、縮放
**移動（Move）：** `G`<br>
**旋轉（Rotate）：** `R`<br>
**縮放（Scale）：** `S`<br>
**沿 X 軸移動：** `G` + `X`<br>
**沿 Y 軸移動：** `G` + `Y`<br>
**沿 Z 軸移動：** `G` + `Z`<br>
**沿 X 軸旋轉：** `R` + `X`<br>
**沿 Y 軸旋轉：** `R` + `Y`<br>
**沿 Z 軸旋轉：** `R` + `Z`<br>
**沿 X 軸縮放：** `S` + `X`<br>
**沿 Y 軸縮放：** `S` + `Y`<br>
**沿 Z 軸縮放：** `S` + `Z`<br>
**確認目前變換：** `Enter`<br>
**取消目前變換：** `Esc`<br>

## 物件顯示與管理
**隱藏選取物件（Hide）：** `H`<br>
**隱藏未選取物件（Hide Unselected）：** `Shift` + `H`<br>
**顯示所有隱藏物件（Reveal）：** `Alt` + `H`<br>
**切換編輯模式（Edit Mode）：** `Tab`<br>
**切換線框顯示（Wireframe）：** `Shift` + `Z`<br>
**開啟著色模式選單（Viewport Shading）：** `Z`<br>
**切換區域最大化（Maximize Area）：** `Ctrl` + `Space`<br>

# 編輯模式基本操作（Edit Mode）

## 頂點、邊、面選取模式
**頂點選取（Vertex Select）：** `1`<br>
**邊選取（Edge Select）：** `2`<br>
**面選取（Face Select）：** `3`<br>
**多重選取模式：** `Shift` + `1` / `2` / `3`<br>
**選取全部（Select All）：** `A`<br>
**取消全部選取（Deselect All）：** `Alt` + `A`<br>
**反向選取（Invert Selection）：** `Ctrl` + `I`<br>
**選取更多（Select More）：** `Ctrl` + `Numpad +`<br>
**減少選取（Select Less）：** `Ctrl` + `Numpad -`<br>
**選取連接的幾何元素（Select Linked）：** `L`<br>
**選取所有連接幾何元素（Select Linked All）：** `Ctrl` + `L`<br>

## 幾何元素選取
**選取邊環（Edge Loop）：** `Alt` + `滑鼠左鍵`<br>
**新增邊環選取：** `Shift` + `Alt` + `滑鼠左鍵`<br>
**選取邊環組（Edge Ring）：** `Ctrl` + `Alt` + `滑鼠左鍵`<br>
**選取最短路徑（Shortest Path）：** `Ctrl` + `滑鼠左鍵`<br>
**選取相似元素（Select Similar）：** `Shift` + `G`<br>
**依滑鼠位置選取相連元素：** `Ctrl` + `L`<br>
**選取邊界（Select Boundary Loop）：** `F3` → Select Boundary Loop<br>

# 幾何編輯（Mesh Editing）

## Extrude / Inset / Bevel
**擠出（Extrude）：** `E`<br>
**沿法線擠出（Extrude Along Normals）：** `Alt` + `E` → Extrude Faces Along Normals<br>
**內插面（Inset Faces）：** `I`<br>
**倒角（Bevel）：** `Ctrl` + `B`<br>
**頂點倒角（Vertex Bevel）：** `Ctrl` + `Shift` + `B`<br>
**擠出個別面（Extrude Individual Faces）：** `Alt` + `E` → Extrude Individual Faces<br>

## Loop Cut / Subdivide
**環形切割（Loop Cut）：** `Ctrl` + `R`<br>
**細分（Subdivide）：** `F3` → Subdivide<br>
**取消細分（Un-Subdivide）：** `F3` → Un-Subdivide<br>
**刀具切割（Knife）：** `K`<br>
**確認刀具切割：** `Space` 或 `Enter`<br>
**取消刀具切割：** `Esc`<br>
**二分切割（Bisect）：** `F3` → Bisect<br>

## 合併、分離與連接
**合併頂點（Merge）：** `M`
**依距離合併（Merge by Distance）：** `M` → By Distance<br>
**填充面（Make Edge/Face）：** `F`<br>
**連接頂點（Connect Vertex Path）：** `J`<br>
**溶解幾何元素（Dissolve）：** `Ctrl` + `X`<br>
**分離選取幾何（Split）：** `Y`<br>
**撕裂幾何（Rip）：** `V`<br>
**撕裂並填充（Rip Fill）：** `Alt` + `V`<br>
**刪除幾何（Delete）：** `X` 或 `Delete`<br>
**翻轉法線（Flip Normals）：** `Alt` + `N` → Flip<br>
**重新計算法線（Recalculate Outside）：** `Shift` + `N`<br>
**法線選單（Normals Menu）：** `Alt` + `N`

## 其他幾何操作
**滑動頂點／邊（Vertex / Edge Slide）：** `G` + `G`<br>
**沿法線移動（Shrink/Fatten）：** `Alt` + `S`<br>
**球形化（To Sphere）：** `Shift` + `Alt` + `S`<br>
**平滑頂點（Smooth Vertices）：** `F3` → Smooth Vertices<br>
**隨機化頂點（Randomize）：** `F3` → Randomize<br>
**旋轉擠出（Spin）：** `F3` → Spin<br>
**鏡像幾何（Mirror）：** `Ctrl` + `M`<br>
**切換比例編輯（Proportional Editing）：** `O`<br>
**切換比例編輯衰減類型：** `Shift` + `O`<br>
**切換吸附（Snap）：** `Shift` + `Tab`<br>

# 物件與幾何的複製、鏡像
**複製物件／幾何（Duplicate）：** `Shift` + `D`<br>
**連結複製物件（Duplicate Linked）：** `Alt` + `D`<br>
**鏡像（Mirror）：** `Ctrl` + `M`<br>
**沿 X 軸鏡像：** `Ctrl` + `M` → `X`<br>
**沿 Y 軸鏡像：** `Ctrl` + `M` → `Y`<br>
**沿 Z 軸鏡像：** `Ctrl` + `M` → `Z`<br>
**分離選取幾何成新物件（Separate Selection）：** `P` → Selection<br>
**分離未連接幾何（Separate by Loose Parts）：** `P` → By Loose Parts<br>
**依材質分離（Separate by Material）：** `P` → By Material<br>

# 視角控制（Viewport Navigation）

## 基本視角
**前視圖（Front View）：** `Numpad 1`<br>
**後視圖（Back View）：** `Ctrl` + `Numpad 1`<br>
**右視圖（Right View）：** `Numpad 3`<br>
**左視圖（Left View）：** `Ctrl` + `Numpad 3`<br>
**頂視圖（Top View）：** `Numpad 7`<br>
**底視圖（Bottom View）：** `Ctrl` + `Numpad 7`<br>
**透視／正交切換（Perspective / Orthographic）：** `Numpad 5`<br>
**攝影機視角（Camera View）：** `Numpad 0`<br>
**旋轉視角（Orbit View）：** `Numpad 2` / `4` / `6` / `8`<br>
**旋轉視角（Orbit View）：** `滑鼠中鍵` 拖曳<br>
**平移視角（Pan View）：** `Shift` + `滑鼠中鍵` 拖曳<br>
**縮放視角（Zoom View）：** `Ctrl` + `滑鼠中鍵` 拖曳<br>
**縮放視角（Zoom View）：** `Numpad +` / `Numpad -`<br>
**聚焦選取物件（Frame Selected）：** `Numpad .`<br>
**聚焦所有物件（Frame All）：** `Home`<br>
**切換視角導航選單（View Navigation Pie）：** `` ` ``<br>

## 顯示模式
**線框模式（Wireframe）：** `Shift` + `Z`<br>
**開啟著色模式選單：** `Z`<br>
**實體模式（Solid）：** `Z` → `S`<br>
**材質預覽（Material Preview）：** `Z` → `M`<br>
**渲染預覽（Rendered）：** `Z` → `R`<br>
**切換 X-Ray：** `Alt` + `Z`<br>
**切換工具列（Toolbar）：** `T`<br>
**切換側邊欄（Sidebar）：** `N`<br>

# 修改器與建模輔助（Modifiers）

## 修改器
**新增細分曲面修改器（Subdivision Surface）等級 1：** `Ctrl` + `1`<br>
**新增細分曲面修改器（Subdivision Surface）等級 2：** `Ctrl` + `2`<br>
**新增細分曲面修改器（Subdivision Surface）等級 3：** `Ctrl` + `3`<br>
**新增細分曲面修改器（Subdivision Surface）等級 4：** `Ctrl` + `4`<br>
**新增細分曲面修改器（Subdivision Surface）等級 5：** `Ctrl` + `5`<br>
**套用修改器（Apply Modifier）：** `F3` → Apply Modifier<br>
**套用物件變換（Apply Transform）：** `Ctrl` + `A`<br>

## 輔助開關
**切換比例編輯（Proportional Editing）：** `O`<br>
**切換吸附功能（Snapping）：** `Shift` + `Tab`<br>

# 常用輔助操作（General Modeling）

## 編輯歷史與檔案
**復原（Undo）：** `Ctrl` + `Z`<br>
**重做（Redo）：** `Ctrl` + `Shift` + `Z`<br>
**搜尋功能（Search Menu）：** `F3`<br>
**調整上一次操作（Adjust Last Operation）：** `F9`<br>
**儲存檔案（Save）：** `Ctrl` + `S`<br>

## 選取、顯示與面板
**全選（Select All）：** `A`<br>
**取消選取（Deselect All）：** `Alt` + `A`<br>
**隱藏選取物件（Hide）：** `H`<br>
**顯示隱藏物件（Reveal）：** `Alt` + `H`<br>
**切換工具列（Toolbar）：** `T`<br>
**切換側邊欄（Sidebar）：** `N`<br>
**開啟吸附選單（Snap Pie）：** `Shift` + `S`<br>

# 容易混淆的快捷鍵

| 快捷鍵 | 功能 | 差異 |
|---|---|---|
| `E` | Extrude | 擠出幾何 |
| `I` | Inset | 在面內建立內縮邊界 |
| `Ctrl` + `B` | Bevel | 倒角 |
| `Ctrl` + `R` | Loop Cut | 增加環形切割 |
| `K` | Knife | 自由切割 |
| `F` | Fill | 建立面 |
| `J` | Connect | 連接頂點 |
| `M` | Merge | 合併幾何 |
| `Y` | Split | 分離幾何 |
| `V` | Rip | 撕裂幾何 |
| `G` + `G` | Slide | 沿既有幾何滑動 |
| `Alt` + `S` | Shrink/Fatten | 沿法線調整位置 |

# 使用注意事項

1. **數字鍵盤與一般數字鍵不同**：`Numpad 1` 和鍵盤上方的 `1` 是不同操作。
2. **F3 是搜尋功能**：例如 `F3` → Subdivide，代表開啟搜尋後輸入 Subdivide；這類功能沒有獨立預設快捷鍵。
3. **部分功能有上下文限制**：例如 `E` 在 Edit Mode 中用於擠出幾何。
4. **快捷鍵可能因 Keymap 設定而不同**：本清單以 Blender 預設 Keymap 為整理基準。
5. **部分操作需要搭配滑鼠**：例如邊環選取與視角平移。

# 官方文件

- [Blender Manual：Default Keymap](https://docs.blender.org/manual/en/latest/interface/keymap/blender_default.html)
- [Blender Manual：Mesh Editing](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/index.html)
- [Blender Manual：Mesh Selection](https://docs.blender.org/manual/en/latest/modeling/meshes/selecting/index.html)
- [Blender Manual：Keymap Preferences](https://docs.blender.org/manual/en/latest/editors/preferences/keymap.html)
