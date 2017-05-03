## Apple Documentation

[Mac Technology Overview [ADC]](https://developer.apple.com/library/mac/documentation/MacOSX/Conceptual/OSX_Technology_Overview/)

[Apple Open Source](http://opensource.apple.com)

[Summary of Open Source projects used by Apple](http://www.apple.com/opensource/)

`open ~/Library/Developer/Shared/Documentation/DocSets/com.apple.adc.documentation.docset/Contents/Resources/Documents/ `

[Retired Documents Library](https://developer.apple.com/legacy/library/navigation/)

### man

[Mac OS X Manual Pages online](https://developer.apple.com/legacy/library/documentation/Darwin/Reference/ManPages/)

[_Writing Help for man - Learn how to write, install and test man help files on Mac OS X_
 [MacTech]](http://www.mactech.com/articles/mactech/Vol.24/24.09/WritingHelpforman/index.html)

`man mdoc`

`man groff_main`

`x-man-page://man`

## macOS History

- Pascal, HyperCard, MacApp
- A/UX
- OPENSTEP For Mach, Display PostScript, NSDataLink
- PowerPC, CHRP, Taligent, Kaleida, BeOS
- MkLinux
- Newton, Dylan
- Copland, NuKernel, OpenDoc, QuickDraw GX, QuickDraw 3D
  [[Apple Copland Reference Documentation](http://www.pagetable.com/?p=211)]
- Rhapsody, Yellow Box / Blue Box / Red Box
- Carbon
  [[Inside Macintosh Volumes](http://hampa.ch/pub/software/MacOS/Doc/Inside%20Macintosh/)]
- OpenDarwin, DarwinPorts
  [[OpenDarwin HOWTOs mirror](http://docs.huihoo.com/darwin/opendarwin/articles/index.html)]

## Property lists

### plutil

`plutil -convert [xml1|binary1|json] -o - filename`

`plutil -p filename`

### /usr/libexec/PlistBuddy


## Packages - Archives

`/var/db/receipts`

`/Library/Receipts/InstallHistory.plist`  
keys: `date`, `displayName`, `displayVersion`, `packageIdentifiers`, `processName` (`OS X Installer`, `softwareupdated`, `[Ii]nstaller`, `storeagent`)

### pax

### lsbom

### xar

### pkgutil

**com.apple.pkg.Essentials**


## Extended Attributes - Spotlight

`ls -l@`

`xattr -l`

**com.apple.FinderInfo**

**com.apple.quarantine**

**com.apple.metadata:kMDItemWhereFroms**

**com.apple.metadata:kMDItemDownloadedDate**

`xattr -p com.apple.metadata:kMDItemDownloadedDate filename | xxd -r -p | plutil -convert xml1 - -o -
`

`mdimport -A` list all attributes

## Teminal - BASH

[Shell Scripting Primer  [ADC]](https://developer.apple.com/library/mac/documentation/OpenSource/Conceptual/ShellScripting/)

[Advanced Bash-Scripting Guide  [LDP]](http://www.tldp.org/LDP/abs/html/)

`bind '"\e[A": history-search-backward'`

`bind '"\e[B": history-search-forward’`