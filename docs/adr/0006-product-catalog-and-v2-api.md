# Add a product catalog behind a v2 API; v1 stays pinned to the P1 Pro

Until now the system sold one product, the SCOS Station P1 Pro. Its price and weight were code constants, warehouse stock was a single count, and an Order recorded no product. The business now sells a second product, the SCOS Station P1 Lite. Products live in a database catalog identified by UUID. Stock is held per product per warehouse, and every Order references the product it was accepted for. The v1 request contract `{ quantity, latitude, longitude }` rejects unknown fields and is what the challenge's acceptance evidence runs against. So product selection is added as a new `/api/v2` rather than by changing v1.

Decisions:

- **One product per Order Request.** Mixed orders are out of scope. The Volume Discount, the 15% shipping-cost limit and the Shipping Plan keep their single-product meaning.
- **Shared commercial rules.** Every product uses the same volume discount tiers, shipping rate per kg·km and shipping-cost limit. Only unit price and unit weight vary by product. Unit prices are whole dollars, so pricing stays exact at cent scale without rounding.
- **The catalog lives in the database, identified by UUID.** Products are added by migration or seed. There is no administration API. Callers discover product IDs through `GET /api/v2/products`, which returns each product's ID, name and unit price. Stock is not included, because checking whether an order can be fulfilled is verification's job.
- **v1 means the P1 Pro, permanently.** The migration inserts the P1 Pro with a fixed, well-known UUID. v1 resolves to that constant, not to a lookup by name, so renaming the product never changes v1's behavior. Existing Orders and warehouse stock are backfilled to it. v1 is marked deprecated in OpenAPI but keeps working with no removal date.
- **v2 mirrors v1 and adds a required `product`.** Estimate, Order and rejection responses include the product's ID and name. Nothing else changes in v2.
- **Unknown products.** A `product` that is not a valid UUID is a 400 input error. A valid UUID that matches no product is a 422 `UNKNOWN_PRODUCT`. Neither changes inventory or Orders.
- **One submission key space across versions.** [ADR 0004](0004-deduplicate-accepted-orders.md)'s check for "the same inputs" now includes the product. Reusing a `submissionId` for a different product, including across v1 and v2, is a conflict. An identical repeat on either version returns the original Order.
- **No product status.** Every product in the catalog can be ordered. A product is withheld from new orders only by having no stock, which surfaces as Insufficient Stock.

## Considered options

- **Keep products as code constants.** Rejected. Stock and Orders need per-product rows in the database anyway, and a second source of truth for product identity would drift.
- **Readable product codes (`p1-lite`) instead of UUIDs.** Rejected in favour of matching how other entities are identified. The cost is that IDs are opaque, which is why the discovery endpoint exists.
- **An optional `product` on v1 that defaults to the P1 Pro.** Rejected. v1 rejects unknown fields by contract, and a separate version keeps the challenge's contract and evidence intact.

## Consequences

- Moving from a constant to data means the pricing and shipping domain services take a product's price and weight as input instead of importing them. The shared rate and limit remain constants.
- The inventory read model and the submission transaction's row locks become per product and per warehouse.
- The acceptance suite and the Postman collection need v2 coverage. v1 coverage stays unchanged as evidence that v1 still works.
