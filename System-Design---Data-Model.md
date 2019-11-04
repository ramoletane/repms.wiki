# Data Model
![Class Diagram](https://user-images.githubusercontent.com/10499101/67679566-08d18100-f992-11e9-9479-1a050018fc1b.png)
# ERPNext Mapping
| Data Model Object   | ERPNext Document Type                     |
|---------------------|-------------------------------------------|
| Property            | Assets: Asset Location                    |
| Rental Unit         | Stock: Item ↔ Assets: Asset               |
| Tenant              | Selling: Customer                         |
| Lease               | Selling: Quotation ↔ Selling: Sales Order |
| Deposit             | Accounts: Sales Invoice Payment           |
| Invoice             | Accounts: Sales Invoice                   |
| Payment             | Accounts: Sales Invoice Payment           |
| Maintenance Request | Assets: Asset Maintenance Task            |
| Work Order          | Assets: Asset Repair                      |