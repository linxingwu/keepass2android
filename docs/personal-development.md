# KP2A Personal — v0.1

Preserve upstream main; develop on personal/dev. No production vaults, master passwords, private keys or OAuth secrets in Git or CI.

## Source findings
- AutofillServiceBase.OnFillRequest registers SaveInfo only for packages outside CompatBrowsers. Browser saving is deliberately excluded upstream; investigate compatibility-mode lifecycle and trusted origins before changing this guard.
- OnSaveRequest returns without completing the callback when no structure is available, and ParseForSave runs outside the exception handler. Fix these callback paths first.
- KP2A and KeePassium share KPEX_PASSKEY_PRIVATE_KEY_PEM, CREDENTIAL_ID, USER_HANDLE, RELYING_PARTY and USERNAME field names. Verify encoding, signing and origin validation with synthetic credentials before changing crypto.
- Existing Windows CI uses .NET 9, JDK 17 and native/Java dependency builds. Reuse upstream CI rather than the older Linux .NET 8 instructions.

## Acceptance
1. Open KDBX3/4 test copies and preserve unknown fields.
2. Native app and trusted browser login: offer save after manual entry; cancellation does not write; existing account update preserves passkey fields.
3. Reject mismatched app/domain origins; never log credentials.
4. KeePassium-created passkey authenticates on Android and vice versa; wrong RP and credential ID are rejected.
5. Google Drive read/write with independent OAuth identity; offline edits and conflicting remote edits must not silently overwrite data.
6. Independent package/signing identity before installing alongside upstream. CI APKs are test-only until verified.

## Order
Baseline build; autofill callback fixes and regression tests; browser save investigation; passkey interop tests; independent packaging and Drive OAuth; device acceptance.
