# Series for Rust with Pip

This repository publishes the tutorial series that the Rust with Pip app offers. The app reads `catalog.json` from this repository's Pages site, and downloads each series from its release here.

Every file is signed with the author's minisign key. The app installs a series only when the package's signature and the catalog's both check out against this key:

```text
RWSDsDs9rLNZhTZODXD3fJWh9PTRZokbupWsfcS57QO9OjLpmq5WoOxp
```
