# PCC 政府採購資料瀏覽器

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?logo=clickhouse&logoColor=black)

把[政府電子採購網](https://web.pcc.gov.tw/)每天公告的招標、決標資料整理成可以搜尋、比較、統計的網站與公開 API。可以用機關、廠商、日期、關鍵字查標案，也能看廠商得標排行、機關採購趨勢、共同投標關係等統計。

- 網站：<https://pcc.mlwmlw.org/>
- API：<https://pcc.mlwmlw.org/api>

專案從 2014 年開始維護，資料涵蓋多年的招標與決標公告。

## 功能

| 頁面 | 說明 |
| --- | --- |
| 首頁 | 熱門標案、熱門機關、熱門廠商 |
| 關鍵字搜尋 `/search/:keyword` | 以 ClickHouse 全文檢索（BM25）搜尋標案名稱 |
| 日期 `/date/:type/:date`、`/dates/:year/:month` | 每日招標 / 決標公告、月曆檢視 |
| 機關 `/units/:parent`、`/unit/:unit_id` | 機關階層樹、各機關每月採購案件與統計 |
| 標案 `/tender/:unit/:id` | 單一標案的招標、決標明細 |
| 廠商 `/merchants`、`/merchants/:id` | 廠商資料、得標紀錄、相似廠商 |
| 廠商類別 `/merchant_type` | 依營業項目分類瀏覽廠商 |
| 排行 `/rank/merchant`、`/rank/tender`、`/rank/partner` | 得標金額排行、大型標案、常一起投標的廠商 |
| 統計 `/stats`、`/month` | 各機關、各月份採購統計 |
| 選舉 `/election` | 選舉相關採購案件 |

另外 `pages/api/og-image/*` 會為標案、廠商、排行頁產生社群分享用的預覽圖。

## 架構

```
                    ┌─────────────────────────────┐
  瀏覽器 ──────────▶ │ next.js  (Next.js + Express) │  :8890
                    │  /api/*  ──proxy──┐          │
                    └───────────────────┼──────────┘
                                        ▼
                    ┌─────────────────────────────┐
                    │ api.js   (Express REST API)  │  :8888
                    └──────┬───────────────┬──────┘
                           ▼               ▼
                       MongoDB         ClickHouse
                   (標案、廠商、機關)   (搜尋、統計)
                           ▲               ▲
                           │               │
  pcc-api.openfun.app ─▶ parse_openfun.php ─┘ pcc_to_clickhouse.js
                                              pcc_unit_clickhouse.js
```

- **前端**：Next.js（Pages Router）、Chakra UI / NextUI、Tailwind CSS，圖表用 Nivo 與 Recharts。
- **API**：Express，處理查詢與彙總，用 nodejieba 做中文斷詞。
- **資料庫**：MongoDB 存原始標案、廠商、機關資料；ClickHouse 負責關鍵字搜尋與大量統計查詢。
- **資料匯入**：PHP 爬取與正規化公告資料寫入 MongoDB，再由 Node 腳本同步到 ClickHouse。

## 環境需求

- Node.js 20 以上
- MongoDB
- ClickHouse
- PHP 8 以上、[MongoDB PHP extension](https://www.php.net/manual/en/mongodb.installation.php)、Composer（只有資料匯入需要）
- Redis（選用，部分統計快取使用）
- 編譯原生模組需要的套件：`nodejieba` 需要 C++ 編譯環境，`canvas` 需要 Cairo（Debian / Ubuntu：`apt install build-essential libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev`）

## 安裝

```bash
git clone https://github.com/mlwmlw/pcc.git
cd pcc
npm install
composer install   # 只有要跑資料匯入時需要
```

### 設定檔

資料庫連線設定不進版控，請自行在專案根目錄建立：

`database.js`：MongoDB 連線字串

```js
module.exports = "mongodb://user:password@localhost:27017/pcc";
```

`clickhouse.js`：ClickHouse client

```js
import { createClient } from '@clickhouse/client';

export const ch = createClient({
  url: 'http://localhost:8123',
  username: 'default',
  password: '',
  database: 'pcc',
});
```

## 執行

### 開發

```bash
# API server，預設 port 8888（可用 PORT 覆寫）
node api.js

# 前端開發模式，http://localhost:3000
npm run dev
```

前端會把 `/api/*` 代理到 `http://localhost:8888`，所以兩個服務都要啟動。

### 正式環境

```bash
npm run build      # 建置 Next.js
npm start          # 以 pm2 啟動 / 重啟 api.js
npm run next-pm2   # 以 pm2 啟動前端（port 8890）
```

前面再接 nginx 之類的 reverse proxy 對外提供服務。

## 資料匯入

### 1. 抓取公告寫入 MongoDB

資料來源是 [OpenFun](https://pcc-api.openfun.app/) 整理的政府電子採購網 API。

```bash
# 匯入今天的公告
php parse_openfun.php

# 從 20241201 起匯入 7 天
php parse_openfun.php 20241201 7
```

可用環境變數：

| 變數 | 說明 |
| --- | --- |
| `DRY_RUN=1` | 只抓取與解析，不寫入 MongoDB |
| `REFRESH=1` | 忽略本機快取，重新向 API 取資料 |
| `MAX_RECORDS=N` | 每天最多處理 N 筆，測試用 |

抓到的原始 JSON 會快取在 `list_openfun/` 與 `tender_openfun/`。

### 2. 同步到 ClickHouse

```bash
node pcc_to_clickhouse.js     # 標案資料
node pcc_unit_clickhouse.js   # 機關資料
```

第一次執行會自動建立需要的資料表。

### 3. 排程範例

```cron
00 09 * * * cd /path/to/pcc && php parse_openfun.php
00 10 * * * /usr/bin/node /path/to/pcc/pcc_to_clickhouse.js
15 11 * * * /usr/bin/node /path/to/pcc/pcc_unit_clickhouse.js
15 10 * * * php /path/to/pcc/report.php
```

## API

Base URL：`https://pcc.mlwmlw.org/api`，回傳格式都是 JSON。

### 標案

| Method | Endpoint | 說明 | 範例 |
| --- | --- | --- | --- |
| GET | `/keyword/:keyword` | 關鍵字搜尋標案 | [`/keyword/陸軍`](https://pcc.mlwmlw.org/api/keyword/陸軍) |
| GET | `/date/:type/:date` | 某日的招標（`tender`）或決標（`award`）案件 | [`/date/award/2024-07-01`](https://pcc.mlwmlw.org/api/date/award/2024-07-01) |
| GET | `/dates` | 有資料的年月清單 | [`/dates`](https://pcc.mlwmlw.org/api/dates) |
| GET | `/month/:month` | 某月的案件 | |
| GET | `/tender/:id/:unit?` | 單一標案明細 | |
| GET | `/categories` | 所有採購分類 | [`/categories`](https://pcc.mlwmlw.org/api/categories) |
| GET | `/category/:category` | 該分類最新 200 筆標案 | [`/category/工程類`](https://pcc.mlwmlw.org/api/category/工程類) |

### 機關

| Method | Endpoint | 說明 | 範例 |
| --- | --- | --- | --- |
| GET | `/units/:id?` | 子機關列表 | [`/units/2`](https://pcc.mlwmlw.org/api/units/2) |
| GET | `/unit/:unit/:month?` | 機關某月的招標案件 | [`/unit/總統府/2024-07`](https://pcc.mlwmlw.org/api/unit/總統府/2024-07) |
| GET | `/unit_info/:id` | 機關基本資料 | |
| GET | `/units_stats/:start/:end?` | 期間內各機關採購統計 | |
| GET | `/unit_lookalike/:unit` | 名稱相似的機關 | |
| GET | `/tree` | 機關階層樹 | |

### 廠商

| Method | Endpoint | 說明 |
| --- | --- | --- |
| GET | `/merchants/:id?` | 廠商列表或單一廠商（支援 `filter` 查詢 `name`、`address`、`phone`、`org`） |
| GET | `/merchant/:id` | 廠商得標紀錄 |
| GET | `/merchant_type/:id?` | 廠商營業項目分類 |
| GET | `/lookalike/:merchant` | 名稱相似的廠商 |

### 排行與熱門

| Method | Endpoint | 說明 |
| --- | --- | --- |
| GET | `/rank/merchants/:order?/:year?` | 廠商得標排行 |
| GET | `/rank/tender/:month?` | 金額最高的標案 |
| GET | `/partner/:year?` | 常一起投標的廠商組合 |
| GET | `/hot/tenders`、`/hot/unit`、`/hot/merchant` | 近期熱門標案、機關、廠商 |

完整路由請參考 [`api.js`](api.js)。

## 專案結構

```
pcc/
├── api.js                  Express REST API
├── next.js                 正式環境前端 server（Next.js + API proxy）
├── pages/                  Next.js 頁面與 og-image API
├── components/             共用 React 元件
├── utils/                  前端工具函式
├── parse_openfun.php       從 OpenFun API 匯入公告
├── pcc_to_clickhouse.js    MongoDB → ClickHouse 標案同步
├── pcc_unit_clickhouse.js  MongoDB → ClickHouse 機關同步
├── report.php / report.ls  每月統計報表
└── web/                    舊版前端（gulp + jade），已由 Next.js 取代
```

`*.ls`（LiveScript）、`parse.php`、`parse_2022.php` 與 `web/` 是早期直接爬政府電子採購網的版本，保留作為參考，目前線上服務不再使用。

## 參與貢獻

歡迎開 [Issue](https://github.com/mlwmlw/pcc/issues) 回報問題或提出建議，也歡迎直接送 Pull Request。

1. Fork 這個 repository
2. 建立分支：`git checkout -b feature/my-change`
3. Commit 修改並推上去
4. 開 Pull Request，說明改了什麼、為什麼要改

## 資料來源與免責聲明

採購資料來自行政院公共工程委員會[政府電子採購網](https://web.pcc.gov.tw/)，經 [OpenFun pcc-api](https://pcc-api.openfun.app/) 取得。本站僅重新整理公開資訊，實際內容請以政府電子採購網公告為準。

## 授權

本專案以 [GNU General Public License v3.0](LICENSE) 授權釋出。
