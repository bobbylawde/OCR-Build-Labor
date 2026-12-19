# OCR-Build-Labor

This repository is an isolated Windows build and evidence laboratory, not the
Kanzleisoftware application. Candidate binaries are never run or released by
the build workflow.

The OCR candidate build uses pinned public source trees and records source,
toolchain, linker, and static PE evidence. The Leptonica debug-only
`callSystemDebug` helper is patched in the ephemeral runner to reject shell
execution; the patch and before/after hashes are retained as artifacts. The
candidate gate requires CFG, ASLR, NX, a security cookie, no writable-executable
sections, no delay imports, and no direct process-creation imports. This is
static evidence only: dynamic loading, complete runtime dependency closure,
source trust, licensing, OCR quality, and production suitability remain
unverified. The engine is not executed, installed, or approved.