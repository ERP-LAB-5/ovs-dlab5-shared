# Roadmap

Where OntoVibeShift is heading: what is done, what is next, and what is only
an idea. Each step links to the decision behind it.

## Now: Rosetta (1.x), on ovs.dlab5.net

Rosetta takes a shop live: one truth in business words, the ERP's terms and the shop's, written through one path a person approves.

- A simpler cloud: proxy, gate and store, with one write path to Shopify
  ([ADR-0003](adr/0003-v1-the-cloud-is-proxy-gate-and-store.md)). Done on stage.
- Organizations over workspaces, with a shared second brain and one edge
  per organization ([ADR-0004](adr/0004-organizations-over-workspaces.md)).
  Done on stage.
- User stories, shaped in claude.ai and handed over through the cloud's MCP
  server, drawn by the edge on the Scenarios map
  ([ADR-0005](adr/0005-claude-ai-and-the-story-handoff.md)). Stories done on
  stage; the MCP server next.
- A security audit of the cloud's public surface, then the go-live: the
  pilot organization copied from stage to production with the same ids.
- Atelier's first release (0.2.0), the media assistant on a person's own
  computer. It shows the library as OntoVibeShift holds it, under the shop's
  file names, and the local pictures in the photo folders. It finds
  duplicates and look-alikes there. Their fingerprints stay on the computer,
  and Atelier never moves or deletes a photo. Scenes are not in it.

## Next

- Align the cloud and the edge with the D-LAB-5 templates
  ([ADR-0002](adr/0002-a-cloud-and-edge-product-on-the-templates.md)):
  1. both repositories load the d-lab-5 plugins and record their template;
  2. an edge links with the device flow;
  3. the cloud serves the edge API;
  4. the edge takes the edge layer.
- Diagrams of organizations, the single write path and the story handoff.

## Exo (2.0): stay live

Beyond the go-live: running the shop day after day, with the ERP, its sandbox and the shop
connected ([ADR-0006](adr/0006-stay-live-the-erp-corrected-by-rehearsed-plans.md)).

1. A connection has a role: master or rehearsal. A live read names the instance it reads, and
   reads production when it names none.
2. ERP corrections through a write contract: rehearsed on the sandbox, then run on production with
   the same plan, and undone by keeping the previous values.
3. claude.ai proposes a plan as a draft and follows it. A person still approves on the site.
4. Skills for routine work, served by the connector and reading the decisions first: a weekly
   operations report, onboarding a new design, turning a gap into a fix, drift and releases.
5. The order connector: deterministic, on the twin's mappings, with its health on Mission Control.
6. A diagram of the three systems, the twin beside the live graph, and the rehearsal path.
7. Scenes for products (D-18): generated scenes come from an existing service, reused rather than
   built. They arrive as app exports in the photo folder, or through the shop's own key, which stays
   on the edge. Each scene is a proposal, marked as generated and linked to its master picture.
8. Real rooms for art (D-19): an artwork is placed, never generated. It is put in perspective, at
   its true size, onto a real scene photo, with its pixels unchanged. This runs on the edge, so the
   cloud stays one backend
   ([ADR-0007](adr/0007-scenes-are-composed-on-the-edge.md)).
   Scenes come with Atelier's next release, redesigned, together with a
   local model that recognizes an artwork and proposes its first details.
   Until then, claude.ai and the site do not offer them.

Open: limited-edition counts need stock, which the shop does not track for migrated products.

## Later

- The lifecycle phase runners.
