# Orange juice purchases: dataset notes

One row records a purchase: Purchase is CH or MM. PriceCH/PriceMM are list prices; DiscCH/DiscMM are discounts; SalePriceCH/SalePriceMM are sale prices; PriceDiff and ListPriceDiff are price differences; PctDiscCH/PctDiscMM are proportional discounts. SpecialCH/SpecialMM indicate special offers; LoyalCH records brand loyalty. WeekofPurchase records week; StoreID, STORE and Store7 encode store information. There is no customer identifier. Assume the allowed predictors are available immediately before purchase; do not infer causal promotion effects.

Unmodified course copy: `10-decision-trees/exercises/data/OJ.csv`.

Raw shape: 1070 rows and 18 columns (including any identifier column).

Columns: `Purchase`, `WeekofPurchase`, `StoreID`, `PriceCH`, `PriceMM`, `DiscCH`, `DiscMM`, `SpecialCH`, `SpecialMM`, `LoyalCH`, `SalePriceMM`, `SalePriceCH`, `PriceDiff`, `Store7`, `PctDiscMM`, `PctDiscCH`, `ListPriceDiff`, `STORE`.

SHA-256: `b146419798ecae8b598fc8daab3edec66db7a8c88ad9fa7095527cc23b492e48`.

Keep the CSV unchanged and clean the data in Python. No download is needed.
