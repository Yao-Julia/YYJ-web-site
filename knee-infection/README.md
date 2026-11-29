# 膝關節置換術後感染漏斗圖（健康資訊管理期中專案）

把這個資料夾整個放進 GitHub Pages 的 repo（例如 YYJ-web-site/knee-infection/），
網址就會是 https://<帳號>.github.io/<repo>/knee-infection/

- index.html：網頁本體（D3.js、topojson-client 由 CDN 載入）
- data.json：健保署開放資料整理後的逐院資料（2019–2025 全年度）
- 縣市邊界由 CDN 載入 taiwan-atlas（MIT 授權，內政部圖資）

注意：直接雙擊 index.html 會因瀏覽器安全限制讀不到 data.json，要放到 GitHub Pages
（或用 `python3 -m http.server` 本機開）才看得到。
