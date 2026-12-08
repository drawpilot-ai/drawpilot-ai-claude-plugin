<!-- Generated from conformance/cases/order-integration.ga by bin/rails plugin:build. Edit the source, not this copy. -->
# Order integration

An example of DrawPilot diagram source (`.ga`).

```ga
diagram "Order integration" grid 13x7

zone onprem "On-premises" 0,0 4x7 color=slate {
  node erp sys   "SAP ERP"          1,1 2x1
  node db  db    "Orders DB"        1,3
  node ftp ext   "SFTP drop"        2,5
}

zone azure "Azure" 5,0 6x7 color=blue {
  node web app "Webshop" 3,0
  zone int "Integration VNet" 0,2 6x3 color=violet {
    node apim gw    "API Management" 0,1
    node sb   queue "Service Bus"    2,1
    node fn   fn    "Order sync"     4,1
  }
  node mon app "Monitoring" 1,6
}

node cust user "Customer"   12,0
node crm  saas "Salesforce" 12,3

cust -> web  "HTTPS"
web  -> apim "REST"
apim -> sb   "publish" async
sb   -> fn   "trigger" async
fn   -> erp  "IDoc"
fn   -> crm  "upsert account"
erp  -> db   "JDBC"
ftp  -> fn   "nightly file" batch
fn   -- mon  "logs" async
```
