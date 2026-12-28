# Verification and limitations

[← Back to README](../README.md)

- **Autopilot:** Hardware import, profile assignment, naming and Entra join verified. Intune MDM enrollment did not complete. The later manual MDM enrollment returned `0x80180024`; the VM was retired from the local lab rather than reset.
- **Teams:** Support restored access through Edge workaround; the Chrome fault remained open.
- **ITIL:** Linked problem and change records were not shown as resolved in latest evidence.
- **Offboarding:** Cloud admin actions recorded; interactive blocked-sign-in test was not completed. On-premises AD offboarding and physical asset collection excluded from final scope.
- **Asset management:** Excel asset register AST-001 was demonstrated during laptop provisioning (IT-2), not as a separate final scenario.
- **Lab architecture:** Local AD and cloud Entra exercises used separate identities; no Entra Connect synchronization was implemented.
- **Publication privacy:** Redact screenshots before publishing. Full tenant IDs, email addresses, internal user data, device serials and any access or recovery material should not be public unless intentionally approved. Git history retains committed file versions; never publish a secret and rely on a later deletion to erase it.
