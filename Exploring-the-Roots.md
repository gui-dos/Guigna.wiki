## Apple Documentation

## man

https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/
http://www.mactech.com/articles/mactech/Vol.24/24.09/WritingHelpforman/index.html

`man mdoc`

`man groff_main`

`x-man-page://man`

[OpenDarwin HOWTOs](http://docs.huihoo.com/darwin/opendarwin/articles/index.html)

## Property lists

### plutil

`plutil -convert [xml1|binary1|json] -o - filename`

`plutil -p filename`

### /usr/libexec/PlistBuddy


## Packages - Archives

### pkgutil

`/var/db/receipts`

`/Library/Receipts/InstallHistory.plist`

Keys: `date`, `displayName`, `displayVersion`, `packageIdentifiers`, `processName` (`OS X Installer`, `softwareupdated`, `[Ii]nstaller`, `storeagent`)