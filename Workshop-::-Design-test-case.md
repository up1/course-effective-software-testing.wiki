## Requirements :: Free delivery
```
Free delivery is offered to VIP customers once they purchase a certain number of books.

Free delivery is not offered to regular customers or VIP customers buying anything else than books.

Given that the minimum number of books to get free delivery is five.
```

## Mermaid diagram
```mermaid

flowchart TD
    Start([Start: Customer Purchase]) --> CheckCustomer{Is customer<br/>a VIP?}
    
    CheckCustomer -->|No| RegularCustomer[Regular Customer]
    RegularCustomer --> NoFreeDelivery1[No Free Delivery]
    NoFreeDelivery1 --> End([End])
    
    CheckCustomer -->|Yes| CheckProduct{Is purchase<br/>books only?}
    
    CheckProduct -->|No| OtherProducts[Purchasing non-book items]
    OtherProducts --> NoFreeDelivery2[No Free Delivery]
    NoFreeDelivery2 --> End
    
    CheckProduct -->|Yes| CheckQuantity{Number of books<br/>≥ 5?}
    
    CheckQuantity -->|No| LessThanFive[Less than 5 books]
    LessThanFive --> NoFreeDelivery3[No Free Delivery]
    NoFreeDelivery3 --> End
    
    CheckQuantity -->|Yes| FiveOrMore[5 or more books]
    FiveOrMore --> FreeDelivery[Free Delivery Offered]
    FreeDelivery --> End

```

## From AI
```
As expert QA, try to design and generate test cases in table format from requirements in below

1. Free delivery is offered to VIP customers once they purchase a certain number of books.
2. Free delivery is not offered to regular customers 
3. Free delivery is not VIP customers buying anything else than books.
4. Given that the minimum number of books to get free delivery is five.
```


TC ID | Title | Precondition | Steps | Test data (cart contents) | Expected result | Priority | Notes
-- | -- | -- | -- | -- | -- | -- | --
TC001 | VIP buys exactly minimum number of books | Customer is VIP | 1. Log in as VIP. 2. Add 5 books. 3. Go to checkout. | 5 × Book (any SKUs) | Free delivery offered. (meets minimum = 5 and VIP) | High | Boundary: exactly minimum.
TC002 | VIP buys less than minimum books | Customer is VIP | 1. Log in as VIP. 2. Add 4 books. 3. Checkout. | 4 × Book | Free delivery not offered. (below minimum) | High | Boundary: just below min.
TC003 | VIP buys more than minimum books | Customer is VIP | 1. Log in as VIP. 2. Add 6 books. 3. Checkout. | 6 × Book | Free delivery offered. | High | Tests > minimum.
TC004 | Regular customer buys exactly minimum books | Customer is Regular (non-VIP) | 1. Log in as Regular. 2. Add 5 books. 3. Checkout. | 5 × Book | Free delivery not offered. (regulars not eligible) | High | Confirms VIP-only rule.
TC005 | VIP buys mixed items where books count meets minimum | Customer is VIP | 1. Log in as VIP. 2. Add 5 books + other items. 3. Checkout. | 5 × Book, 2 × Accessory | Free delivery offered. (books ≥5 and VIP) | High | Ensure non-book items don't disqualify if books count OK.
TC006 | VIP buys non-book items only | Customer is VIP | 1. Log in as VIP. 2. Add 5 non-book items. 3. Checkout. | 5 × Toy (non-book) | Free delivery not offered. (not books) | High | Verifies requirement #3.
TC007 | Regular buys mixed items with books ≥5 | Customer is Regular | 1. Log in as Regular. 2. Add 5 books + other items. 3. Checkout. | 5 × Book, 1 × Pen | Free delivery not offered. (regular only) | High | Ensures VIP flag matters more than cart content.
TC008 | VIP with 0 items | Customer is VIP | 1. Log in as VIP. 2. Cart empty. 3. Go to checkout. | (empty cart) | Free delivery not offered. | Medium | Edge case: empty cart.
TC009 | VIP buys fractional/invalid quantity (API) | Customer is VIP | 1. Call API to add 4.5 or -1 books. 2. Checkout | 4.5 × Book (or -1) | System rejects invalid quantity (400) or treats as error; no free delivery. | Medium | API validation; ensures invalid quantities handled.
TC010 | VIP status missing/expired at checkout | User token not VIP | 1. Login with user whose VIP expired. 2. Add 5 books. 3. Checkout. | 5 × Book | Free delivery not offered. (VIP status must be valid) | High | Tests membership validity check.
TC011 | Multiple shipments: books across split shipments | Customer is VIP | 1. Log in as VIP. 2. Add items that force split shipment: 3 books warehouse A + 2 books warehouse B. 3. Checkout. | 3 × Book (WH-A), 2 × Book (WH-B) | Free delivery offered (total books =5) OR policy-dependent—if policy requires per-shipment count then could be not offered. Expectation: Free delivery offered if system sums cart across shipments. | Medium | Clarify business rule: total across shipments or per-shipment?
TC012 | Guest (not logged in) attempts to get free delivery | Not logged in (guest) | 1. As guest, add 5 books. 2. Checkout/enter address. | 5 × Book | Free delivery not offered (guest treated as regular) OR prompt to log in to verify VIP. | Medium | Tests guest handling and prompts to login for VIP benefits.
