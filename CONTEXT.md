# SCOS Ordering

Ordering SCOS devices from warehouse stock for delivery to a destination.

## Language

**Product**:
A device model offered for ordering, such as the SCOS Station P1 Pro, with its own unit price and unit weight. Every product shares the same volume discount tiers, shipping rate and shipping-cost limit. Every product in the catalog can be ordered; a product can only be withheld from new orders by having no warehouse inventory.
_Avoid_: Item, SKU (when meaning the product itself)

**Destination**:
The delivery location specified by latitude and longitude.

**Warehouse Inventory**:
The quantity of each product currently available for new orders at a warehouse. A warehouse that does not carry a product has none of it available.

**Order Request**:
A requested quantity of one product and a delivery destination expressed as latitude and longitude. An order request never mixes products.

**Order Estimate**:
An assessment of an order request using currently available stock, including its prices, shipping cost, and validity. It does not reserve inventory or guarantee acceptance at submission.
_Avoid_: Guaranteed quote, reservation

**Order**:
An accepted request with an order number and amounts determined at submission. Acceptance consumes the required warehouse stock in full.

**Merchandise Subtotal**:
The requested quantity multiplied by the product's unit price, before discounts and shipping.

**Volume Discount**:
The reduction applied to the entire merchandise subtotal using the highest quantity tier the order qualifies for. Splitting fulfillment across warehouses does not change the tier.

**Discounted Merchandise Total**:
The merchandise subtotal after the volume discount, excluding shipping. This is the basis for the 15% shipping-cost limit.

**Shipping Cost**:
The delivery charge for fulfilling the entire requested quantity from available warehouses.

**Order Total**:
The discounted merchandise total plus shipping cost.
_Avoid_: Total price (without specifying whether shipping is included)

**Insufficient Stock**:
A condition in which total available warehouse inventory of the requested product cannot fulfill the requested quantity. Such a request cannot become an order; partial fulfillment is not offered.

**Warehouse Allocation**:
The quantity of the requested product assigned to a particular warehouse to fulfill an order request.

**Shipping Plan**:
A collection of warehouse allocations fulfilling the entire requested quantity at the lowest shipping cost under the challenge's distance-based rate.
