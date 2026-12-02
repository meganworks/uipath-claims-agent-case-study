# Input / Output

## Input

| Name | Type | Required | Description |
|---|---|---|---|
| `claimText` | String | Yes | Claim form and medical certificate content (text) |

## Output

| Name | Type | Description |
|---|---|---|
| `decision` | String | `支払対象` (Payable) / `要確認` (Needs Review) / `書類不備` (Incomplete) |
| `estimatedAmount` | Number | Estimated payout in JPY (Articles 2–4) |
| `appliedArticles` | String | Policy articles cited |
| `reason` | String | Rationale, max. two sentences |
| `missingItems` | String | Missing certificate fields (Incomplete only) |
| `claimNumber` | String | Claim number |
| `insuredName` | String | Insured person's name |

The output schema was generated in Studio Web's Data Manager from this sample:

```json
{
  "decision": "支払対象",
  "estimatedAmount": 24000,
  "appliedArticles": "第2条・第4条",
  "reason": "通院8日のため第2条により24,000円を支払見込額とした。",
  "missingItems": "",
  "claimNumber": "HK-2026-000101",
  "insuredName": "山田 花子"
}
```
