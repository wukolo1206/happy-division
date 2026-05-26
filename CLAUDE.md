---
project: happy-division
category: 學科工具集
status: 穩定
version: "子專案文件初始化 2026-05-26"
url: https://wukolo1206.github.io/happy-division/
next_action: 視需要執行 division-core.test.js 並確認 GitHub Pages
updated: 2026-05-26
---

# CLAUDE.md — happy-division

除法觀念互動工具，包含平分除、包含除、餘數檢查、算式名詞與練習活動。

## 技術框架

- 純 HTML + CSS + Canvas + 原生 JavaScript
- `division-core.js` 放核心邏輯
- `division-core.test.js` 放 Node 測試
- GitHub Pages 部署

## 主要檔案

- `index.html`：互動主頁
- `division-core.js`：核心邏輯
- `division-core.test.js`：核心測試

## 不能動的地方

- 除法核心邏輯改動後一定要跑測試。
- `.bak` 是修改前快照，不要任意刪除。

## 部署後驗證清單

- `node division-core.test.js`
- 開啟 `https://wukolo1206.github.io/happy-division/`
- 測平分除、包含除、餘數與練習模式。
