# maverick-installer

Public installer + release artifact mirror for `Qubit-Capital/maverick`.

The **source** repo is private. This repo hosts only the **shipped installer and binaries** so teammates can install with zero auth:

```
curl -fsSL https://github.com/kagrawal29/maverick-installer/releases/latest/download/install.sh | bash
```

The binaries carry embedded team credentials scoped to **read-only** via the bolt-proxy layer on pulse-server — safe to distribute.
