# Passkeys and recovery

Determine what the app and device support, which account or action is being verified and what the authentication service still requires. A device that supports passkeys may have no saved credential for this account.

## Match the prompt to the task

| Role | What the person sees | What success means |
| --- | --- | --- |
| Primary sign-in | Offer passkey autofill or “Sign in with a passkey”. Ask for an identifier only if needed. | The service verifies the sign-in and returns the next required state. Skip a redundant password prompt. |
| Secondary factor | After the first method succeeds and the service asks for another check, explain “Use your passkey to finish signing in”. | Complete the pending check for the same account. Keep the session pending until the service approves. |
| Sensitive action | Name the change being authorized, such as removing a sign-in method. | Resume only the action and account that prompted verification. |
| Enrollment | Explain the benefit, identify the account and offer “Create a passkey”. | The service registers a new credential. Follow its separate decision on session or account status. |

Typing an email provides no proof of ownership. A passkey used next can still be the primary method. A [user-verified passkey can satisfy multiple factors](https://pages.nist.gov/800-63-4/sp800-63b/syncable/). Never infer completion or require a second prompt from the number of screens.

Use the system prompt. Avoid promising a fingerprint, face scan or a particular device. On the web, pair [conditional passkey autofill](https://web.dev/articles/passkey-form-autofill) with `autocomplete="username webauthn"` where supported. Keep other allowed actions usable while waiting. Cancel pending requests when switching methods and ignore late results.

## Setup and management

- Offer creation during signup when supported, or from [account settings](https://www.passkeycentral.org/design-user-journeys/required-patterns/create-view-and-manage-passkeys-in-account-settings). Keep optional enrollment skippable with “Not now”. If required, explain why and offer retry or approved help. Verify the current account before adding a credential.
- Check how the product authorizes the first passkey and replacements. Avoid asking someone to use a passkey they have yet to create. A failed sign-in alone must never authorize enrollment.
- Show success only after registration succeeds. When creation fails, preserve completed signup or sign-in progress. If the credential already exists, let the person use or manage it as the service permits.
- In settings, list recognizable labels, creation dates and last use where available. Allow adding, renaming and removing supported credentials. Require fresh verification for sensitive changes. Explain which credential is affected before confirming removal.
- Before revoking a passkey, check that another usable route satisfies the same access requirements. A password alone may be insufficient if the passkey is a required second factor. If removal would lock the person out, guide them through establishing a replacement first. Confirm server revocation without promising deletion from every device or password manager.

## Cancellation, lost devices and recovery

If the prompt closes without success, restore focus and offer “Try again”, “Use another device” or “Try another way” as supported. Avoid guessing whether a credential exists. Never reopen a cancelled prompt in a loop.

- **Primary sign-in cancelled.** Return to the method choice. Preserve safe input and the original destination.
- **Required check cancelled.** Stay on the pending check. Offer only alternatives allowed for it, or a way to abandon sign-in. Restart verification if the challenge expires.
- **Lost access.** Try another available passkey or approved method. If none works, offer the app’s [account recovery process](https://cheatsheetseries.owasp.org/cheatsheets/Passkey_Security_Cheat_Sheet.html). Never silently substitute a weaker check. After recovery, help the person register a replacement, revoke lost credentials and review active sessions.

Test the roles separately. Include a missing credential, cancellation, a change of device, an expired challenge and attempted removal of the last usable method. State which results were simulated.
