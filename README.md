# Scoop bucket for InferMesh

[InferMesh](https://github.com/will-bates11/infermesh) is a peer-to-peer mesh
that routes LLM requests across your machines behind one OpenAI-compatible API.

```powershell
scoop bucket add infermesh https://github.com/will-bates11/scoop-infermesh
scoop install infermesh
```

Upgrade with `scoop update infermesh`. A binary installed this way does not
update itself: `infermesh self-update` refuses and points back here.

The manifest installs the prebuilt Windows x86_64 binary from the matching
GitHub release.
