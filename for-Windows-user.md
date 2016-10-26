`dot.rs` supports for not only *nix platform (e.g. Linux, Mac OS X) but also Windows.

Notice that a non-elevated user may be prohibited to create symbolic links for security reasons.
If you are logged in as an administrator (belong to the group `Administrators`), you may asked from UAC whether you elevate to administrator.

If you are a standard user, `dot.rs` checks if the process can retrieve `SeCreateSymbolicLinkPrivilege` before creating symbolic links.
You should be enabled the privilege by using Cygwin/MSYS2's `editrights`, as follows:

```shell-session
$ pacman -S --noconfirm mingw-w64-x86_64-editrights
$ editrights -u <username> -a SeCreateSymbolicLinkPrivilege
$ editrights -u <username> -l
SeCreateSymbolicLInkPrivilege
```