---
name: sign-in-ux
description: Design, implement or review user-facing login and signup flows. Use for sign-in UX pre-launch checks, step-by-step authentication, social sign-in, account linking, passkey setup and management, verification or recovery. Skip backend-only authentication work.
---

# Sign-in UX

**Give the person one clear task at a time.** Choosing how to sign in is one task. Show the fields for the chosen method only when needed. Keep the surrounding layout steady so the person can follow what changed.

## Choose the path

Trace the entry point, supported methods, provider responses and intended destination. Reuse the app’s components and authentication service. Keep its invitation, consent, approval and verification requirements intact. Flag any missing capability that affects the requested experience.

- Honor a required method or a trusted invitation first. Skip questions already answered by the entry point.
- When the product can safely remember a preference, make that method easy to reuse. Otherwise show a short set of eligible choices. Keep alternatives reachable. Never reveal an account’s methods from a typed email.
- For **social signup or account linking**, read [Social sign-in and linking](references/social-and-linking.md). Share a provider entry point, confirm new accounts and verify both identities before linking. Offer linking during sign-in and in settings. A matching email alone never authorizes a link.
- For **passkeys**, read [Passkeys and recovery](references/passkeys.md). Distinguish creating a passkey, using it to sign in and using it for an additional check. Follow the service’s actual challenge and completion state.

## Reveal the next task

Choose steps that reflect a decision, a verification or a useful grouping of fields. Keep small related inputs together when autofill can complete them in one action. Defer optional profile details. Put consent beside the action it authorizes.

| Situation | First task | What follows |
| --- | --- | --- |
| Password sign-in | Show email and password together with “Forgot password?” and one “Sign in” button. | Submit both fields once. Ask for additional verification only if the service requires it. |
| Email and password signup | **Step 1 of 2 · Verify email.** Enter the address and verify it by code or link. Offer “Change email”. | **Step 2 of 2 · Create password.** Once the service confirms verification, show the verified address, password field, requirements and “Create account”. |
| Email link | Explain whether opening it creates an account. Offer “Send link”. | Show where to look, how to change the address and how to request a fresh link if it expires. Preserve the destination across the handoff. |

For sign-in, use a separate email screen only when the address determines the required method, such as routing a work domain to single sign-on. Avoid an account lookup just to drive a transition. Explain format errors precisely and keep [credential errors](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#authentication-and-error-messages) neutral.

For signup, keep code entry or the link handoff within step 1. If a code or link is invalid or expired, stay on that step and offer a retry or resend. Changing the address at either step clears the password and resets verification. Verify the new address before continuing.

## Keep each step usable

- Use a descriptive heading, visible labels and a clear primary action. Name consequences such as “Send code”. Reserve “Continue” for navigation or a shared provider entry. Show [step counts](https://www.w3.org/WAI/tutorials/forms/multi-page/) only for fixed paths. Identify the current step for assistive technology.
- Move focus to the new heading or field. Exclude inactive inputs from tab order and validation. Support Enter, visible focus, reduced motion and a reachable submit button with the mobile keyboard open.
- Use native controls and stable field names. On the web, keep the [username in the password form](https://www.chromium.org/developers/design-documents/form-styles-that-chromium-understands/) with `autocomplete="username"`, even across steps. Use `current-password` for sign-in and `new-password` for creation or reset. Offer a labeled show/hide control. Allow password managers and paste.
- For codes, prefer one text field with `autocomplete="one-time-code"` and [full-code paste](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html). Use numeric input mode only for digits. Explain where to find the code. Offer resend only for delivered codes, respecting cooldowns.
- Show pending status, prevent duplicate submissions and announce errors near the relevant field. Preserve safe input on retry. Back or Change restores editable details. Discard old secrets and challenges when switching identities. Ignore late responses from abandoned attempts.
- Keep secrets out of logs and persistent UI state. Resume the validated destination only when the service confirms sign-in and all required checks are complete.

## Verify the experience

For a pre-launch review or before calling an authentication flow launch-ready, work through the [pre-launch checklist](references/pre-launch-checklist.md). Record evidence, gaps and a readiness recommendation. For a focused change, run the checks that cover the affected paths.

Exercise the applicable paths with fixtures or a test provider. Try a typo, Back, duplicate submission, cancellation, retry and success. Check keyboard focus, autofill, paste and a narrow screen. Report what you verified and which behaviors still need a real device or provider.
