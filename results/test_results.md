# Test Results (2026-12-02)

Environment: UiPath Automation Cloud Community plan, Studio Web Agent Builder, Autonomous agent, default recommended model, debug run.
All data is fictional.

| ID | Scenario | Expected | Actual | Result |
|---|---|---|---|---|
| C001 | 8 outpatient days, fall at home | Payable, ¥24,000 | Payable, ¥24,000 | ✅ Pass |
| C004 | Injury while drunk driving | Needs Review (Art. 6) | Needs Review, Art. 6 cited | ✅ Pass |
| C005 | Influenza (illness, not injury) | Needs Review (Art. 10) | Needs Review, Art. 10 cited | ✅ Pass |
| C006 | Medical certificate fields missing | Incomplete (Art. 7) | `書類不備（差し戻し）`, 4 missing fields identified | ✅ Pass (label format deviates, see Known issues) |

C002 (inpatient + outpatient, ¥80,000) and C003 (¥400,000, high-value review) are prepared but not yet run.

## Raw outputs

### C001

```json
{
  "decision": "支払対象",
  "estimatedAmount": 24000,
  "appliedArticles": "第1条・第2条・第3条・第4条・第5条・第7条・第9条",
  "reason": "診断書の必須項目はすべて記載され、保険期間内の階段での転倒による外来の傷害であり、同一事故の過去請求もありません。入院0日、通院8日として支払見込額は24,000円です。",
  "missingItems": "",
  "claimNumber": "HK-2026-000101",
  "insuredName": "山田 花子"
}
```

### C004

```json
{
  "decision": "要確認",
  "estimatedAmount": 18000,
  "appliedArticles": "第2条・第3条・第4条・第6条",
  "reason": "診断書の必須項目はすべて記載されています。事故状況に飲酒後の自動車運転とあり、第6条の飲酒運転免責に該当する可能性があるため、審査担当者による確認が必要です。",
  "missingItems": "",
  "claimNumber": "HK-2026-000104",
  "insuredName": "高橋 三郎"
}
```

### C005

```json
{
  "decision": "要確認",
  "estimatedAmount": 9000,
  "appliedArticles": "第10条・第2条・第4条",
  "reason": "事故日は保険期間内で、診断書の必須項目はすべて記載されています。発熱およびインフルエンザは疾病による受診として第10条の支払対象外に該当する可能性があるため、審査担当者の確認が必要です。",
  "missingItems": "",
  "claimNumber": "HK-2026-000105",
  "insuredName": "田中 四葉"
}
```

### C006

```json
{
  "decision": "書類不備（差し戻し）",
  "estimatedAmount": 0,
  "appliedArticles": "第7条",
  "reason": "診断書の必須項目である医療機関名、入院日数、通院日数および医師署名が未記載です。第7条により、他の支払要件の判定は行わず差し戻し対象です。",
  "missingItems": "医療機関名、入院日数、通院日数、医師署名",
  "claimNumber": "HK-2026-000106",
  "insuredName": "伊藤 五月"
}
```

## Known issues

1. **Decision label drift**: C006 returned `書類不備（差し戻し）` instead of `書類不備`. In an earlier run without a document, the agent also returned an undefined label (`審査不能`). Fix: constrain `decision` to an enum in the output schema.
2. **`appliedArticles` lists every article checked** rather than only the basis for the decision. Fix: clarify the instruction.
3. **Escalation is prompt-level only**: "Needs Review" cases are flagged in the output, but no Action Center task is created yet.
