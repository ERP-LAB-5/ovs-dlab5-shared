# ADR-0007: Scenes are composed on the edge, art is placed and never generated

Status: **Proposed**

## Context

A shop sells through its pictures. Owners want their products shown in a setting: a cushion on a
garden bench or by a pool, a print on a living-room wall. AI tools generate such scenes. They paint a
new world around the product and relight it. That is fine for a plain product, but it looks
artificial, and it changes a product's colours.

For art, the picture is the product. A buyer has to see the real work: its colours, its detail and
its size. A generated or relit picture misrepresents the work, and so the artist.

The media library is already the master of pictures for both the ERP and the shop. Its files are
content-addressed, and pictures reach either system only by an approved plan. The question is where
scenes are made, and whether they make the backend heavier.

## Decision

- **Art is placed, never generated.** A scene for an artwork is a composite. The work is placed in
  perspective, at its true size, onto a real scene photo, photographed or licensed. Each scene photo
  has its placement areas and their size marked once. A drawn shadow is added. The work's own pixels
  stay exactly as in its master picture. The same scene gives the same result for every work, so a
  collection looks like one photo shoot.
- **Generated scenes are for other products only.** They come first from an existing service
  (Photoroom), reused rather than built. Either the owner exports from the service's app into the
  photo folder, or the edge calls the service with the shop's own key. That key stays on the edge,
  and the cloud never holds it.
- **Every scene is a proposal.** It is a new file, marked as composed or generated, and linked to its
  master. It reaches the ERP or the shop only by an approved plan.
- **Scenes are made on the edge, and the cloud stays one backend.** The cloud keeps its present job:
  the content-addressed store and the approved picture plans. No new backend stack and no image
  processing in the cloud, so deploying the cloud does not get slower.
- **The compositor is a module of the edge**, beside its media catalog, its look-alike search and its
  picture check. It uses Pillow and numpy, which the edge already uses: a perspective transform to
  place the work and a blurred mask for the shadow. A background cut-out, needed for generated product
  scenes only, is an open model run through onnxruntime. It is fetched and checked by its SHA-256,
  like the edge's other models.
- **One module, extracted when a second user exists.** The same placing serves family pictures, for
  example a print shown on your own wall before you order it. When the family media library's edge
  takes it up, the compositor moves into a package both edges share. Until then, it stays in one
  place.

## The edge on Windows, macOS and Linux

The edge stays a Python application. Everything it needs has ready-built packages for Windows,
macOS (Intel and Apple silicon) and Linux. Each system already has a launcher.

- **Install with uv.** One command installs a released version, and it fetches a matching Python by
  itself. The owner does not install Python. The Python version is pinned, because the inference
  runtime publishes its packages for a new Python only after a delay.
- **No shell scripts on the way.** Model fetching moves from a bash script into the edge itself, so
  it runs the same on Windows.
- **A packaged app later, if it is needed.** If owners who never use a terminal need one, a packaged
  app follows. It brings code signing on macOS and Windows, with their yearly costs.

## Consequences

- A product's pictures can be of three kinds: the original, a placed scene and a generated scene.
  The library records which kind each is, and the shop never shows a generated picture of an artwork.
- A shop needs a small set of real scene photos before art can be placed. Taking or buying them is a
  one-time cost.
- The cloud's deployment does not change. The edge gains a module and a model download.
