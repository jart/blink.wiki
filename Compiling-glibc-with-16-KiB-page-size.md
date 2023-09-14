To run some x86-64 Linux programs on

macOS on Apple Silicon uses 16 KiB pages. To run some x86-64 programs that use shared libraries, you need those libraries compiled for 16 KiB page size.

You can compile glibc for 16 KiB page size with a custom compiler wrapper:

```bash
cat > mycc <<EOF
> #!/bin/sh
set /usr/bin/gcc "$@" \
    -DEXEC_PAGESIZE=16384 \
    -Wl,-z,max-page-size=16384 \
    -Wl,-z,common-page-size=16384
printf '%s\n' "$*" >>/tmp/gcc.log
exec "$@"
EOF

chmod +x mycc
```

```
git clone https://sourceware.org/git/glibc.git -b release/2.38/master
cd glibc
./configure CC=~/mycc
make -j
```
