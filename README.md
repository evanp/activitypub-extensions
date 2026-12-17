# ActivityPub Extensions

ActivityPub extension specifications by [Evan Prodromou](https://evanp.me/).

Read the [published specifications](https://evanp.github.io/activitypub-extensions/).

## Republished FEPs

The initial collection contains the 13 proposals that credit Evan Prodromou as
author on the `main` branch of the [FEP repository](https://codeberg.org/fediverse/fep),
at revision `a02fa86d3966e55e3dabe52c7e68a0bb78519292`.
Unsubmitted drafts on topic branches are excluded.

These documents are republished versions. The FEP repository remains their
primary home for revisions; synchronization is manual. Conversion to Bikeshed
preserves the technical content, examples, and supporting files. Each document
records its FEP number, source revision, authorship, upstream draft status,
and licensing. The existing HTTP Signatures reference in ActivityPoll is
resolved to its intended URL during conversion.

The repository may also contain original specifications in the future. Each
document should identify its own status, provenance, and license.

## Layout

Each specification lives in a directory named after its title, using lowercase
letters and hyphens. Its source is `index.bs`; images, JSON-LD contexts, and
editable diagrams live alongside it. Keep directory names stable after
publication, even if a title changes.

The root `index.html` is the publication's landing page. Generated specification
HTML is built by GitHub Actions and is not checked into the source branch.

## Building and publishing

The publication workflow uses [w3c/spec-prod](https://w3c.github.io/spec-prod/) to
build and validate every Bikeshed source on pull requests and pushes to `main`.
On a push to `main`, GitHub's Pages actions deploy the combined site after all
specifications pass validation. GitHub Pages must use **GitHub Actions** as its
publishing source. No personal access token is required by the workflow.

For local editing, [install Bikeshed](https://speced.github.io/bikeshed/#installing),
change to a specification's directory, and run `bikeshed --die-on=warning spec`.
This writes `index.html` alongside `index.bs`. Use the same Bikeshed major
version as `spec-prod` when checking compatibility.

The workflow discovers every `*/index.bs` source automatically. When adding a
specification, add a row to the root landing page. Link supporting files from
the document so `spec-prod` includes them in the published site.

## License

This repository and its published editions use the
[W3C Software and Document License (2023)](LICENSE).

The upstream FEP content remains available under its original
[CC0 1.0 Universal dedication](LICENSE-CC0). Each republished document preserves
that upstream notice and identifies its source revision.
