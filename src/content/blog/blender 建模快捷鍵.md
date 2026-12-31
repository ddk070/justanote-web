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


以 `Blender 5.x` 預設快捷鍵（Default Keymap）為基準<br>
- `F3` → 開啟搜尋後輸入功能名稱<br>
- `Numpad` 指數字鍵盤；一般數字列按鍵與數字鍵盤按鍵不同<br>
- 部分快捷鍵會依目前模式、選取內容或 Keymap 設定而改變

***

> # 物件模式（Object Mode）

# 新增、複製與刪除
**新增物件（Add Object）：** `Shift` + `A`<br>
**複製物件（Duplicate）：** `Shift` + `D`<br>
**連結複製物件（Duplicate Linked）：** `Alt` + `D`<br>
**刪除物件（Delete）：** `X` 或 `Delete`<br>
**重新命名物件（Rename）：** `F2`<br>
**合併物件（Join）：** `Ctrl` + `J`<br>
**移動物件至集合（Move to Collection）：** `M`<br>
**套用物件變換（Apply Transform）：** `Ctrl` + `A`<br>

# 物件顯示
**隱藏選取物件（Hide）：** `H`<br>
**隱藏未選取物件（Hide Unselected）：** `Shift` + `H`<br>
**顯示所有隱藏物件（Reveal）：** `Alt` + `H`<br>

# 切換模式
**切換物件／編輯模式（Toggle Edit Mode）：** `Tab`<br>
**切換線框顯示（Wireframe）：** `Shift` + `Z`<br>
**開啟著色模式選單（Viewport Shading）：** `Z`<br>
**切換區域最大化（Maximize Area）：** `Ctrl` + `Space`<br>


# 選轉移動縮放

## 滑鼠操控
**開啟工具列：** `Shift`+`Space`<br>
**移動（Move）：** `G`<br>
**旋轉（Rotate）：** `R`（連按兩下 `R`可進入自由軌跡球旋轉）<br>
**縮放（Scale）：** `S`<br>
**細微調整：** 按住`Shift`<br>
**細微調整：** 按住`Shift`<br>

**吸附在軸線上調整：** 壓住`G`/`R`/`S`+ 壓住`中鍵`+ 滑鼠拖移 <br>


> **確認：** `左鍵`<br>
> **取消：** `右鍵`<br>

> **排除軸向：** `Shift` + `X` / `Y` / `Z`<br>


## 鍵盤操控
**移動（Move）：** `G`+ `軸向`+`數字`+`Enter`<br>
**旋轉（Rotate）：** `R`+ `軸向`+`數字`+`Enter`<br>
**縮放（Scale）：** `S`+ `軸向`+`數字`+`Enter`<br>

> **軸向：** `X`,`Y`,`Z`（軸向連續按兩次，將切換到物件自身座標）<br>
> **數字：** 移動多少公尺（可用刪除鍵刪除數字，重新輸入）<br>
> **數字切換負方向：**  `-`

> # 編輯模式（Edit Mode）

# 頂點、邊、面選取
**頂點選取（Vertex Select）：** `1`<br>
**邊選取（Edge Select）：** `2`<br>
**面選取（Face Select）：** `3`<br>
**多重選取模式：** `Shift` + `1` / `2` / `3`<br>
**選取全部（Select All）：** `A`<br>
**取消全部選取（Deselect All）：** `Alt` + `A`<br>
**反向選取（Invert Selection）：** `Ctrl` + `I`<br>
**擴大選取範圍（Select More）：** `Ctrl` + `Numpad +`<br>
**縮小選取範圍（Select Less）：** `Ctrl` + `Numpad -`<br>
**選取滑鼠位置的相連元素（Select Linked Pick）：** `L`<br>
**選取與目前選取相連的所有元素（Select Linked）：** `Ctrl` + `L`<br>
**選取邊環（Edge Loop）：** `Alt` + `滑鼠左鍵`<br>
**加選邊環：** `Shift` + `Alt` + `滑鼠左鍵`<br>
**滑動頂點／邊（Vertex / Edge Slide）：** `G` + `G`<br>
**選取並排邊（Edge Ring）：** `Ctrl` + `Alt` + `滑鼠左鍵`<br>
**選取最短路徑（Shortest Path）：** `Ctrl` + `滑鼠左鍵`<br>
**選取相似元素（Select Similar）：** `Shift` + `G`<br>
**選取邊界（Select Boundary Loop）：** `F3` → Select Boundary Loop<br>

