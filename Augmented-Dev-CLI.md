This is just a dump of ideas implemented and pending.

## Automatic publishing

Basic rudimentary automatic publishing is implemented. It reads metadata to declare that are the private and public crates, orders them based on the internal dependency graph and then bumps and publishes crates after running a couple of checks.