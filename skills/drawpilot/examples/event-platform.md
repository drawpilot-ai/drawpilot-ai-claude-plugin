<!-- Generated from conformance/cases/event-platform.ga by bin/rails plugin:build. Edit the source, not this copy. -->
# Event platform

An example of DrawPilot diagram source (`.ga`).

```ga
diagram "Event-driven platform" grid 11x6

node mobile user "Mobile app" 0,1
node partner ext "Partner API" 0,4

zone cloud "Cloud" 2,0 7x6 color=blue {
  node edge gw "Edge gateway" 0,1
  zone core "Core services" 2,0 5x3 color=teal {
    node orders service "Orders" 0,1
    node bus topic "Event bus" 2,1
    node billing service "Billing" 4,0
    node ship service "Shipping" 4,2
  }
  zone data "Data" 2,4 5x2 color=green {
    node odb db "Orders DB" 0,0
    node lake store "Data lake" 3,0 2x1
  }
}

node bank ext "Payment provider" 10,0
node carrier ext "Carrier" 10,2

mobile  -> edge "HTTPS"
partner -> edge "REST" e:s
edge    -> orders
orders  -> bus "OrderPlaced" async
bus     -> billing async
bus     -> ship async
orders  -> odb "SQL" s:n
bus     -> lake "stream" batch s:n
billing -> bank "charge"
ship    -> carrier "book"
```
