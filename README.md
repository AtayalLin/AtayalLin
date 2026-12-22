<!-- 個人首頁 README：放在與帳號同名的公開 repo（AtayalLin/AtayalLin）根目錄才會顯示 -->

# 林家齊｜前端工程師，可全端開發

以 **Angular 19 + TypeScript** 為主力，也能用 **Vue 3**、**React 19** 獨立完成專案，並具備 **ASP.NET Core** 與 **Spring Boot** 後端實作能力。
專注在點餐、POS、進銷存這類多角色流程的系統。

**求職中**：前端/全端工程師｜高雄、台北、新北、台中或遠端｜錄取後一週可上班

[作品集網站](https://atayallin.github.io/portfolio/)｜[a437777@gmail.com](mailto:a437777@gmail.com)

## 代表作品

<!-- 主打作品：放最完整的一件，附截圖與一鍵試用連結 -->
### [餐飲進銷存系統：ASP.NET Core 版](https://github.com/AtayalLin/restaurant-inventory-system-dotnet)

[![CI](https://github.com/AtayalLin/restaurant-inventory-system-dotnet/actions/workflows/ci.yml/badge.svg)](https://github.com/AtayalLin/restaurant-inventory-system-dotnet/actions/workflows/ci.yml)

<img src="https://raw.githubusercontent.com/AtayalLin/restaurant-inventory-system-dotnet/main/docs/images/01-%E8%80%81%E9%97%86-%E7%B8%BD%E9%83%A8%E5%84%80%E8%A1%A8%E6%9D%BF.png" alt="老闆的總部儀表板畫面" width="640">

連鎖餐飲從叫貨、收貨、出餐扣庫存到損益表的完整流程，個人全端專案。

- 出餐在同一個交易中扣除所有食材，任一不足就整筆不扣，並以樂觀鎖處理多人同時操作
- 543 項自動測試（xUnit 528、Playwright 15），每次推送由 GitHub Actions 執行
- 報表加上索引後，單店日報的讀取頁數從 9,539 降到 40（約 400 萬筆資料）

`ASP.NET Core 10` `EF Core` `SQL Server` `Vue 3` `TypeScript` `Docker`｜[在 Codespaces 試用](https://codespaces.new/AtayalLin/restaurant-inventory-system-dotnet?quickstart=1)

<!-- 其他作品：一行說清楚做了什麼、怎麼看 -->
### 其他作品

| 作品 | 重點 | 技術 | 連結 |
|---|---|---|---|
| 智慧餐飲進銷存 | 個人全端；主程式包從 848 KB 降到 290 KB | React 19、TypeScript、Spring Boot | [Demo](https://atayallin.github.io/restaurant-inventory-system-React/)・[前端](https://github.com/AtayalLin/restaurant-inventory-system-React)・[後端](https://github.com/AtayalLin/restaurant-inventory-system-api) |
| 懶飽飽智慧點餐 | 8 人團隊的前端負責人；25 項 E2E 測試 | Angular 19、Signals、Playwright | [前端](https://github.com/AtayalLin/LazyBaoBao-Frontend) |
| QSDemo 問卷系統 | 獨立完成前後端 | Angular 19、Spring Boot、MySQL | [前端](https://github.com/AtayalLin/Angular-qsdemo)・[後端](https://github.com/AtayalLin/quiz_1141121) |
| 日式電商 | 登入、購物車到結帳的完整流程 | Vue 3、Pinia、Zod、Vitest | [Demo](https://atayallin.github.io/Vueshop-Side-Project-Demo-/)・[原始碼](https://github.com/AtayalLin/Vueshop-Side-Project-Demo-) |

<!-- 技術清單：對應職缺常見關鍵字，只列實際用過的 -->
## 技術

- **前端**：Angular 19、Vue 3、React 19、TypeScript、RxJS、Pinia、TanStack Query、Tailwind CSS
- **後端**：ASP.NET Core、EF Core、Spring Boot、SQL Server、MySQL
- **測試與部署**：Playwright、Vitest、xUnit、JUnit、GitHub Actions、Docker
