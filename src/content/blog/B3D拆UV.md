---
title: '拆UV'
description: 'blender 拆UV'
pubDate: '2026-11-27'
outline: 'B3DModel'
tags:
  - blender
  - B3DModel
  - 拆UV
  - 步驟教學
---


> Blender多數功能名稱與maya不同，但功能除了按鍵操作以外。<br>
> 為了更好理解功能，標題會以maya功能名稱呈現。


# 用途
- 拆成平面
- 防止貼圖變形與拉伸
- 方便進其他軟體加工與套用材質

> 除了使用Vertex Paint（頂點繪製） 以外，都需要拆UV。<br>無論是直接在blender描繪，還是匯出至其他軟體繪制貼圖。


# 注意事項（歸零）
拆UV前，需注意是否已將模型apply scale（歸零縮放）。<br>避免UV拆開後與模型大小不一致。

1. `Object Mode` 
2. `Ctrl` + `A` 全選模型
3. `Object` > `apply` > `all transforms`（或只選擇`scale`)


# 自動拆UV
1. 選擇`UV Editing`工作區
2. 在`編輯模式` 全選物件
3. `UV` > `smart UV Project` 智慧拆UV
4. `Island margin` 0.05（條UV之間的距離）


# 手動拆UV
1. 選擇`UV Editing`工作區
2. 右側3D視圖選擇`編輯模式` 
3. 使用`邊線選取模式` 按2 （鍵盤上方數字）


## 投影UV (Camera-Based)
1. `A` 全選模型
2. `UV` > `Project from View`

> 左側的UV 編輯器，會顯示模型UV。


## 切線 (Cut)
1. 選取邊線
2. `右鍵`選 `Mark Seam`（標記縫合邊）（或按 `Ctrl` + `E` > `Mark Seam`）

> 選好的線會變成紅色。


## 合線 (Sew)
1. 選取線條
2. `右鍵`選 `Clear Seam`（清除縫合邊）

> 合併後的紅線會消失。


## 展開UV (Unflod)
1. 按 `A` 全選模型
2. 按 `U` > 選擇最上面的 `Unwrap`（展開）

> `Edit Mode` > 上方`UV` 選單 > `Unwrap`


## 自動排UV（Layout)
1. 左側 `UV 編輯器`
2. `A` 全選所有 UV 塊
3. `UV` > `Pack Islands`


## 檢查（顯示方格）
1. `Shading`工作區
2. `New` 新增材質球
3. 在節點區 `Shift` + `A` > `Checker Texture（棋盤格紋理）`
4. 將 `Checker Texture` 節點 的 Color（顏色） 連接到 `Principled BSDF` 節點 的 Base Color（基礎色）

> 可用`tab`打開搜尋欄，輸入節點名稱並使用


# 匯出UV
1. `UV Editing` 工作區的左側 `UV編輯器` 
2. 使用`編輯模式`全選 UV（按 A）
3. 點擊上方選單的 `UV` > `Export UV Layout`
4. 在匯出設定中調整尺寸（如 1024x1024、2048x2048 或 4096x4096）與線條透明度 1（建議調高一點方便看清邊界）
5. 存成 PNG 格式


# 匯入貼圖
1. 選取模型
2. 切換到 `Shading` 工作區
3. `Shift` + `A`（新增功能）> `Texture`（紋理） > `Image Texture`（影像紋理）節點
4.  點擊節點上的 `Open`（開啟）> 選取貼圖
5. 將 `Image Texture` 節點的 Color 連接到 Principled BSDF 的 Base Color

> 若修改了 PS 或 Krita 的貼圖並存檔，可在 Blender 影像節點或 UV/影像編輯器中按 `Image` > `Reload` 更新畫面



***

# 參考資料
* [Blneder5.3_UV](https://docs.blender.org/manual/zh-hans/latest/modeling/meshes/uv/index.html)
