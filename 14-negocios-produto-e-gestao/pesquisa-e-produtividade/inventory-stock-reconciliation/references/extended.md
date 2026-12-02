# Conteúdo modularizado

  reconciliation_number VARCHAR(255),
  count_date DATE,
  item_code VARCHAR(255),
  item_name VARCHAR(255),
  category VARCHAR(100),
  uom VARCHAR(100),
  location_warehouse VARCHAR(255),
  book_quantity NUMERIC,
  physical_quantity NUMERIC,
  variance_quantity NUMERIC,
  unit_rate NUMERIC(14,2),
  variance_value NUMERIC(14,2),
  variance_reason VARCHAR(100),
  damaged_quantity NUMERIC,
  expired_quantity NUMERIC,
  slow_moving_flag VARCHAR(100),
  unrecorded_purchases NUMERIC,
  unrecorded_issues NUMERIC,
  investigation_notes TEXT,
  adjustment_entry VARCHAR(255),
  adjustment_date DATE,
  approved_by VARCHAR(255),
  counted_by VARCHAR(255),
  verified_by VARCHAR(255),
  count_frequency VARCHAR(100),
  status VARCHAR(100) NOT NULL,
  notes TEXT,
  inventory_reconciliation_id SERIAL PRIMARY KEY,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  CONSTRAINT chk_variance_matches_count CHECK (variance_quantity IS NULL OR physical_quantity IS NULL OR book_quantity IS NULL OR variance_quantity = physical_quantity - book_quantity),
  CONSTRAINT chk_unit_rate_non_negative CHECK (unit_rate IS NULL OR unit_rate >= 0)
);

CREATE INDEX idx_inventory_stock_reconciliation_count_date ON inventory_stock_reconciliation (count_date);
CREATE INDEX idx_inventory_stock_reconciliation_status ON inventory_stock_reconciliation (status);
```

`created_at`, `updated_at` and the primary key are technical metadata, not business fields.
No `FOREIGN KEY` is declared because no target table is part of this artifact set. There are
no sample records and no invented default values in the DDL.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Inventory / Stock Reconciliation",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "Reconciliation Number": { "type": "string" },
    "Count Date": { "type": "string", "format": "date" },
    "Item Code": { "type": "string" },
    "Item Name": { "type": "string" },
    "Category": { "type": "string" },
    "UOM": { "type": "string" },
    "Location/Warehouse": { "type": "string" },
    "Book Quantity": { "type": "number" },
    "Physical Quantity": { "type": "number" },
    "Variance Quantity": { "type": "number" },
    "Unit Rate": { "type": "number" },
    "Variance Value": { "type": "number" },
    "Variance Reason": { "type": "string" },
    "Damaged Quantity": { "type": "number" },
    "Expired Quantity": { "type": "number" },
    "Slow Moving Flag": { "type": "string" },
    "Unrecorded Purchases": { "type": "number" },
    "Unrecorded Issues": { "type": "number" },
    "Investigation Notes": { "type": "string" },
    "Adjustment Entry": { "type": "string" },
    "Adjustment Date": { "type": "string", "format": "date" },
    "Approved By": { "type": "string" },
    "Counted By": { "type": "string" },
    "Verified By": { "type": "string" },
    "Count Frequency": { "type": "string" },
    "Status": { "type": "string" },
    "Notes": { "type": "string" },
    "Inventory Reconciliation ID": { "type": "integer" }
  },
  "required": ["Status"]
}
```

Drafts may omit unknown count date, unit and quantities; omit unknown numeric/date JSON properties and leave CSV cells blank, never write the string Unknown into them. Completion requires Count Date, item/location identity, UOM and both quantities plus applicable investigation/approval checks. The schema and DDL alone do not enforce these workflow conditions. For completed records, field requirements are justified as follows. `Count Date` is needed or the row is not a count.
`UOM` is needed or the quantities on the row are unreadable. `Book Quantity` and
`Physical Quantity` are the two halves of the comparison, so the record is meaningless
without both. `Status` is the state of the record, so it must always be explicit.
`Variance Quantity`, `Unit Rate` and `Variance Value` are calculated, and a calculated value
is never required while its source may legitimately be missing. `Variance Reason` is not
required because a row with no variance has no reason to give. `Count Frequency` is
conditional: record it once the business has established one. `Adjustment Date` and
`Adjustment Entry` are conditional on an adjustment actually being authorised.

