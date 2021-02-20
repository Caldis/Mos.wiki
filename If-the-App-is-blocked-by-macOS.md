Since we currently have no additional requirements to join the Apple Developer Program, the packages currently released on Github Release are not signed (notarized)

Therefore, in newer versions of macOS, it is normal for the built-in Gatekeeper feature (also known as the File Quarantine feature) to block the execution of applications.

To solve this problem, we provide here a few possible secure solutions for you to execute Mos (Terminal required)


## Manually override the security settings and release the application

Please refer to the official guidelines
[https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac)


## Remove extended attributes from files to bypass Gatekeeper checks

In macOS, any app downloaded over the network will have an extended attribute called `com.apple.quarantine` added to it, which identifies the source and time of the file download.

In a terminal, go to the directory where Mos.app is located and enter the following code
```
xattr -d com.apple.quarantine Mos.app
```
To remove the `com.apple.quarantine` extension from the `Mos.app` file, then double-click to run the application directly


## Change Gatekeeper's inspection level

Under normal circumstances, macOS only allows the following types of apps to be executed directly
- Apps from the AppStore or
- Apps that have been signed by an Apple Developer Progam account

In earlier versions of macOS, you could set Gatekeeper directly to allow app installation from simply select `Anywhere` in `System Preferences/Security & Privacy`.

But in recent versions, this option is hidden, and you can only set Gatekeeper by typing the following code in the terminal
```
sudo spctl --master-disable
```
Now, Gatekeeper will not prevent any applications from running

If necessary, you can also restore the Gatekeeper settings by entering the following code in the terminal
```
sudo spctl --master-enable
```

---

If you are concerned about the security of the pre-compiled apps, we highly recommand you review the code and compile by yourself, and we are  welcome to contribute code !


## Associated Reading
https://support.apple.com/en-us/HT202491

https://eshop.macsales.com/blog/57866-how-to-work-with-and-around-gatekeeper

https://superuser.com/questions/28384/what-should-i-do-about-com-apple-quarantine