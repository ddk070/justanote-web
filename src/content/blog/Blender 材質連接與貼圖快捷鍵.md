---
title: 'Blender 材質連接快捷鍵'
description: 'Blender 材質連接快捷鍵'
pubDate: '2026-12-21'
outline: 'B3DModel'
tags:
      - blender
      - Model
      - 快捷鍵
---

> 用於Shader Editor（著色器編輯器）、UV Editor / 3D Viewport) 使用

# 基礎節點 (Node) 操作

## 建立與複製
**新增節點 (Add Node)：** `Shift` + `A`<br>
**複製選取的節點：** `Shift` + `D`<br>
**複製並保持輸入連線：** `Ctrl` + `Shift` + `D`<br>
**搜尋節點：** `F3`<br>

## 變換與刪除
**移動選取的節點：** `G`<br>
**刪除選取的節點：** `X`<br>
**刪除節點但保留連線 (Delete with Reconnect)：** `Ctrl` + `X`<br>
**停用/啟用節點 (Mute)：** `M`<br>
**收合/展開節點：** `H`<br>

## 群組與框架
**建立節點群組 (Make Group)：** `Ctrl` + `G`<br>
**取消節點群組 (Ungroup)：** `Ctrl` + `Alt` + `G`<br>
**進入/退出節點群組編輯：** `Tab`<br>
**將節點加入框架 (Join in New Frame)：** `Ctrl` + `J`<br>

# 節點連線與視圖控制

## 連線操作
**連接兩個節點：** `F`<br>
**切斷連線 (拖曳畫過線條)：** `Ctrl` + `Right Click`<br>
**新增轉折點 (Reroute)：** `Shift` + `Right Click`<br>

## 視圖與面板
**聚焦於選取的節點：** `Numpad .`<br>
**縮放視圖至顯示所有節點：** `Home`<br>
**開啟/關閉右側邊欄 (N-Panel)：** `N`<br>

# Node Wrangler 外掛快捷鍵（需先於偏好設定啟用）

## 貼圖與預覽
**自動建立貼圖座標與映射 (Texture Setup)：** `Ctrl` + `T`<br>
**自動載入整套 PBR 貼圖：** `Ctrl` + `Shift` + `T`<br>
**快速預覽節點輸出 (Viewer)：** `Ctrl` + `Shift` + `Left Click`<br>

## 混合與切換連線
**快速混合兩個節點 (Mix Shader / Mix)：** `Ctrl` + `Shift` + `Right Click`<br>
**快速切換節點連線 (Swap Links)：** `Alt` + `S`<br>
**切換連線至下一個輸入/輸出孔：** `Shift` + `S`<br>

> 為 Blender 內建外掛，需至偏好設定外掛開啟。
> `Edit（編輯）` > `Preferences（偏好設定）` > `Add-ons（外掛程式）`<br>
> 搜尋 `Node Wrangler` 並勾選啟用。

# UV 展開與貼圖編輯 (UV Editor / 3D Viewport)

## 展開與縫線
**展開 UV 選單 (Unwrap)：** `U`<br>
**標記縫線 (Mark Seam)：** `Ctrl` + `E`<br>
**重新展開選取的 UV：** `E`<br>

## UV 變換與選取
**在 UV 編輯器中移動：** `G`<br>
**在 UV 編輯器中旋轉：** `R`<br>
**在 UV 編輯器中縮放：** `S`<br>
**選取整座 UV 島 (Select Linked)：** `L`<br>

## 釘選控制
**釘選 UV 頂點 (Pin)：** `P`<br>
**取消釘選 UV 頂點 (Unpin)：** `Alt` + `P`<br>

---

# 參考資料
* [Blender 官方手冊 - 著色器編輯器 (Shader Editor)](https://docs.blender.org/manual/en/latest/editors/shader_editor.html)
* [Blender 官方手冊 - 節點操作 (Node Editing)](https://docs.blender.org/manual/en/latest/interface/controls/nodes/editing.html)
* [Blender 官方手冊 - Node Wrangler 外掛說明](https://docs.blender.org/manual/en/latest/addons/node_wrangler.html)
* [Blender 官方手冊 - UV 編輯器 (UV Editor)](https://docs.blender.org/manual/en/latest/editors/uv/index.html)