```markdown
| CSV column | Notion property | Set after import |
|---|---|---|
| Reconciliation Number | Title | Use as the database title |
| Count Date | Date | Convert to Date |
| Item Code | Text | Leave as Text |
| Item Name | Text | Leave as Text |
| Category | Select | Convert to Select, add options after import: "Raw Material", "Work In Progress", "Finished Goods", "Consumable", "Packaging", "Spare", "Other" |
| UOM | Select | Convert to Select, add options after import: "Nos", "Kg", "Litre", "Metre", "Set", "Hour", "Box", "Packet" |
| Location/Warehouse | Text | Leave as Text |
| Book Quantity | Number | Convert to Number |
| Physical Quantity | Number | Convert to Number |
| Variance Quantity | Number | Convert to Number |
| Unit Rate | Number (format: currency) | Convert to Number, set format to Currency |
| Variance Value | Number (format: currency) | Convert to Number, set format to Currency |
| Variance Reason | Select | Convert to Select, add options after import: "Shortage", "Excess", "Damage", "Expiry", "Slow Moving", "Unrecorded Purchase", "Unrecorded Issue", "Data Entry Error", "Under Investigation" |
| Damaged Quantity | Number | Convert to Number |
| Expired Quantity | Number | Convert to Number |
| Slow Moving Flag | Select | Convert to Select, add options after import: "Yes", "No" |
| Unrecorded Purchases | Number | Convert to Number |
| Unrecorded Issues | Number | Convert to Number |
| Investigation Notes | Text | Leave as Text |
| Adjustment Entry | Text | Leave as Text |
| Adjustment Date | Date | Convert to Date |
| Approved By | Text | Leave as Text |
| Counted By | Text | Leave as Text |
| Verified By | Text | Leave as Text |
| Count Frequency | Select | Convert to Select, add options after import: "Monthly", "Quarterly", "Half-Yearly", "Annual" |
| Status | Select | Convert to Select, add options after import: "Not started", "In progress", "Blocked", "Done", "Cancelled" |
| Notes | Text | Leave as Text |
| Inventory Reconciliation ID | Text (preserve source ID) | Keep imported IDs as Text; optionally add a separate Unique ID property |
```

## Field Reference

