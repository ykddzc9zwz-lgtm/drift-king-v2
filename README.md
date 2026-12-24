# DRIFT KING V2（效能優化版）

## 目標配置
以 RTX 5060、i7-7700、32GB DDR4 為目標，預設採用：
- 1080p 視窗解析度
- 最大 devicePixelRatio 1.5
- 中低成本即時光照，避免昂貴後製
- 簡化場景幾何與陰影負擔
- 粒子煙霧重複利用，避免持續建立新物件

實際 FPS 仍會受瀏覽器、螢幕解析度、驅動程式與背景程式影響；這不是保證固定 FPS。

## 開啟
1. 解壓縮。
2. 用 Chrome 或 Edge 開啟 `index.html`。
3. 遊戲需要網路載入 Three.js CDN。

## 操作
- W / ↑：加速
- S / ↓：煞車／倒車
- A / ←：左轉
- D / →：右轉
- Space：手煞車甩尾
- C：切換攝影機
- R：重置車輛

## GitHub Pages
將 `index.html`、`README.md` 上傳至 repository 根目錄，進入 Settings → Pages，選擇 Deploy from a branch、main、/(root)，儲存即可。
