# When the App Won’t Launch

  In short, macOS Gatekeeper reviews every new app and blocks anything it sees as “unidentified.” It’s a normal security layer—don’t panic. The steps below
  show how to run Mos on your machine (you’ll need the Terminal).

  > **What is Gatekeeper?**
  > Gatekeeper debuted alongside OS X 10.8 Mountain Lion in 2012. Apple introduced three trust levels: Mac App Store only, Mac App Store + identified
  developers (those who pay $99/year for a Developer ID certificate), and “Anywhere.” Anything outside the first two buckets is labelled “unidentified” and
  requires extra confirmation from the user.
  > In macOS 10.15 Catalina (2019), Apple added notarization on top of signatures—Developer ID apps must pass notarization to launch without warnings. Apple
  also hides the “Anywhere” toggle by default.
  > Developers without a paid account can only ship unsigned builds and ask users to override Gatekeeper. In other words, since 2012 Gatekeeper has treated “no
  paid certificate” as “unverified source,” and subsequent releases tightened the screws without changing that core logic.

  ---

  ## Scenario 1: “The application can’t be opened”

  ![app-cant-open](https://github.com/user-attachments/assets/11965fa0-c62e-4bd3-b175-383ebf191b90)

  This happens because the bundle still carries a revoked signature. Re-sign it locally with an ad-hoc (certificate-free) signature:

  ```bash
  # Assuming Mos lives in /Applications
  codesign --force --deep --sign - /Applications/Mos.app

  If that succeeds, macOS usually moves on to the next Gatekeeper prompt (😤).

  ———

  ## Scenario 2: “Unable to verify the app for malicious software”

  malware-warning

  Gatekeeper flags anything downloaded from the internet by attaching a com.apple.quarantine attribute. Use one of the following:

  ### Option 1: Approve it in System Settings

  Follow Apple’s official doc: https://support.apple.com/guide/mac-help/mh40616/mac (https://support.apple.com/guide/mac-help/mh40616/mac)

  ### Option 2: Remove the quarantine flag via Terminal

  # Assuming Mos lives in /Applications
  xattr -dr com.apple.quarantine /Applications/Mos.app

  Once the quarantine attribute is gone, Gatekeeper treats the app as a local build.

  ### Option 3: Lower Gatekeeper’s security level (not recommended)

  Since macOS 10.15, the “Anywhere” option is hidden. You can temporarily disable Gatekeeper:

  sudo spctl --master-disable

  When you’re done, re-enable it:

  sudo spctl --master-enable

  If you’re still unsure about the prebuilt binary, you’re welcome to audit or compile the code yourself—we appreciate contributions.

  ———

  # Mos Launches but Doesn’t Work / Accessibility Access Fails

  After updating Mos, re-signing it, moving it, or upgrading macOS, you might see Mos listed under Accessibility but the toggle has no effect. That’s how the
  TCC (Transparency, Consent, and Control) database works.

  > What is TCC?
  > System permissions are tracked in the TCC database. Each entry matches on bundle identifier, path, and code-signing requirement. When any of those change—
  > new build, new path, new signature—the system treats it as a different app, so the old grant stops working even though you still see it in the UI.

  ### Option 1: Re-authorize via System Settings

  1. Quit Mos.
  2. Open System Settings → Privacy & Security → Accessibility.
  3. Unlock, select Mos, click the minus (-) button to remove it.
  4. Add /Applications/Mos.app again and enable the switch.

  ### Option 2: Reset via Terminal

  # Clears Mos from the Accessibility permission list
  tccutil reset Accessibility com.caldis.Mos

  After the reset, relaunch Mos and follow the prompts.