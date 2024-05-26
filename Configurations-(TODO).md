Currently configurations are fixed and cannot be configured within some configuration file. Configurability is yet to be implemented. The fields that should be configurable include but are not limited to:
- JVM heap size
- Max number of concurrent client connections
- Netty server configurations
- Max key and value sizes
- Runtime defaults (e.g. whether to enable snapshots by default)
- Whether to store values on-heap or off-heap by default
- Specifying the directory to save snapshots to for a stash.

The above are just a few to name, and many other configurations should be made configurable in a future update.