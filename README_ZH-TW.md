# Newsnow MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Newsnow API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-newsnow`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Newsnow API。

- **PyPI 套件名**: `bach-newsnow`
- **版本**: 1.0.0
- **傳輸協定**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-newsnow
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-newsnow bach_newsnow

# 或指定版本
uvx --from bach-newsnow@latest bach_newsnow
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-newsnow

# 运行（命令名使用下划线）
bach_newsnow
```

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-newsnow": {
      "command": "uvx",
      "args": ["--from", "bach-newsnow", "bach_newsnow"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-newsnow": {
      "command": "uvx",
      "args": ["--from", "bach-newsnow", "bach_newsnow"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `top_news__pwered_by_google`

TOP NEWS ( pwered by Google)

**端点**: `POST /newsv2_top_news`



---


### `top_news_by_locationpowered_by_google`

get top news by locations

**端点**: `POST /newsv2_top_news_location`



---


### `top_news_by_site_powered_by_google`

set more_information: true to get more detailed news , top_images etc  get top news by site

**端点**: `POST /newsv2_top_news_site`



---


### `news_api_v2_powered_by_google`

To get news between 'from date' to 'To date' set 'time_bounded parameter true Dates are in dd/mm/yyyy format set 'time_bounded' false to get only latest news Categories ( all categories are supported eg - finance, sports  and more , Can be removed) Location - (  Use country codes such as uk, us, in , Can be removed )  for any queries and bug report contact at api.prlabs@gmail.com

**端点**: `POST /newsv2`



---


### `ping_test`

ping

**端点**: `GET /`



---


### `top_news_powered_by_duck_duck_go`

Get Top News

**端点**: `POST /`



---


### `top_news_by_category_powered_by_google`

Categories- WORLD, NATION, BUSINESS, TECHNOLOGY, ENTERTAINMENT, SPORTS, SCIENCE, HEALTH. get top news by category

**端点**: `POST /newsv2_top_news_cat`



---



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
