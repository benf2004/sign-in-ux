# Sign-in and signup pre-launch checklist

Use this to review an app’s sign-in experience. Give a launch recommendation for the tested scope. The review does not authorize deployment.

## Set up the run

1. Record the build, environment, target browsers and devices. Identify supported methods, entry points, account types, required checks and expected destinations from the app and its configuration.
2. Use authorized test accounts and test inboxes. Prefer an isolated environment. Use two distinct test profiles for account switching and conflicts. Avoid changing real accounts, messaging customers or repeatedly triggering a rate limit.
3. Run the applicable checks. Track each ID in a working copy or report. Leave this template unchanged. Split mixed results by scenario, method or platform. Continue independent checks if one path is blocked.

**Pass** means you observed the expected result. **Fail** means you observed a mismatch. **Blocked** means you could not verify it. **N/A** means the product does not offer that path or it falls outside the agreed scope. Give a reason for each gap or exclusion.

Label evidence as live test, simulation or inspection. A mock can verify a UI transition. Delivery, provider behavior and device prompts need separate evidence. Check the resulting account, session or saved method where relevant. A success message alone cannot establish that the change took effect.

## 1. Entry and return

- [ ] **E1 · Start from a real task.** Open a protected page, invitation or checkout while signed out. Complete sign-in. The correct account returns to the intended destination after all required checks. A new visit opens a sensible default.
- [ ] **E2 · Choose a method.** Check the available choices against product policy. A remembered preference keeps alternatives reachable. A known workspace uses its required route. Typing an email reveals no private account details.
- [ ] **E3 · Sign out and switch.** Sign out, use Back, reload and sign in as the second test user. The previous user’s private content and pending actions stay inaccessible.
- [ ] **E4 · Session expires.** Use an expired test session during a task. The app offers sign-in, keeps safe progress where possible and resumes without a redirect loop or duplicate action.
- [ ] **E5 · Release configuration.** Check the intended release settings and a test handoff. Provider callbacks and email links return to the expected app and domain for that environment. The release UI contains no demo credentials, placeholder links or test controls.

## 2. Email, password and recovery

- [ ] **P1 · Returning user.** Email and password appear together with “Forgot password?” and one “Sign in” action. Test a typo, a wrong password, then success. Split email out only for required routing. Extra verification appears only when challenged.
- [ ] **P2 · Verify email, step 1 of 2.** Enter an address and use the delivered code or link. Try an invalid or expired one first. Stay on step 1 with retry, resend when allowed and “Change email”. Password creation stays unavailable until verification succeeds.
- [ ] **P3 · Create password, step 2 of 2.** Check the verified address and requirements. Type a password and change the email. The password clears and step 1 resumes. Verify the new address, create the account once, then sign out and sign back in.
- [ ] **P4 · Email links.** Check the sender, purpose and destination in the test inbox. Open the link in the supported browser or app. Expired or already used links offer a fresh start without granting access.
- [ ] **P5 · Password reset.** Follow “Forgot password?” through [recovery](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html). Public responses stay neutral. Confirm the new password works, the old one fails and the used reset link cannot change it again.

## 3. Social sign-in and linking

Use [Social signup and account linking](social-and-linking.md) for provider-specific decisions. Repeat the handoff for each enabled provider.

- [ ] **S1 · New and returning users.** Start from the shared provider button. A new user confirms before creation and supplies only missing required details. A linked user skips signup. Verify the resulting profile and any invitation or approval restrictions.
- [ ] **S2 · Cancel or switch.** Cancel the provider prompt, then choose another account. Retry works. No abandoned callback changes the selected user or creates an unintended profile.
- [ ] **S3 · Matching email.** Try password first, then social, and the reverse. Matching email alone grants no access. Confirm control of the existing account and the new identity before linking. Adding a password requires authenticated access or approved recovery.
- [ ] **S4 · Manage methods.** Try linking during sign-in and in settings. Declining leaves methods unchanged. After confirmation, sign in both ways and verify the same profile. A credential owned by another profile never silently merges data. Unlinking preserves a usable sign-in route.

## 4. Passkeys and extra verification

Use [Passkeys and recovery](passkeys.md) to distinguish the roles the service supports.

- [ ] **K1 · Enroll.** Test first setup and adding a passkey in settings. Cancel and retry. Only optional setup offers “Not now”. A saved passkey appears in settings and works on the next sign-in.
- [ ] **K2 · Primary sign-in.** Use a passkey without a redundant password prompt. Cancel or try a device without a matching credential. Focus returns to a useful choice without repeatedly opening the prompt.
- [ ] **K3 · Required check.** For each supported second factor, cancel or let the challenge expire. Access stays pending. Retry or choose a permitted alternative. Success completes only the intended account or action.
- [ ] **K4 · Manage passkeys.** Try renaming and removing a passkey. If removal would leave no usable route, the app must require a replacement first. Test a fresh sign-in with the replacement and confirm the revoked passkey no longer works.
- [ ] **K5 · Lost device.** Simulate a missing credential. Try another available device or the approved recovery path. Confirm the person can regain access, replace the credential and review sessions without silently skipping required checks.

## 5. Interruptions and accessibility

- [ ] **U1 · Slow or failed request.** Simulate delay and connection loss. Submit twice and retry. Progress is clear, controls recover and only one intended operation completes.
- [ ] **U2 · Change direction.** Use Back or Change during a pending request. Finish the earlier attempt in a fixture. A late result cannot advance the new attempt. Safe details survive and abandoned secrets are cleared.
- [ ] **U3 · Keyboard and screen reader.** Complete a path without a pointer. Check labels, tab order, visible focus, Enter, error announcements and focus after each transition. Hidden fields never block submission.
- [ ] **U4 · Mobile and autofill.** Check a narrow screen with the keyboard open, enlarged text and reduced motion. Keep actions reachable. Try a password manager, show/hide and [pasting a complete code](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html).
- [ ] **U5 · Privacy.** Check visible errors and available test logs or analytics. They expose no passwords, codes, session tokens or full recovery links. Redact secrets and personal data from evidence.

## Report and retest

Lead with one recommendation for the tested build and scope. Apply the project’s release criteria. Use the first matching result below.

- **Hold** if a launch blocker was observed, such as access to the wrong account, skipped verification, lockout, exposed secrets or a broken required journey.
- **Verification incomplete** if a required check lacks evidence. Name what would resolve it.
- **Ready** when every required check passes and no blockers remain. List any nonblocking follow-ups.

| ID and environment | Result | Evidence or reproduction | Next action |
| --- | --- | --- | --- |
| P2 · mobile web | Pass | Simulation · wrong code kept step 1 active | None for the simulated state |
| P2 · test inbox | Blocked | No access to delivery logs or inbox | Verify receipt and open the link on a test device |

Replace the example rows with actual results. Include impact, expected versus observed behavior and a concrete next step for failures. If fixes are in scope, retest the failed path and its nearest working alternative. Preserve unresolved findings and distinguish what still needs a device or provider.
