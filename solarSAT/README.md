# 逐光而行：打造你的太陽能衛星

高中生 3 小時 STEM 教學網站 V2.0（繁體中文）

## 使用方式

1. 解壓縮全部檔案，保持 `assets/` 目錄不變。
2. 雙擊 `index.html` 即可開啟，或使用 `python -m http.server 8000` 後瀏覽 `http://localhost:8000/`。
3. 網站主要教材、模擬器、圖表、學習單不依賴雲端服務；使用系統中文字型，照片及參考光譜已隨網站打包。外部影片與延伸連結需連網。
4. 「實驗一」數據會存在本機瀏覽器 localStorage，並可匯出 CSV。無後端、不會上傳實驗資料。列印「學習單」可另存 PDF。

## 頁面

- index.html：首頁與 180 分鐘課程流程
- solar.html：光伏效應與 cos θ 入射角互動模擬
- soldering.html：電子焊接原理、溫度、海綿與黃銅絲球、保養、安全守則、5 題測驗
- experiment1.html：50 分鐘焊接／太陽能電壓電流量測、實測曲線與 CSV
- orbit.html：圓軌道、地球陰影、反應輪與太陽追蹤、軌道高度計算器
- experiment2.html：25 分鐘並聯組裝與模型測試
- worksheets.html：4 頁 A4 可列印學習單

## 教師準備與注意事項

- 本站是教學初版。尚未以真實 1 mm 黃銅棒、指定太陽能板、N20 馬達完成實體打樣；不可視為已驗證的機構與電氣組裝規格。
- 請先確認太陽能板是否具有可焊焊盤、允許焊接溫度與時間，並準備廢板或焊接練習 PCB。
- 無鉛焊料建議先以 SAC305 330–350°C 焊台設定測試。需局部排煙、護目鏡、耐熱支架、夾具及成人教師全程指導。
- 測量短路電流前請核對電表量程、保險絲、太陽能板製造商規格；不得將電流檔直接跨接電池或一般電源。
- 旋轉機構必須確認不纏線、黃銅棒正負極絕緣、焊點不承重且防止意外接觸。
- 學習單第二個實驗的部分硬體需預製，否則 25 分鐘可能不足。
- 動畫中的衛星、電路均為教學示意，不代表已完成 CAD 量產設計。

## 外部資源

- TED-Ed solar panels: https://ed.ted.com/lessons/how-do-solar-panels-work-richard-komp
- HAKKO tip care: https://www.hakko.com/english/support/maintenance/detail.php?seq=181
- HAKKO temperature practice: https://www.hakko.com/english/support/maintenance/detail.php?seq=183
- NASA Small Satellite GNC: https://www.nasa.gov/smallsat-institute/sst-soa/guidance-navigation-and-control/
- NASA Dawn navigation: https://science.nasa.gov/mission/dawn/technology/navigating/
- ESA spacecraft anatomy: https://www.esa.int/articles/about-us/directorates/science/anatomy-of-a-spacecraft

## V2.0 更新
白底、黑字、紅色重點；保留原 180 分鐘流程與兩個實驗。
太陽能與軌道頁面擴充為大學入門至延伸程度。ASTM G173 參考光譜 CSV、本機 SVG 圖、互動角度、軌道計算及反應輪角速度計算。照片隨 ZIP 提供、各圖標註來源；照片權利仍歸原著作權人，公開發佈或商業重製前應確認授權。圖中器材為現有元件示例，不代表採購或飛行認證。
