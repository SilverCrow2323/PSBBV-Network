# PSBBV Network Node Release Qualification

## Product boundary

Connectivity state and outbound client policy. The node must expose an explicit endpoint policy and never persist credentials or silently accept non-HTTPS provider URLs.

This is a separately versioned PSBBV capability node, not an independently installable Vita application. PSBBV Core owns discovery, trust, node activation and the combined VPK distribution contract.

## Automated acceptance

- Repository-specific node ID, name and category match the manifest.
- Manifest version and Core API version are explicit and compatible.
- Runtime remains built-in until a separately reviewed plugin ABI exists.
- Capability names stay within the node namespace, except explicitly shared Core capabilities.
- Capability and permission arrays are unique and bounded.
- The node remains marked planned until Core integration and device qualification are complete.
- The Core manifest schema snapshot is byte-identical to the pinned shared schema.

Run the node validation workflow and host tests from the repository root. A green manifest workflow is not a PS Vita runtime test.

## Integration acceptance

1. Core accepts the manifest without widening its permission set.
2. Missing, malformed, duplicated or incompatible metadata fails closed.
3. Core reports the node unavailable until its adapter is integrated.
4. Node failure does not corrupt Core preferences or prevent unrelated nodes from loading.
5. The node-specific behavior is exercised through Core's integration test harness.

## Vita acceptance

Record the PS Vita model, firmware, storage layout, PSBBV Core build and node manifest version. Verify startup, navigation, error handling, memory use and interaction with the actual Vita subsystem. Do not infer this from host CI.

## Release target and blockers

Target: a built-in node revision bundled with the next approved PSBBV Core VPK. No standalone node VPK or release tag is planned.

Blocked until Core integration tests pass and the physical Vita qualification record exists. Keep the node readiness field conservative; do not mark it ready merely because the manifest validates.
