`dot.rs` supports for not only *nix platform (e.g. Linux, Mac OS X) but also Windows.

Notice that a non-elevated user may be prohibited to create symbolic links for security reasons.
If you are logged in as an administrator (belong to the group `Administrators`), you may asked if you want to elevate to administrator from UAC.

If you are a standard user, you should has the `SeCreateSymbolicLinkPrivilege` to create symbolic links.
`dot.rs` checks whether the process can retrieve the privilege before all operations, when subcommand `link` is given.
If you has MSYS2 toolchain, you could retrieve the privilege by using `editrights` as follows:

```shell-session
$ pacman -S --noconfirm mingw-w64-x86_64-editrights
$ editrights -u <username> -a SeCreateSymbolicLinkPrivilege
$ editrights -u <username> -l
SeCreateSymbolicLInkPrivilege
```