| # | Field | Type | SQL | JSON Schema | Notion | CSV example |
|---:|---|---|---|---|---|---|
| 1 | Reconciliation Number | `text` | `VARCHAR(255)` | `string` | Title | `REC-EXAMPLE-001` |
| 2 | Count Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-15` |
| 3 | Item Code | `text` | `VARCHAR(255)` | `string` | Text | `ITEM-EXAMPLE-001` |
| 4 | Item Name | `text` | `VARCHAR(255)` | `string` | Text | `Example Item A` |
| 5 | Category | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Raw Material` |
| 6 | UOM | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Nos` |
| 7 | Location/Warehouse | `text` | `VARCHAR(255)` | `string` | Text | `Example Store` |
| 8 | Book Quantity | `number` | `NUMERIC` | `number` | Number | `10` |
| 9 | Physical Quantity | `number` | `NUMERIC` | `number` | Number | `8` |
| 10 | Variance Quantity | `number` | `NUMERIC` | `number` | Number | `-2` |
| 11 | Unit Rate | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `1.00` |
| 12 | Variance Value | `currency` | `NUMERIC(14,2)` | `number` | Number (format: currency) | `-2.00` |
| 13 | Variance Reason | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Damage` |
| 14 | Damaged Quantity | `number` | `NUMERIC` | `number` | Number | `1` |
| 15 | Expired Quantity | `number` | `NUMERIC` | `number` | Number | `1` |
| 16 | Slow Moving Flag | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `No` |
| 17 | Unrecorded Purchases | `number` | `NUMERIC` | `number` | Number | `1` |
| 18 | Unrecorded Issues | `number` | `NUMERIC` | `number` | Number | `1` |
| 19 | Investigation Notes | `long_text` | `TEXT` | `string` | Text | `Illustrative row only - placeholder quantities that show the shape of the record and are not a real count or a real finding.` |
| 20 | Adjustment Entry | `text` | `VARCHAR(255)` | `string` | Text | `ADJ-EXAMPLE-001` |
| 21 | Adjustment Date | `date` | `DATE` | `string, format: date` | Date | `2026-01-16` |
| 22 | Approved By | `text` | `VARCHAR(255)` | `string` | Text | `Example Approver` |
| 23 | Counted By | `text` | `VARCHAR(255)` | `string` | Text | `Example Counter` |
| 24 | Verified By | `text` | `VARCHAR(255)` | `string` | Text | `Example Verifier` |
| 25 | Count Frequency | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Monthly` |
| 26 | Status | `select` | `VARCHAR(100)` | `string` | Select (add options after import) | `Done` |
| 27 | Notes | `long_text` | `TEXT` | `string` | Text | `Illustrative row only - delete this row before use.` |
| 28 | Inventory Reconciliation ID | `id` | `SERIAL PRIMARY KEY` | `integer` | Text (preserve source ID) | `(blank)` |

Quantities are `number`, money is `currency` with no currency symbol in the cell, and dates
are ISO `YYYY-MM-DD` in real date fields. Round once, at the end, and say so.

`Status` carries the module's status set. A record must not be `Done` while a required check
fails: a variance with no investigated reason, an adjustment with no named approver, or a
missing unit all hold it at `In progress` or `Blocked`.


See the [Select Options](references/select-options.md) reference for the full guidance.

## Examples

**Prompt**

```
Our godown stock and the books never match and nobody can say why.
```

**Context first** - one question per message, nothing already answered:

> **Q:** How many items do you hold, and when did you last count them physically?
> **A:** 20 to 50.
>
> **Q:** What do you hold - raw materials, finished goods, consumables, or a mix?
> **A:** Mix.
>
> **Q:** How many stock locations or warehouses do you have?
> **A:** 1.
>
> **Q:** Do you want a full physical count of all items, or a cycle count of selected items?
> **A:** Yes.
>
> **Q:** Which do you mean: **full count of all items** or **cycle count of selected items**?
> **A:** Full count.
>
> **Q:** Who counts the stock?
> **A:** Storekeeper.
>
> **Q:** Who verifies the storekeeper's count?
> **A:** Manager.
>
> **Q:** Who approves a stock adjustment after a variance is investigated?
> **A:** Manager.

Recorded: `counted_by` is Storekeeper, `verified_by` is Manager, `approved_by` is Manager -
three separate answers to three separate questions, and the last one was not inferred from
the second. The bare `Yes` was not a choice, so it was re-asked. The last physical count date
is still `Unknown`, because nobody supplied it.

**Recommended next step** - offered, not built:

> One reconciliation record per item counted, carrying the book quantity, the physical quantity, the variance, the reason and the authorised adjustment, with the count sheet filed against the same record.
>
> Workflow: Count planned → Items counted → Compared with books → Variance investigated → Adjustment authorised → Adjustment booked → Reconciliation filed
>
> Want me to build the CSV, SQL DDL, JSON Schema and Notion mapping?


See the [Best Practices](references/best-practices.md) reference for the full guidance.

## Limitations

- Empty template only. It does not count stock, value inventory, change stock, or post
  journal entries.
- The variance arithmetic can be done by hand or by the accounting package. What this
  records is the count, the difference and the authorisation - not the conclusion about
  what caused the shrinkage.
- It cannot tell theft from a mis-pick from an unrecorded issue. That determination is
  made by a person who knows the operation, and this record only carries the reason they
  gave. It does not decide whether a discrepancy is theft, misconduct or error.
- It does not design the valuation method, the reorder point or the costing policy, and it
  states no tax treatment.
- It does not post entries, change inventory, or run commands or call external APIs.
- Select options are a starting set. Rename them to match how the business talks.
- No automation, reminders or sync. Those need the integration layer.
- Human review remains required for investigations, adjustments, legal, tax and disciplinary
  matters before this drives any real decision.


See the [Security & Safety Notes](references/security-safety-notes.md) reference for the full guidance.

