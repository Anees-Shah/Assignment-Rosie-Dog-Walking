# Rule-Based Pricing Calculator — 2026 Research Findings

## 1. Structuring Tiered/Conditional Pricing Logic

Modern engines (Shopware 6.5+, NetSuite 2026.1, SAP CPQ, Dynamics 365 UPM) converge on a **price waterfall / pricing procedure** model:
- **Base price** → **Modifiers** (discounts, markups, surcharges) → **Qualifiers** (conditions) → **Subtotals** → **Tax/fees** → **Final total**
- Each modifier is a **rule** with: `condition` (JSON/DSL), `adjustment` (pct | fixed | free-item), `priority` (int), `stackable` (bool), `phase` (pre-discount | post-discount | surcharge)
- Rules grouped into **phases** (e.g., "volume discounts" phase, "promotional" phase, "surcharges" phase) to enforce evaluation order
- SAP/Dynamics use **step/counter** sequences; Shopware/NetSuite use **priority weights**; both achieve the same: deterministic ordering

## 2. Evaluating Multiple Rules Without Silent Conflicts

Three proven stacking strategies (TechInterview 2026, Shopware, UsagePricing):

| Strategy | How it works | Best for |
|----------|--------------|----------|
| **Priority-only** | Sort by priority desc; apply first match per phase | Simplicity, margin protection |
| **Best-deal** | Compute each rule's discount independently; apply max | Customer fairness, predictability |
| **Explicit waterfall** | Define phases; within phase, rules stack sequentially (additive or multiplicative) | Complex B2B, audit trails |

**Conflict prevention** (Cleverence 2026, NetSuite 2026.1):
- **Mutual exclusion flags**: tag rules as `exclusive_group: "promo"` — only one from group fires
- **Precedence hierarchy**: customer-specific > contract > volume > promotional > default
- **Nightly validation jobs**: detect overlapping effective dates, duplicate qualifiers, missing base prices
- **Explicit stacking policy** per rule (`stackable: true/false`) — no implicit defaults

## 3. Typical Edge Cases

| Edge case | Industry handling |
|-----------|-------------------|
| **Rounding** | Round at each substep (SAP) OR only at final total (Shopware); document choice. Banker's rounding (half-to-even) preferred for audit. |
| **Order of operations** | Percentage discounts on *current* subtotal (sequential), not original base. Fixed-amount discounts apply after pct. Surcharges usually post-discount. |
| **Two rules match** | Priority wins; if equal priority → undefined (Shopware warns). Fix: require unique priority per phase. |
| **Stacking pct + fixed** | Additive: `base * (1 - pct) - fixed`. Multiplicative: `base * (1 - pct) * (1 - fixed/base)`. Pick one, document. |
| **Minimum margin floor** | Evaluate after all discounts; if below floor, drop lowest-priority discount until margin met (Mercura CPQ). |
| **Effective-date overlaps** | Nightly scan flags any two active rules with identical qualifiers overlapping dates. |

## 4. Failure Modes to Watch For

1. **Silent double-dipping**: Two "10% off" rules from different phases both apply → 19% effective. *Fix: exclusive groups + phase isolation.*
2. **Priority inversion**: Low-priority surcharge runs before high-priority discount → surcharge calculated on inflated base. *Fix: phase ordering (discounts → surcharges).*
3. **Rounding drift**: Sequential rounding on 50 line items → $0.03–$0.10 variance. *Fix: carry full precision internally; round once at output.*
4. **Stale cache**: Promotions changed but engine uses 60s TTL cache → wrong price shown. *Fix: cache-bust on rule publish; versioned rule sets.*
5. **Missing base price**: No price list match → engine returns null/0 instead of error. *Fix: mandatory base-price rule; fail loud.*
6. **Unbounded recursion**: Rule A triggers Rule B triggers Rule A (via modified cart total). *Fix: max-iteration guard; acyclic phase graph.*
7. **Audit gap**: Price changed but no record of which rule fired. *Fix: emit waterfall trace (rule_id, before, after) per calculation.*