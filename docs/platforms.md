# web-ui: Platform support

**Repository type:** Web app and service.

React client and Express process. Browser and server support are separate; use the existing package metadata and validation workflow.

## Source of truth

- [package.json](../package.json)
- [README.md](../README.md)

Do not raise or lower minimum versions, add device families, or imply shipping support as part of a documentation-only change. Gate newer APIs by availability when needed and test a fallback on the oldest supported destination. Only mark an integration supported after checking the relevant target and runtime.
