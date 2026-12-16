# Notes — Cross-Compiled C Application and Shared Library

## Toolchain

- Ubuntu cross toolchain: `aarch64-linux-gnu-gcc (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0`
- Prefix: `CROSS_COMPILE=aarch64-linux-gnu-` (the Makefile default; can be overridden, e.g. `make CROSS_COMPILE=aarch64-linux-`)

## Build command

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make
```

Full reproduction and verification steps: `commands.txt`. Build log: `build.log`. Captured `file`/`readelf` output: `verification.txt`.

## Questions

**Which option produces position-independent code, and why for shared-library objects?**
`-fPIC`. A shared library is loaded at a different address in each process, so its code must not contain absolute addresses. With PIC, the code uses PC-relative addressing plus the GOT/PLT, so the loader never has to patch the code pages and one copy can be shared by all processes.

**Why does compiling on my Linux PC not mean the program can run on my PC?**
The cross-compiler generates AArch64 machine code, while the PC's CPU runs x86_64. The binary also expects the AArch64 dynamic loader (`/lib/ld-linux-aarch64.so.1`) and an AArch64 C library, which the host does not provide. Where you build a program and where it runs are separate.

## Dynamic linkage (from `verification.txt`)

| Question | Answer |
|---|---|
| NEEDED entry for my library | `hello`: `NEEDED [libmessage.so]` |
| Where is `print_message` undefined / defined | `UND` in `hello`; defined in `libmessage.so` (section 11, `.text`) |
| Library supplying the C output routine | `libc.so.6`. GCC turned `printf("...\n")` into `puts`, so the symbol shows as `puts@GLIBC_2.17` |
| How the loader finds `libmessage.so` | `RUNPATH [$ORIGIN]` in `hello` |

## Runtime-loader choice: `$ORIGIN`

`hello` is linked with `-Wl,-rpath,'$ORIGIN'`. At runtime the loader replaces `$ORIGIN` with the directory that contains `hello`, so it finds `libmessage.so` next to it.

- No absolute host path is baked in.
- It works after copying both files to any directory on the target.
- Running it needs no extra environment variables, unlike `LD_LIBRARY_PATH`.

Build-time linking (`-L. -lmessage`) and runtime lookup (`RUNPATH`) are separate steps; the Makefile handles both.

## Optional: target run

Target: ARM64 board at `embed@192.168.0.201`. `hello` and `libmessage.so` were copied into the same directory.

Commands:

```bash
ssh embed@192.168.0.201 'mkdir -p ~/hello-shared'
scp hello libmessage.so embed@192.168.0.201:~/hello-shared/
ssh embed@192.168.0.201 'cd ~/hello-shared && ./hello'
```

Output:

```
Hello from a shared library!
```


