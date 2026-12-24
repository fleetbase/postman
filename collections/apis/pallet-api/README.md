# Pallet API Collection

Reference collection for the Fleetbase Pallet consumable API — inventory and warehouse management.

## Variables

- `base_url`
- `namespace` (`v1`)
- `api_prefix` (`pallet`)
- `api_key`

## Auth

Requests inherit bearer token authentication from the collection. The middleware behind these
routes is named `AuthenticateOnceWithBasicAuth` but reads `Authorization: Bearer`, so HTTP basic
auth will not authenticate. Store real API keys locally or in Postman Vault.

## Coverage

The editable Postman Local Mode collection lives at `postman/collections/Fleetbase Pallet API`.
It uses `api_prefix=pallet` and `namespace=v1`, so URLs resolve as
`{{base_url}}/{{api_prefix}}/{{namespace}}/...`.

Thirteen resources: products, product variants, suppliers, warehouses, warehouse zones, bin
locations, inventory, stock adjustments, purchase orders, sales orders, stock transfers, batches
and audits.

## Running in order

The folders are ordered so a full run builds its own records: products, a supplier and warehouses
come first and their public ids are captured into environment variables, then zones and bins, then
opening stock, then the orders and transfers that move it. Order line ids are captured too, for the
receive and fulfill requests.

The Cleanup folder deletes everything at the end. Pallet refuses to delete a product or warehouse
that still holds stock, so it takes the stock off first. The quantities in those requests follow
from the earlier folders: change one and the other has to change with it.

## Conventions worth knowing

- Records are addressed by public id, and related records are sent and returned as public ids.
- List filters that name another record (`product`, `supplier`, `warehouse`, `zone`) do not accept
  public ids. The one exception is `warehouse` on List Products.
- `PATCH` works on every URL that accepts `PUT`, and does the same thing.
- Errors are `{"error": "..."}`. A failed validation is a 422.

## What the API will not do

Four resources deliberately refuse writes, so there are no requests here for them:

- stock levels have no create, update or delete: stock follows from operations
- adjustments cannot be updated or deleted: correcting one means making another
- batches are read-only: a batch is produced by receiving stock
- audit entries are read-only: they are written by the system

Transfers have no update and no settable status, only the transition endpoints. The lines of a
purchase or sales order cannot be changed once it is created, and no order or transfer line can name
a product variant.
