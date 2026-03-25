# ratbox-services 1.2.4 (Updated)

IRC services package for ircd-ratbox networks.

## Changes from stock 1.2.4

### Build fixes for modern compilers (GCC 10+)

- **Removed `__inline` from `string_to_array()` and `string_to_array_delim()`** in `src/tools.c` and `include/tools.h` — modern GCC does not export inline functions the same way, causing undefined reference errors at link time.

- **Added `-fcommon` to CFLAGS** in `src/Makefile` — GCC 10+ defaults to `-fno-common`, which causes multiple definition errors for globals declared in headers.

No protocol or logic changes were made. These are strictly build compatibility fixes.

## Building

```bash
./configure --prefix=/path/to/install --with-sqlitebuild
make
make install
```

## Contact

Visit **irc.twistednet.org** — channels **#dev** and **#twisted** for help, questions, or to say hi.

Maintained by **gh0st**.

## Original

Based on ratbox-services 1.2.4 by Lee Hardy and the ircd-ratbox development team.
