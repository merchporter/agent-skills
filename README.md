# MerchPorter agent skills

Ten installable guides for buyers and agents planning branded merchandise in Canada and the United States. Each skill includes a worked example, decision rules and a link to a runnable fixture.

## Try one skill

```sh
npx skills add merchporter/agent-skills --skill printer-quote-comparison
```

Ask your agent to compare two quotes for 80 caps. Shop A charges USD 15 each plus USD 40 setup. Shop B charges USD 14.50 each plus USD 60 setup and USD 120 freight. Shop A has not confirmed freight. A good comparison flags the missing charge and reports USD 100 as the break-even freight amount.

## Choose a task

- [Source custom merchandise](skills/merch-sourcing/SKILL.md) — Turn a request for an unfamiliar promotional product into a catalog match or supplier brief. Use before estimating when the product or regional pricing path is unclear.
- [Compare printer quotes](skills/printer-quote-comparison/SKILL.md) — Compare two supplier bids for the same printed goods. Check whether setup, shipping and other fees change the apparent winner.
- [Plan company swag](skills/company-swag/SKILL.md) — Allocate a company merchandise budget across roles or locations, compare bundles and report how many complete sets the budget covers.
- [Compare welcome kit shipping](skills/employee-welcome-kits/SKILL.md) — Estimate office delivery versus individual shipping for an onboarding kit. Use when a distributed team needs parcel counts and a budget comparison.
- [Shortlist conference giveaways](skills/conference-swag/SKILL.md) — Choose one-size giveaways for an event using attendance, pickup assumptions, delivery timing and an all-in merchandise budget.
- [Calculate affordable quantities](skills/merch-budget-optimizer/SKILL.md) — Find the maximum affordable units of a specified merchandise item while accounting for volume discounts and delivery.
- [Validate a custom apparel size run](skills/custom-apparel/SKILL.md) — Validate a buyer’s shirt or polo colour and size counts against current variant availability before requesting decorated pricing.
- [Find print shops](skills/print-shop-finder/SKILL.md) — Search for US or Canadian print shops by product and country and return a sourced shortlist without contacting suppliers.
- [Draft a merchandise RFQ](skills/merch-rfq/SKILL.md) — Prepare a supplier-ready merchandise request for quotation while keeping internal budget details private. Use before contacting a printer.
- [Review a merchandise order](skills/merch-order-review/SKILL.md) — Check a single printer quotation for missing costs, proof, tolerance, delivery and approval risks before a buyer commits.

## Connect and test

Use the [MerchPorter developer hub](https://merchporter.com/developers) for setup and the [API reference](https://merchporter.com/docs) for current fields. The planning MCP endpoint is `https://merchporter.com/v1/mcp`. Skills are instructions. Installation alone does not connect a server. Each linked example includes an offline test. Live pricing and availability may change.

Keep private details out of examples. These skills stop at buyer review. The buyer approves the proof and pays the printer directly.
