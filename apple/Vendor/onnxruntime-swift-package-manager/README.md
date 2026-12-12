# ONNX Runtime 1.24.2

A copy of `microsoft/onnxruntime-swift-package-manager` at tag 1.24.2 (revision
`b7fb7f7dea8a2469e6335d95a61b8f36d0dc83b2`), because Microsoft removed that
repository from GitHub in November 2026 and its download host stopped working.

- `objectivec/` is unmodified, minus the training API, tests and docs, which the
  original package excluded from the build too.
- `pod-archive-onnxruntime-c-1.24.2.zip` is Microsoft's own file. Its SHA-256 is
  the checksum their `Package.swift` published:
  `f7100a992d2a8135168c8afd831e6a58b465349101982aa58b3e11d36e600b54`
- The extensions product is left out; the app doesn't use it.

MIT licensed, see `LICENSE`.
