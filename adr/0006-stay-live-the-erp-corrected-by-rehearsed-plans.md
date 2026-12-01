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

## How the order connector is built

From patterns that are long proven, not from a ready-made connector:

- **A translator over a canonical model.** The twin is the model, and its mappings name their
  transforms from a closed list.
- **An idempotent receiver.** The inbox keeps one row per topic and order. The ERP order carries an
  external id, so a replay finds it instead of making a second one.
- **Webhooks plus reconciliation.** The shop can deliver an event twice, out of order, or not at
  all. A scheduled query of what changed since the last run fills the gaps.
- **A dead-letter queue.** A lasting failure stops before anything is half-written, and becomes a
  finding with its diagnosis. A person decides the fix, and the replay goes through the same inbox.

Before production, a spike against the ERP sandbox must pass nine tests: duplicates, out-of-order
events, a missed webhook, a crash mid-write, an unknown product, VAT per market, no customer data in
the twin, a refused call from the chat, and a burst of orders.

## Diagrams

- [The order connector: a paid order from the shop to the ERP](../diagrams/order-connector.html): How a paid order travels from the shop's webhook through the inbox, the translator and the ERP writer, how the reconciler catches what a webhook missed, and why a second delivery or a replay never makes a second order.
- [One order event, and every way it can fail](../diagrams/order-event.html): The states of one order event: received, stored, translated, written and read back on its own; a passing failure retried with back-off; a lasting one stopped as a dead letter and raised as a finding, for a person to fix and replay, or close.
