# An Aparelho principal turns sync into a star, and its copy wins collisions

Sync started peer-to-peer: any device could pair with any other, and on a collision the change with the latest timestamp won, judged by each device's own clock. A computer can now be made the Aparelho principal; while one exists, every other device syncs only with it, joins only after the request is accepted on it (and the 6-digit code confirmed), and its copy is the reference. When a device sends an edit to a record that changed on the Aparelho principal after that device last fetched it, the edit is refused and the device is told, instead of comparing timestamps. Without an Aparelho principal the peer-to-peer mode keeps working, for businesses with phones only.

## Considered Options

- **Latest timestamp wins, judged by the Aparelho principal**: rejected because it still trusts phone clocks, and a phone back from a week offline could silently overwrite newer work.
- **Keep both versions and ask**: rejected as too much ceremony for a handful of devices where collisions are rare; new records never collide.

## Consequences

- A device can have edits that were not applied; it must show them rather than drop them silently.
