# 地形陰影 Terrain Hillshade

單一自包含 `index.html`，零外部相依，繁體中文介面，手機優先。

## 功能

- 合成 DEM（山脈／火山／峽谷／丘陵四種地形，種子可換），192×192 格。
- Horn 法 3×3 鄰域計算梯度、坡度與坡向；標準 hillshade 公式依太陽方位角／高度角逐格算陰影值。
- 單向陰影、多向陰影（8 個光源平均）、高程色（hypsometric tint）混色、僅高程色、坡度圖五種渲染模式。
- 太陽方位角／高度角／高程誇張 Z 因子即時調整；點按地形查詢該格高程、坡度、坡向與陰影值。
- `window.__app` 暴露 `hillshade / multiHillshade / slopeAspect / hillshadeFromGradient / generateDEM / elevationColor / blendColor` 等純函式與狀態，供測試使用。

## 免責聲明

非營利教育用途，教學示意，合成/示範資料。本頁 DEM 為程式合成的地形，非真實地形資料，不可用於導航、工程或防災判斷。
