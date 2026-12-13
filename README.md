# 宇宙線空氣簇射模擬｜Cosmic-Ray Air Shower

線上版：https://kavalan-whisky.github.io/cosmic-ray-shower/

以 Heitler 教學模型互動探索超高能宇宙線的廣延空氣簇射（extensive air shower）。

## 功能

- 初級粒子能量（10¹⁴–10^20.7 eV，含膝部／踝部／GZK／Oh-My-God 預設）與成分（p、He、CNO、Fe）控制
- 天頂角、觀測站海拔、Heitler–Matthews β 調整
- Xmax（教學參數化：730 + 58·log₁₀(E/10¹⁸) − 58·log₁₀A g/cm²）、Nmax、緲子數、地面成分、簇射年齡即時計算
- 簇射發展視覺化 canvas（含動畫、隨機種子）
- Gaisser–Hillas 縱向剖面：電子／光子／緲子成分曲線（對數）
- Monte Carlo 1000 次簇射：第一次交互作用指數抽樣、Xmax 漲落直方圖與統計
- 純電磁 Heitler 模型對照（Xmax = X₀·ln(E/Ec)、Nmax = E/Ec、世代數）
- 宇宙線能譜示意圖：膝部、踝部、GZK 截止說明
- 同能量成分比較表
- `window.__app` 暴露核心物理函數供測試

## 注意事項（caveats）

- 本站為**教學模型**：Heitler／Heitler–Matthews／Gaisser–Hillas 皆為近似，
  所有數值為模型估計，**不是觀測數據**；真實研究需 CORSIKA 等完整模擬與強子交互作用模型。
- 光子/電子比（約 5.5）、緲子累積曲線、Nmax 歸一化、能譜流量皆為數量級／示意近似，頁面上有標示。
- 非營利教育用途，不構成專業或研究建議。

## 本地執行

直接以瀏覽器開啟 `index.html` 即可（單一檔案、無外部相依）。或：

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000/
```
