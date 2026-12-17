# Procurement & Inventory Management in SAP S/4HANA Cloud (Procure-to-Pay)

**Author:** Tsebaot, Logistics and Supply Chain Management, Addis Ababa University
**Tool:** SAP S/4HANA Cloud Public Edition (free trial, model company *Velotics Inc.*)
**Date:** 16 December 2026

## Project summary

I acted as a procurement and inventory officer at Velotics Inc., a bicycle manufacturer. The company planned to assemble **50,000 Cruise Bikes (MZ-FG-C900)**, so I compared the raw material stock with the need, bought the shortage from a supplier, received the goods, and posted the supplier invoice. I completed the full **procure-to-pay (P2P)** cycle in SAP and checked every step.

## Business scenario

Each Cruise Bike needs one frame, one brake set, and two wheels (from the bill of materials). Stock was checked in plant 1710 (storage location 171A).

| Material | Description | Need for 50,000 bikes | Stock before | Shortage ordered |
|---|---|---|---|---|
| MZ-RM-C900-01 | Frame 900 | 50,000 | 41,635 | 8,365 |
| MZ-RM-C900-04 | Wheels-900 | 100,000 | 83,186 | 16,814 |
| MZ-RM-C900-06 | Brakes-900 | 50,000 | 41,593 | 8,407 |

## Process followed

1. **Stock check:** reviewed unrestricted-use stock for the raw materials in plant 1710.
2. **Demand vs. stock analysis:** calculated the shortage for the three materials above.
3. **Purchase order (PO 4500069943):** created a standard PO to supplier USSU-VSF01 (purchasing org 1710). The PO was released automatically after saving.
4. **Goods receipt (material document 5000070517):** posted the receipt against the PO. SAP updated stock and created the accounting entry automatically.
5. **Supplier invoice (5105669756/2026):** posted the invoice against the PO. SAP matched it to the PO and goods receipt (three-way match). The PO status shows **fully invoiced**.

| Item | Net price (USD per piece) | Quantity |
|---|---|---|
| MZ-RM-C900-01 | 110.00 | 8,365 |
| MZ-RM-C900-04 | 8.50 | 16,814 |
| MZ-RM-C900-06 | 15.50 | 8,407 |

**PO net value: 1,193,377.50 USD.** Payment terms of the supplier: 0002 (14 days 2%, 30 net).

## Screenshots

| File | What it shows |
|---|---|
| `screenshots/01_stock_app_empty.png` | Stock app before entering data |
| `screenshots/02_stock_before_purchase.png` | Stock before the purchase |
| `screenshots/03_purchase_order.png` | Saved purchase order |
| `screenshots/03b_po_released.png` | PO with Released status |
| `screenshots/04_goods_receipt.png` | Goods receipt and document flow |
| `screenshots/05_stock_after_purchase.png` | Stock after the receipt |
| `screenshots/06_supplier_invoice.png` | Posted supplier invoice |
| `screenshots/07_po_history.png` | PO status details (fully invoiced) |

## What I learned

- **Document chain:** PO, material document, accounting document, and invoice are linked. One warehouse posting updates stock and finance at the same time.
- **Three-way match:** SAP compares the PO, the goods receipt, and the invoice before payment, which prevents paying for goods that were not ordered or received.
- **Price control:** SAP warned that my first prices were far above the standard cost. I corrected them to realistic levels. The effective price also reflected the 2% early-payment discount in the supplier's payment terms.
- **Approval control:** the PO went through an approval step (automatic release in the trial). In a real company, a PO of this value would need manager approval.
- **Segregation of duties:** in the trial, one user performed every role. In a real company, purchasing, the warehouse, and accounts payable are separate people.

## Limitations and assumptions

- The trial has **no purchase requisition creation app**, so I created the PO directly.
- There were **no saved price agreements** for these materials, so unit prices were entered manually as assumptions.
- The trial does not allow creating master data, so I used the sample suppliers and materials.
- The trial system is **shared**, so total stock also reflects other users' postings. My goods receipt is verified by material document 5000070517, not by the stock total.
- During invoicing, SAP showed an informational message about delivery costs. No delivery costs applied, and the invoice posted successfully.

## Possible next steps

- Add the outbound side: customer sales order, delivery, and billing using this stock.
- Calculate KPIs such as order cycle time and stock coverage.
- Record the payment run with the 2% early-payment discount.

## Skills shown

Purchase order management, goods receipt, invoice verification (three-way match), inventory control, demand vs. stock analysis, ERP document flow, SAP S/4HANA navigation.
