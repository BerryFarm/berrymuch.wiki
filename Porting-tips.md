# Porting tips

Porting software to the BlackBerry QNX is a fun, at least that's what we think.

1. Expect that the first build of your beloved POSIX-compatible program will fail
  * Embrace it, this is a cool opportunity to learn something new
3. Use the source, Luke. See how the other [Berrymuch ports](https://github.com/berryamin/berrymuch/tree/master/ports) work and the patches they bring.
4. You can find a lot of cross-compilation wisdom in the [Termux Packages repo](https://github.com/termux/termux-packages/tree/master/packages). Despite being Android-specific it has a lot of useful nuggets you can apply for Berrymuch.
5. Some good QNX-specific patches can be found in the RIM's [pkgsrc repo](https://community.qnx.com/sf/projects/pkgsrc/)
  * Some 6000 packages were ported to QNX i386 [back in 2012](ftp://ftp.netbsd.org/pub/pkgsrc/packages/QNX/i386/6.5.0_head_20110826)!