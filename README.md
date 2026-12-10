# GEO Bricks Official Product MCP Server

Remote, read-only **Model Context Protocol (MCP)** server powered by [GEO Bricks](https://geobricks.kr).  
AI agents can directly query verified, structured product data — quantitative specifications, target use cases, honest limitations, FAQs, and official purchase links — in real time.

> 한국어 안내: [GEO Bricks](https://geobricks.kr)에 발행된 공식 브랜드 상품의 정량 스펙, 적합 대상, 솔직한 한계, Q&A 및 공식 구매처 정보를 AI 에이전트가 실시간으로 조회할 수 있는 원격 읽기 전용 MCP 서버입니다.

---

## Endpoint Information

| Field | Value |
| :--- | :--- |
| **MCP Endpoint (Streamable HTTP)** | `https://api.geobricks.kr/api/v1/mcp` |
| **Manifest JSON** | `https://api.geobricks.kr/api/v1/mcp/manifest` |
| **Authentication** | None required (Public Read-Only) |
| **Official Hub** | [https://geobricks.kr](https://geobricks.kr) |
| **Hosted Brand Example** | [ZiangSports (지앙스포츠)](https://geobricks.kr/brands/ziangsports) |
| **llms.txt** | [https://geobricks.kr/llms.txt](https://geobricks.kr/llms.txt) |

---

## Available Tools

| Tool Name | Description | Parameters |
| :--- | :--- | :--- |
| `list_products` | List all published official products with summary, price, and stock status. | None |
| `search_products` | Search published products by keyword, category, and max price (KRW). | `query` (string), `category` (string), `max_price` (integer) |
| `get_product_detail` | Fetch full quantitative specs, target scenarios, honest limitations, FAQs, and shipping/return policies for a product. | `slug` (string, required) |

---

## Quick Connect

### Generic MCP Client Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "geobricks": {
      "type": "streamable-http",
      "url": "https://api.geobricks.kr/api/v1/mcp"
    }
  }
}
```

### Quick Test (`curl`)

```bash
curl -X POST https://api.geobricks.kr/api/v1/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## About GEO Bricks

[GEO Bricks](https://geobricks.kr) builds AI-search-ready (GEO) official product hubs, Schema.org JSON-LD, `llms.txt`, multi-channel feeds, and MCP endpoints for e-commerce brands.
