# Open Government Data License Bilingual JSON

這份資料整理自「政府資料開放授權條款－第1版」與其英文版本 **Open Government Data License, version 1.0**，並轉換為中英文對照的 JSON 格式，方便在網站、API、文件系統或資料平台中使用。

## 檔案內容

主要檔案：

```text
open_government_data_license_bilingual.json
```

此 JSON 檔包含：

- 授權條款基本資訊
- 中文與英文標題
- 條款版本
- 中文訂定日期
- 授權目的說明
- 第 1 至第 7 條完整中英文內容
- 附件「顯名聲明」與英文 Attribution 範本

## JSON 結構概覽

```json
{
  "license": {
    "version": "1.0",
    "zh": {},
    "en": {}
  },
  "sections": [],
  "exhibit": {
    "zh": {},
    "en": {}
  }
}
```

## 欄位說明

### `license`

授權條款的基本資訊。

| 欄位 | 說明 |
|---|---|
| `version` | 授權條款版本 |
| `zh.title` | 中文標題 |
| `zh.language` | 中文語言標示 |
| `zh.establishedDate` | 中文版訂定日期 |
| `zh.purpose` | 中文版授權目的 |
| `en.title` | 英文標題 |
| `en.language` | 英文語言標示 |
| `en.purpose` | 英文版授權目的 |

### `sections`

授權條款本文，共包含 7 個章節。

每個章節通常包含：

| 欄位 | 說明 |
|---|---|
| `number` | 條文編號 |
| `zh.title` | 中文章節標題 |
| `en.title` | 英文章節標題 |
| `intro` | 條文前言，若該章節有前言才會出現 |
| `items` | 條文項目列表 |

### `items`

每個條文項目包含中英文對照內容。

```json
{
  "number": "1.1",
  "zh": {
    "term": "資料提供機關",
    "content": "..."
  },
  "en": {
    "term": "Data Providing Organization",
    "content": "..."
  }
}
```

部分條文會有 `subItems`，用於表示子項目，例如「編輯著作」與「素材」。

### `exhibit`

授權條款附件，包含顯名聲明範本。

| 欄位 | 說明 |
|---|---|
| `zh.title` | 中文附件標題 |
| `zh.content` | 中文顯名聲明內容 |
| `en.title` | 英文附件標題 |
| `en.content` | 英文 Attribution 內容 |

## 使用範例

### JavaScript / TypeScript

```js
import licenseData from "./open_government_data_license_bilingual.json";

console.log(licenseData.license.zh.title);
console.log(licenseData.license.en.title);
console.log(licenseData.sections[0].zh.title);
```

### Node.js

```js
const fs = require("fs");

const raw = fs.readFileSync("./open_government_data_license_bilingual.json", "utf-8");
const licenseData = JSON.parse(raw);

console.log(licenseData.license.version);
```

### Python

```python
import json

with open("open_government_data_license_bilingual.json", "r", encoding="utf-8") as file:
    license_data = json.load(file)

print(license_data["license"]["zh"]["title"])
print(license_data["license"]["en"]["title"])
```

## 適用情境

這份 JSON 可用於：

- 開放資料平台授權條款頁面
- API 回傳授權資訊
- 多語系網站內容管理
- 法規或授權條款資料庫
- 文件自動產生工具
- 前端 i18n / l10n 多語系資料

## 顯名聲明

使用本資料時，可依原授權條款附件提供顯名資訊。

中文範例：

```text
提供機關／單位 [年份] [開放資料釋出名稱與版本號]
此開放資料依政府資料開放授權條款 (Open Government Data License) 進行公眾釋出，使用者於遵守本條款各項規定之前提下，得利用之。
政府資料開放授權條款：https://data.gov.tw/license
```

英文範例：

```text
Data Providing Organization/Agency [year] [distinguishing full name of the released Open Data and its version number]
The Open Data is made available to the public under the Open Government Data License, User can make use of it when complying to the condition and obligation of its terms.
Open Government Data License:https://data.gov.tw/license
```

## 注意事項

本檔案為條款內容的結構化整理版本，主要用途為資料交換與系統整合。若需確認正式法律文字，請以政府資料開放授權條款官方公告版本為準。

## License

資料內容依「政府資料開放授權條款－第1版 / Open Government Data License, version 1.0」釋出。
