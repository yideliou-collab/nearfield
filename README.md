# Nearfield 光路工作臺 v1.52

[開啟互動式 3D 光路](https://yideliou-collab.github.io/nearfield/)

以 WebGL 比較四種近場光學配置，並觀察三軸移動如何影響離軸拋物面鏡（OAP）的入射、回光與干涉臂長度。方案一將取像組裝在 OAP 共板，方案二將 810 nm 照明與顯微鏡獨立固定於光學桌。

| 模式 | 可觀察的設計 |
| --- | --- |
| [CW s-SNOM](https://yideliou-collab.github.io/nearfield/01_CW_sSNOM.html) | 偽外差參考鏡與單通道偵測 |
| [CW MOKE](https://yideliou-collab.github.io/nearfield/02_CW_MOKE.html) | 翻轉鏡、半波片與雙偏振偵測 |
| [Pump–probe](https://yideliou-collab.github.io/nearfield/03_Pump_Probe.html) | 倍頻、斬波器與雙程延遲台 |
| [TR-MOKE](https://yideliou-collab.github.io/nearfield/04_TR_MOKE.html) | 時間解析磁光與多頻解調 |
| [平台近看](https://yideliou-collab.github.io/nearfield/05_XYZ_OAP.html) | 整合共板、隨動鏡座與探針的相對位置 |

## 操作

拖曳旋轉，右鍵平移，滾輪縮放。點選零件查看型號與規格。選「追跡」後調整 X、Y、Z，可比較入射和回光。頁首可切換平台、量測模式和臂長顯示。在「機構」中選「NX7 底盤」可查看底盤拆卸前後的示意圖。

下載根目錄的 `index.html` 即可離線使用。建議使用支援 WebGL 2 與 DecompressionStream 的瀏覽器。五個舊分頁網址會導向對應的模式或平台。

## 模型範圍

幾何追跡以當下焦點為回光起點。移動焦點後，固定樣品的耦合效率仍須實測。脈衝模式包含 3.678740 mm 的名義等效群延遲補償，時間零點、鍍膜相位及材料色散須另行校正。機構外形經簡化，僅供配置研究。400 nm 泵浦須另外確認反射鏡與 OAP 鍍膜。

渲染使用 [Three.js](https://threejs.org/)，MIT 授權文字保留於 HTML。公開版的滑台、鏡筒、OAP、折鏡與支架均以參數化幾何繪製，不含廠商 CAD 檔案或其網格。型號為設計參考，相關商標與產品資料屬各權利人。