# 模型變形

## Extrude / Inset / Bevel
**擠出（Extrude）：** `E`<br>
**沿法線擠出（Extrude Along Normals）：** `Alt` + `E` → Extrude Faces Along Normals<br>
**擠出個別面（Extrude Individual Faces）：** `Alt` + `E` → Extrude Individual Faces<br>
**內插面（Inset Faces）：** `I`<br>
**倒角（Bevel）：** `Ctrl` + `B`<br>
**頂點倒角（Vertex Bevel）：** `Ctrl` + `Shift` + `B`<br>

## Loop Cut / Subdivide
**環形切割（Loop Cut）：** `Ctrl` + `R`<br>
**增加環形切線（Loop Cut）：** `Ctrl`+ `R`+`滾輪`<br>
**細分（Subdivide）：** `F3` → Subdivide<br>
**取消細分（Un-Subdivide）：** `F3` → Un-Subdivide<br>
**刀具切割（Knife）：** `K`<br>
**確認刀具切割：** `Space` 或 `Enter`<br>
**取消刀具切割：** `Esc`<br>
**二分切割（Bisect）：** `F3` → Bisect<br>

> 環形切割（Loop Cut）滾輪要在按左鍵前滾動，數量才會增加。


## 合併、分離與連接
**合併頂點（Merge）：** `M`<br>
**依距離合併（Merge by Distance）：** `M` → By Distance<br>
**建立邊／面（Make Edge/Face）：** `F`<br>
**連接頂點路徑（Connect Vertex Path）：** `J`<br>
**溶解幾何元素（Dissolve）：** `Ctrl` + `X`<br>
**拆分選取幾何（Split）：** `Y`<br>
**撕裂幾何（Rip）：** `V`<br>
**撕裂並填充（Rip Fill）：** `Alt` + `V`<br>

**分離選取幾何成新物件（Separate Selection）：** `P` → Selection<br>
**分離未連接幾何（Separate by Loose Parts）：** `P` → By Loose Parts<br>
**依材質分離（Separate by Material）：** `P` → By Material<br>

**法線選單（Normals Menu）：** `Alt` + `N`<br>
**翻轉法線（Flip Normals）：** `Alt` + `N` → Flip<br>
**重新計算外側法線（Recalculate Outside）：** `Shift` + `N`

## 其他幾何操作
**沿法線縮放（Shrink/Fatten）：** `Alt` + `S`<br>
**球形化（To Sphere）：** `Shift` + `Alt` + `S`<br>


## 鏡像
**鏡像（Mirror）：** `Ctrl` + `M`<br>
**沿 X 軸鏡像：** `Ctrl` + `M` → `X`<br>
**沿 Y 軸鏡像：** `Ctrl` + `M` → `Y`<br>
**沿 Z 軸鏡像：** `Ctrl` + `M` → `Z`<br>


# 修改器與建模輔助（Modifiers）

## 修改器（物件模式）
**新增細分曲面修改器（Subdivision Surface）等級 1：** `Ctrl` + `1`<br>
**新增細分曲面修改器（Subdivision Surface）等級 2：** `Ctrl` + `2`<br>
**新增細分曲面修改器（Subdivision Surface）等級 3：** `Ctrl` + `3`<br>
**新增細分曲面修改器（Subdivision Surface）等級 4：** `Ctrl` + `4`<br>
**新增細分曲面修改器（Subdivision Surface）等級 5：** `Ctrl` + `5`<br>
**套用修改器（Apply Modifier）：** 滑鼠移至修改器面板上 → `Ctrl` + `A`<br>

> 對應MAYA Smooth ，按鍵 1 2 3

## 輔助開關
**切換比例編輯（Proportional Editing）：** `O`<br>
**切換比例編輯衰減類型：** `Shift` + `O`<br>
**切換吸附功能（Snapping）：** `Shift` + `Tab`<br>

> 可搭配[基礎快捷鍵](/blog/blender基礎快捷鍵/)使用

# 官方文件

- [Blender Manual：Default Keymap](https://docs.blender.org/manual/en/latest/interface/keymap/blender_default.html)
- [Blender Manual：Mesh Editing](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/index.html)
- [Blender Manual：Mesh Selection](https://docs.blender.org/manual/en/latest/modeling/meshes/selecting/index.html)
- [Blender Manual：Keymap Preferences](https://docs.blender.org/manual/en/latest/editors/preferences/keymap.html)
