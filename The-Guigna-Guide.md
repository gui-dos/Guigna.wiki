### Guides ###

[MacPorts Guide](http://guide.macports.org)

[Homebrew Wiki](https://github.com/mxcl/homebrew/wiki)

[The pkgsrc guide](http://www.netbsd.org/docs/pkgsrc/)

[Fink User's Guide](http://www.finkproject.org/doc/users-guide/)



### Comparison ###

|MacPorts              |Homebrew             |Fink                        |pkgsrc                            |
|----------------------|---------------------|----------------------------|----------------------------------|
|`/opt/local`          |`/usr/local`         |`/sw`                       |`/usr/pkg`                        | 
|`port selfupdate`     |`brew update`        |`fink selfupdate`           |`cd /usr/pkgsrc; cvs update -dP`  |           
|`port list`           |`brew search`        |`fink list`                 |                                  |
|`port installed`      |`brew list`          |`fink list --installed`     |`pkg_info -a`                     |
|`port outdated`       |`brew outdated`      |`fink list --outdated`      |                                  |
|`port install pkg`    |`brew install pkg`   |`fink install pkg`          |`cd /usr/pkgsrc/cat/pkg; bmake`   |
|`port uninstall pkg`  |`brew remove pkg`    |`fink remove pkg`           |`pkg_delete pkg`                  |
|`port clean --all pkg`|`brew cleanup pkg`   |`fink purge pkg`            |`bmake clean; bmake clean-depends`|                           
|`port upgrade pkg`    |`brew upgrade pkg`   |`fink update-all`           |                                  |
|`port info pkg`       |`brew info pkg`      |`fink info pkg`             |                                  |
|`port contents pkg`   |`brew list pkg`      |`fink dumpinfo pkg`         |`pkg_info -L pkg`                 |
|`port deps pkg`       |`brew deps pkg`      |`fink show-deps pkg`        |`pkg_info -n pkg`                 |
|`port dependents pkg` |`brew uses pkg`      |                            |`pkg_info -r pkg`                 |
