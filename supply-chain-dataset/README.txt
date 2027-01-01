# Supply Chain & Logistics Intelligence — Power BI Dataset

This is a **synthetic, fictional dataset** created for portfolio and learning use. It does not represent a real company or actual business transactions.

## Files
- Orders.csv — one row per customer order
- OrderLines.csv — one row per order line; contains sales and cost amounts
- Products.csv — product attributes and supplier mapping
- Suppliers.csv — supplier attributes
- Warehouses.csv — warehouse locations and capacities
- Shipments.csv — shipment dates, methods, costs and delivery status
- InventorySnapshots.csv — monthly product-by-warehouse inventory snapshots
- PurchaseOrders.csv — supplier purchase order and receiving performance

## Suggested model relationships
- Orders[OrderID] 1:* OrderLines[OrderID]
- Orders[OrderID] 1:1 Shipments[OrderID] (or 1:* if you later add split shipments)
- Products[ProductID] 1:* OrderLines[ProductID]
- Products[ProductID] 1:* InventorySnapshots[ProductID]
- Products[ProductID] 1:* PurchaseOrders[ProductID]
- Suppliers[SupplierID] 1:* Products[SupplierID]
- Suppliers[SupplierID] 1:* PurchaseOrders[SupplierID]
- Warehouses[WarehouseID] 1:* Orders[WarehouseID]
- Warehouses[WarehouseID] 1:* InventorySnapshots[WarehouseID]
- Warehouses[WarehouseID] 1:* PurchaseOrders[WarehouseID]

## Important modelling note
Create a proper Date table in Power BI and relate it to the relevant date columns. Since Orders, Shipments, PurchaseOrders and InventorySnapshots have different date roles, use separate role-playing date tables or inactive relationships with USERELATIONSHIP as appropriate. Avoid creating ambiguous many-to-many relationships.

## Data notes
- The reporting period is 2025.
- ShipmentStatus includes Delivered, In Transit and Cancelled.
- ActualDeliveryDate is blank for non-delivered shipments.
- DelayDays is blank for non-delivered shipments.
- InventorySnapshots has monthly snapshots for each product and warehouse.
- All amounts are fictional numeric values in generic currency units; label the report as illustrative and do not imply INR.
