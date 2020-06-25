# Bounded context: Order-Taking  

## Workflow: "Place order"  
```
   triggered by:
      "Order form received" event
   primary input:
      An order form from a customer
   other input:
      Design Team
   output events:
      "Order Placed" event
   side-effects:
      An acknowledgment is sent to the customer,
      along with the placed order
```

# Bounded context: Field Administration

## Workflow: "Issue Task"
```
   triggered by:
      "Order Placed" event
   primary input:
      An order from the Order-taking dept.
   other input:
      Product Development Team
   output events:
      "Craftwork Completed" event
   side-effects:
      An notification is sent to the shipping and billing depts.
```