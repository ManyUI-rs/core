# ManyUI-rs Local UI core

Status: **documentation-only initial repository**. This is a proposed component of the ManyUI-rs umbrella, not a release or an implemented migration from ConsoleHub.

The intended local UI core owns the product-independent session, presentation state and versioned protocol. Applications supply their engine and depend on a pinned core; the renderer never executes machine operations. Any relationship to the generic `manyui-rs` toolkit remains subject to review and coordination.

Future work must preserve existing `installer/1` messages and behavior, local socket peer checks and the separate ownership of secrets, authentication and authorization.

The shared [specification](../specification) records the current architecture and the open convergence decision. Ownership, extraction, product wiring and compatibility are subject to coordination with the affected product owners. Nothing here changes the current Installer or product installations.

Licence: MIT; see [LICENSE](LICENSE).
