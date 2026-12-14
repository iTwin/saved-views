---
"@itwin/saved-views-react": minor
---

Add optional `seedViewState` setting to `createViewState` and `applySavedView`. When the provided `ViewState` matches the Saved View type (`SpatialViewState` for iTwin3d, `DrawingViewState` for iTwinDrawing, `SheetViewState` for iTwinSheet), it is used as the seed instead of querying the iModel for a default view, so callers can reuse an existing view or load the seed in parallel with fetching Saved View data. A seed of a different class, or one loaded from a different iModel, is ignored.
