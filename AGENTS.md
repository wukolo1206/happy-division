# AGENTS.md — happy-division

## 開始前必讀

1. 讀本資料夾 `CLAUDE.md`。
2. 讀本資料夾 `handoff.md`。
3. 遵守上層與全域規則。

## 專案定位

- 快樂分分看，除法觀念互動工具。
- 技術：純 HTML + CSS + Canvas + 原生 JS。
- 有核心測試：`node division-core.test.js`。

## 修改規則

- 修改既有檔案前覆蓋 `.bak`。
- 改除法邏輯時同步更新/執行 `division-core.test.js`。
- 保持獨立 repo，不放回 `unit7-game/`。

## 結束時

更新本資料夾固定文件；若改核心邏輯，必須記錄測試結果。
