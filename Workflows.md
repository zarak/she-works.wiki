# Bounded context: Order-Taking  

### Workflow: "Place order"  
`   triggered by:  `
      `"Order form received" event (when Quote is not checked)  `
   `primary input:  `
      `An order form  `
   `other input:  `
      `Product catalog  `
   `output events:  `
      `"Order Placed" event  `
   `side-effects:  `
      `An acknowledgment is sent to the customer,  `
      `along with the placed order`
