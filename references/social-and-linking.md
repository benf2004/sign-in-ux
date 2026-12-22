# Social signup and account linking

Use the authentication service’s confirmed identity and account state. Check when the service creates an account, whether it already links identities and which linking operations it supports. Keep the user’s intended task through redirects, cancellation and verification.

## One entry, different outcomes

Use one “Continue with [provider]” action per supported provider for both signup and sign-in. Use the provider’s approved control, label and branding. Let the person switch accounts if the wrong one is selected. A provider prompt authorizes the handoff. The app still needs to determine which outcome applies.

| Confirmed outcome | Next screen or action |
| --- | --- |
| Identity already linked | Continue any required verification, then return to the original task. Skip signup and linking prompts. |
| New identity eligible for signup | Show the selected identity, ask only for missing required details and consent, then offer “Create account” and “Use another account”. Wait for confirmation before creating the account. |
| Potential match with an existing account | Pause creation. Use the supported linking flow below. |
| Invitation or approval required | Enforce the existing gate and show the next permitted action. Distinguish a submitted application from access granted. |
| Cancelled or unsuccessful handoff | Return to a usable choice with retry and alternatives. Discard the abandoned attempt. |

If the provider automatically creates an account on return, put an explicit confirmation **before** starting that operation. If identity review before creation is impossible, flag the limitation and explain what support is needed. Never present a completed signup as a pending choice.

## Same email, different sign-in method

**An email match is a clue, never permission to link.** Even a verified email can change. Use the service’s stable provider identity, such as [issuer and subject in OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability). A missing or masked address is not proof of a new account. Avoid probing for accounts or disclosing registered methods on a public form.

- **Password first, social next.** When the provider confirms a conflict that can be resolved during sign-in, offer “To connect this sign-in method, sign in the way you usually do.” Authenticate the existing account, including required extra checks. Verify the selected social identity in the same linking attempt. Show which identity will gain access, then offer “Link account” and “Not now”.
- **Social first, password next.** Keep public signup responses neutral. Offer sign-in or approved recovery. Once authenticated, offer “Add a password” if permitted. Verify the address as required. Never set a password on an existing profile from a signed-out signup form.
- **From settings.** List confirmed methods and supported additions. Require recent authentication for sensitive changes. Verify the new method and ask for confirmation. Show success and notify the owner after the service saves the change. Before unlinking, ensure another usable way back in remains.
- **Two existing profiles.** Stop linking if the credential belongs to another profile. Use a separate merge process or support route that verifies ownership and explains what happens to data and permissions. Never silently combine, overwrite or delete profiles.

If the service hides matches, keep a general sign-in option and let authenticated users add methods in settings. If the service already linked the identity, show the actual result. Flag incompatible automatic linking policies instead of recreating them in the UI.

Check that cancellation or a failed check leaves existing methods unchanged. A stale callback must never link to a different signed-in account. Follow the service’s [secure linking rules](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#secure-federated-account-linking).
