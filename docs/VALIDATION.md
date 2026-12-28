
# Verification and Limitations

[← Back to README](../README.md)

| Component | Status | Verification / Limitations |
|---|---|---|
| Windows Autopilot | Partially completed | Device registration, profile assignment, naming and Entra join succeeded. Intune MDM enrollment failed with `0x80180024`. |
| Microsoft Teams | Workaround applied | Camera functionality restored through Microsoft Edge. The Chrome-specific issue remained unresolved. |
| ITIL Problem & Change Management | Open | Problem and change records were created, but final resolution was not verified. |
| Employee Offboarding | Completed with limitations | Cloud account disabled, sessions revoked and group membership updated. Interactive blocked-sign-in testing was not performed. |
| Asset Management | Completed | Excel asset register `AST-001` demonstrated during laptop provisioning (IT-2). |
| Hybrid Identity | Not implemented | On-premises Active Directory and Microsoft Entra ID were managed separately without directory synchronization. |
