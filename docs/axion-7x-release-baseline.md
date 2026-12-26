# Axion Linux 7.x — release provenance baseline

## Scope

Read-only release inventory. This branch does not change runtime behavior, build inputs, signing, or boot images. The target remains the original Axion 2.9 kernel on Pixel 8a.

## Verified baseline

- FolkPatch upstream: LyraVoid/FolkPatch release 115478, commit `93ffffc95424d08d7d199ebac10d68a07f064808`.
- Uploaded APK: 18,889,252 bytes; SHA-256 `133b5abf92bf894f1cb51e3158e7472a5041080ba8397fa13b3547fc3c4d995d`, matching the upstream release asset digest. ZIP CRC test passed. Android signing certificate authenticity was not independently verified.
- The manager's two KernelPatch component version markers are both `0.14.0`. The Gradle source references upstream KernelPatch release downloads. A version label alone does not establish a native binary's source revision.
- Experimental KernelPatch repository: `yooshastan/KernelPatch`, branch `linux-7x-compat`, runtime baseline `f06338f4584fde1346fcf9a8a2e04481432e457c`; evidence checkpoint `1ee1a543c02182f22efb1635c83874ac6a9d68e5`.

| APK member | SHA-256 |
|---|---|
| `assets/kpimg` | `b3d6fc1db2e2b406a36877c90e8ee15306dab15ccf621b2ad72a7403d560a5d1` |
| `lib/arm64-v8a/libkptools.so` | `d6c5a439a4c22a653bd4aac515c1f2bbfdc1ce601a52fae526de7cf46d5661ff` |
| `lib/arm64-v8a/libkpatch.so` | `553643d12283baeb7d6edc198feadd4b2404c76ce5030baecafeb89636abeb5b` |

## Release gates

Record source revisions, native component digests, build tool versions, APK signing identity, and test results for every candidate. Separate manager-only testing from privileged runtime testing. Keep the working boot image and rollback available. The experimental runtime has not established effective CFI, SELinux enforcement, runtime memory permissions, or physical Android compatibility; it must not be integrated into a release candidate on this evidence. Exclude security-control bypass and concealment features from a security-qualified implementation. Do not treat successful APK compilation, image recognition, or virtual boot as proof of authorized administrative functionality.
