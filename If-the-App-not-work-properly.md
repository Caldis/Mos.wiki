# Mos Launches but Doesn’t Work / Accessibility Access Fails

After updating Mos, re-signing it, moving it, or upgrading macOS, you might see Mos listed under Accessibility but the toggle has no effect. This is caused by a rule-match issue in the TCC database.

> <br><b>What is TCC?</b><br><br>The system tracks permissions through the TCC framework and database. Each entry matches the bundle identifier, path, code sign, and more.<br><br>When any of those attributes change—like a new build or a different location—the record no longer matches, so the UI may list the app but the authorization isn’t actually active.<br> 

### Option 1: Re-authorize via System Settings

1. Quit Mos.
2. Open System Settings → Privacy & Security → Accessibility.
3. Unlock, select Mos, click the minus (-) button to remove it.
4. Add /Applications/Mos.app again and enable the switch.

### Option 2: Reset via Terminal

```bash
# Clears Mos from the Accessibility permission list
tccutil reset Accessibility com.caldis.Mos
```

After the reset, relaunch Mos and follow the prompts.


---

# When the App Won’t Launch 

Generally the macOS Gatekeeper reviews every new app and blocks anything it sees as “unidentified.” It’s a normal security layer—don’t panic. The steps below show how to run Mos on your machine (you’ll need the Terminal). 

> Starting from [4.0.0-beta-20251105](https://github.com/Caldis/Mos/releases/tag/4.0.0-beta-1105), the application has been signed and notarized and will no longer be prompted as malware.

> <br><b>What is Gatekeeper?</b><br><br>Gatekeeper debuted with OS X 10.8 Mountain Lion in 2012. Apple split app sources into three bands: Mac App Store, identified developers (the $99/year Developer ID program), and Anywhere (most indie builds). Anything outside the first two buckets is treated as “Anywhere” so users must confirm manually.<br><br>In macOS 10.15 Catalina, Apple layered on [notarization](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution): even with a Developer ID certificate, you still need to pass Apple’s notarization service to launch without warnings. Around the same time, the “Anywhere” toggle was hidden, nudging developers toward the paid route.<br><br>Just like the [SmartScreen](https://learn.microsoft.com/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen) on Windows, if you don’t join the program, you can only ship unsigned builds and ask users to bypass Gatekeeper. Bottom line: since 2012, Gatekeeper has equated “no paid certificate” with “unverified source,” and later releases only tightened that posture.<br>&nbsp;

## Scenario 1: “The application can’t be opened”

<img width="372" height="304" alt="image" src="https://github.com/user-attachments/assets/b5abdd89-9451-4e0a-b835-6e532d05e172" />

This happens because the bundle still carries a revoked signature. Re-sign it locally with an ad-hoc (certificate-free) signature:

```bash
# Assuming Mos lives in /Applications
codesign --force --deep --sign - /Applications/Mos.app
```

If that succeeds, macOS usually moves on to the next Gatekeeper prompt (😤).

## Scenario 2: “Unable to verify the app for malicious software” malware-warning

<img width="372" height="380" alt="image" src="https://github.com/user-attachments/assets/8e1b9f78-e8a4-45f1-ac82-93135bbcf62f" />

Gatekeeper flags anything downloaded from the internet by attaching a com.apple.quarantine attribute. Use one of the following:

### Option 1: Approve it in System Settings

Follow Apple’s official doc: [https://support.apple.com/guide/mac-help/mh40616/mac](https://support.apple.com/guide/mac-help/mh40616/mac)

### Option 2: Remove the quarantine flag via Terminal

```bash
# Assuming Mos lives in /Applications
xattr -dr com.apple.quarantine /Applications/Mos.app
```

Once the quarantine attribute is gone, Gatekeeper treats the app as a local build.

### Option 3: Lower Gatekeeper’s security level (not recommended)

Since macOS 10.15, the “Anywhere” option is hidden. You can temporarily disable Gatekeeper:

```bash
sudo spctl --master-disable
```

When you’re done, re-enable it:

```bash
sudo spctl --master-enable
```

If you’re still unsure about the prebuilt binary, you’re welcome to audit or compile the code yourself—we appreciate contributions.
