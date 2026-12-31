# China Factory Verification Checklist (2027 Edition)

A practical, no-fluff reference checklist for importers, Amazon FBA sellers, and DTC brands to verify whether a Chinese supplier (Alibaba / Made-in-China / 1688) is a **direct manufacturer** or a **trading office** before wiring a deposit.

> **Interactive tool & sample audit:** For an interactive **US Landed Cost & Volumetric Weight Calculator** and a full sample forensic audit report, visit **[ChinaAudit Lab (`audit.wangdadi.xyz`)](https://audit.wangdadi.xyz)**.

---

## Contents

- [10-Point Supplier Verification Checklist](#10-point-supplier-verification-checklist)
- [Quantitative Red Flags: Trading Company vs. Real Factory](#quantitative-red-flags-trading-company-vs-real-factory)
- [Standard Landed Cost & Volumetric Weight Formulas](#standard-landed-cost--volumetric-weight-formulas)
- [2027 Chinese New Year Factory Shutdown Timeline](./2027-cny-factory-shutdown-timeline.md)
- [Chinese Business License & Registry Glossary (中文对照)](./gsxt-tianyancha-glossary.md)

---

## 10-Point Supplier Verification Checklist

Complete these steps **before** paying for custom CAD, tooling, or bulk production:

1. **Get the full Chinese legal entity name** (`统一社会信用代码` / business license), not just the English Alibaba storefront name.
2. **Check the official registry (`gsxt.gov.cn` / Qichacha / Tianyancha):** confirm the company is currently active (`存续/在业`) and not revoked or flagged abnormal (`经营异常`).
3. **Inspect the business scope (`经营范围`):** real factories explicitly list `生产` (production), `制造` (manufacturing), or `加工` (processing).
4. **Check social-security insured employees (`参保人数`):** verify whether headcount matches their claimed factory size.
5. **Verify the registered address on satellite/street-view maps (Amap / Baidu Maps):** industrial park workshop (`工业园/厂房`) vs. commercial office suite or residential apartment (`写字楼/室`).
6. **Check paid-in capital (`实缴资本`) vs. subscribed capital (`认缴资本`):** high subscribed capital with `0` paid-in capital is common among newly formed shell/trading firms.
7. **Review legal & administrative penalties:** check for contract disputes, quality lawsuits, or environmental/safety shutdown orders.
8. **Cross-check prices against domestic 1688 listings:** major markups with identical stock photos often indicate a trading middleman reselling from another province.
9. **Split development & tooling payments into milestones:** never wire 100% upfront for CAD + prototype combined; secure editable native **STEP / SolidWorks source files** and written mold/IP ownership before funding tooling.
10. **Inspect a physical sample before bulk production:** verify actual wall thickness (caliper), unit weight (scale), packaging dimensions, and real defect rates—not just supplier-shot marketing videos.

---

## Quantitative Red Flags: Trading Company vs. Real Factory

| Indicator | High-Risk Trading Office | Typical Direct Factory |
| :--- | :--- | :--- |
| **Insured Employees (`参保人数`)** | Often `< 5` (sometimes `0–2`) | Typically `20–100+` (depending on industry) |
| **Business Scope (`经营范围`)** | Only `批发 / 零售 / 销售 / 进出口` | Explicitly includes `生产 / 制造 / 加工` |
| **Address Type** | Office building (`大厦 / 写字楼 / 室`) | Industrial park (`工业园 / 厂房 / 开发区`) |
| **Province Mismatch** | Claims metal/appliance plant but registered in non-belt commercial tower | Located inside known cluster (e.g., Shenzhen, Dongguan, Ningbo, Yongkang, Foshan) |
| **Sample Speed & Answers** | Slow or vague on tooling/material wall thickness | Gives exact specs, mold caveats, and domestic SF Express turnaround |
| **Price Layer** | Typical Alibaba markup vs. domestic factory floor | Closer to 1688/direct factory EXW baseline |

> *Note:* Small legitimate boutique workshops exist, and trading companies can still be useful for multi-SKU consolidation—the risk is paying factory-direct trust premiums to a supplier hiding that they subcontract everything.

---

## Standard Landed Cost & Volumetric Weight Formulas

Always check **chargeable weight** before approving carton sizes—oversized outer boxes silently destroy unit margins.

### 1. Volumetric Weight (Air / Express DDP)
```text
Air Freight Volumetric Weight (kg) = (Length cm × Width cm × Height cm) / 6000
Courier Express Volumetric Weight (kg) = (Length cm × Width cm × Height cm) / 5000
Chargeable Weight = MAX(Actual Gross Weight kg, Volumetric Weight kg)
