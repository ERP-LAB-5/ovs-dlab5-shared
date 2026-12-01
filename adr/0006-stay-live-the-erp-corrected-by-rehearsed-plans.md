# ADR-0006: Stay live: the ERP corrected by rehearsed plans, orders by an isolated connector

Status: **Accepted**

## Context

The first release took a shop live: the catalogue from the ERP (Odoo) to the shop (Shopify), by
plans a person approved. Staying live asks for more. Every day, product data in the ERP needs
correcting, and orders taken in the shop must reach the ERP for invoices and accounting.

Until now OntoVibeShift never changed the ERP. A gap was raised as a finding, and it stayed open
until someone closed it by hand. An ERP sandbox, a copy of production, now lets a change be tried
before it reaches the master. The shop has no such copy.

## Decision

- **The ERP is corrected by rehearsed plans.** OntoVibeShift may correct product data (names,
  attribute values, a product's type, a priced variant, weights, pictures). It does this only by a
  plan a person approved, and the same plan runs on the sandbox first. It never changes prices,
  customers, orders, invoices, stock or accounting. It archives and never deletes. Every plan keeps
  the values it replaced, so it can be undone.
- **The sandbox is for rehearsal only.** The production ERP is the master and the only system the
  twin describes. A live read is of production unless it names the sandbox. The sandbox also holds
  customer data, so the rule against reading customer data covers it too.
- **The shop has no second copy.** A shop plan is checked by its dry run, approved, run, and read
  back.
- **Orders go through an order connector, isolated from the AI.** It is built on the twin's
  mappings and is deterministic. No chat or agent can start it, stop it or change it. Its mappings
  change only by a rehearsed plan. Customer data passes through it and never lands in the twin. The
  AI sees only its health.
- **The rules live in the twin.** Each decision is a design decision in the organization's twin, and
  it supersedes the one it replaces. claude.ai reads them before it shapes anything.

The decisions in detail are ovs-dlab5-net's ADR-0044 and ADR-0045.

## Consequences

- A product data gap becomes a plan, not a finding left open. A gap the rules exclude, a price for
  instance, is still a finding for Business.
- An ERP connection has a role, master or rehearsal, and a workspace may hold one of each.
- The order connector is a new component with its own key, and it needs its own security review
  before production.
