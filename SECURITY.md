# Security policy

Marque verifies message signatures, recipient binding and freshness. It checks for replays through storage that the caller provides. A bug in signature recovery, JSON canonicalization or any of these checks is a security bug.

Report it through GitHub's private vulnerability reporting on this repository, or email contact@jackmorgan.xyz. Do not open a public issue for anything exploitable.

The caller owns key custody, identity mapping, address trust, action permissions, input size limits and atomic replay storage. A valid signature proves that the signer holds the key. It does not prove that the message is safe or authorized. The [security boundaries in the README](README.md#security-boundaries) describe the caller's part.
