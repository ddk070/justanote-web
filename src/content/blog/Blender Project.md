---
title: 'Blender Project'
description: 'Blender Project'
pubDate: '2026/12/18'
outline: 'B3D基礎'
tags:
      - blender
      - B3D基礎 
      - 功能查閱
---


# 用途
- 以一個根目錄（資料夾）作為核心紀錄專案
- 打包工作環境
- 用變數設定輸出路徑
- 使用素材庫連結或打包共同資產

> Project 在 blender 5.3 推出。<br>
 > 創建Project並非必須，因為.blend已負責紀錄每個素材的路徑。<br>
 > 成功創建後，會新增`.blender_project`隱藏資料夾。


# 資料夾結構
- scenes/（存放 .blend 主檔案與備份檔）
- textures/（存放材質貼圖、HDRI 環境貼圖）
- references/（存放參考圖片、概念圖）
- renders/（存放最終算圖輸出的圖片或影片）

 > blender 需自行手動創造資料夾，無建立專案資料夾功能。<br>
 > 資料夾類型可依照自行需求增加、調整，以上為建議。<br>








***

# 參考資料
* [Blender 5.3_project](https://docs.blender.org/manual/zh-hant/5.3/projects/index.html)


