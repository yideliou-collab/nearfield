# Nearfield 光路工作臺

[開啟互動式 3D 光路](https://yideliou-collab.github.io/nearfield/)

以 WebGL 比較四種近場光學配置，並觀察三軸移動如何影響離軸拋物面鏡（OAP）的入射、回光與干涉臂長度。

| 模式 | 可觀察的設計 |
| --- | --- |
| [CW s-SNOM](https://yideliou-collab.github.io/nearfield/01_CW_sSNOM.html) | 偽外差參考鏡與單通道偵測 |
| [CW MOKE](https://yideliou-collab.github.io/nearfield/02_CW_MOKE.html) | 翻轉鏡、半波片與雙偏振偵測 |
| [Pump–probe](https://yideliou-collab.github.io/nearfield/03_Pump_Probe.html) | 倍頻、斬波器與雙程延遲台 |
| [TR-MOKE](https://yideliou-collab.github.io/nearfield/04_TR_MOKE.html) | 時間解析磁光與多頻解調 |
| [三軸鏡座](https://yideliou-collab.github.io/nearfield/05_XYZ_OAP.html) | 三面隨動反射鏡、鏡筒旋轉與回光追跡 |

## 操作

拖曳旋轉，右鍵平移，滾輪縮放。點選零件查看型號與規格。選「追跡」後調整 X、Y、Z，可比較入射和回光。前四頁的參考鏡預設跟隨 X − Y + Z。切換分頁會保留三軸位置、鏡筒角度與靶點高度。

下載任一 HTML 即可離線使用。建議使用支援 WebGL 2 與 DecompressionStream 的瀏覽器。各檔案包含所有分頁，只有起始分頁不同。

## 模型範圍

幾何追跡以當下焦點為回光起點。移動焦點後，固定樣品的耦合效率仍須實測。兩臂幾何等長未計入鍍膜相位、介質色散或群延遲。機構供配置研究，不能直接用作加工圖。400 nm 泵浦須另外確認反射鏡與 OAP 鍍膜。

渲染使用 [Three.js](https://threejs.org/)，MIT 授權文字保留於 HTML。公開版的滑台、鏡筒、OAP、折鏡與支架均以參數化幾何繪製，不含廠商 CAD 檔案或其網格。型號為設計參考，相關商標與產品資料屬各權利人。
