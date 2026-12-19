# Host build for mondrian (WSL Ubuntu 24.04)

What the HakiOS build needs on the host, all of it outside the repositories
(`~/darwin_kernel`, `~/k60-ios27`, `~/theos`).

## Kernel toolchain

- **Compiler:** clang 19+ (`XNU_CLANG_DIR=/usr/lib/llvm-21/bin`), because
  xnu-12377 uses `__builtin_clzg` / `__builtin_ctzg`.
- **Mach-O linker:** theos' cctools `ld64` (`TOOLCHAIN=cctools`). LLVM's
  `ld64.lld` compiles and links but does not lay the kernel out the way XNU
  needs (`-image_base`, `-segaddr`, `-segment_order` are unimplemented); the
  kernel build says "Do not boot it".
  The theos Linux toolchain is `iOSToolchain-x86_64.tar.xz` from
  `L1ghtmann/llvm-project` releases, unpacked into `~/theos/toolchain/`.
  Its own clang (11) is not used; only `ld` and the cctools tools are linked
  into `xnu-12377-darwin-deps/host/bin` by `kernel/build.sh`.
- **SDK:** `~/darwin_kernel/sdks/iPhoneOS16.5.sdk` (theos sparse checkout),
  exported as `DARWIN_SDK` by `tools/ios/env.sh`; `~/theos/sdks/` carries a
  symlink to it.

```sh
export THEOS=$HOME/theos
export TOOLCHAIN=cctools
export XNU_CLANG_DIR=/usr/lib/llvm-21/bin
cd ~/k60-ios27/xnu-uefi && bash tools/ios/build.sh kernel
```

## OpenSSL for `pacstrip` (`tools/ios/build.sh cache`)

`pacstrip.c` is compiled with `-I$DK/env/include -L$DK/env/lib -lcrypto`.
The host's OpenSSL 3 is linked in:

```sh
ln -sfn /usr/include/openssl ~/darwin_kernel/env/include/openssl
ln -sfn /usr/lib/x86_64-linux-gnu/libcrypto.so ~/darwin_kernel/env/lib/libcrypto.so
```

## Loader identity

The loader must carry the iPhone 12,1 identity from the IPSW's device tree,
not the placeholder:

```sh
python3 xnu-uefi/arch/arm64/boot/mkidentity.py \
    ~/darwin_kernel/ios27/DeviceTree.bin > ~/k60-ios27/build/mondrian/identity.h
LOADER_OUT=~/k60-ios27/build/mondrian \
LOADER_IDENTITY=~/k60-ios27/build/mondrian/identity.h \
LOADER_CFLAGS="-DPAYLOAD_BASE=0xB0000000ULL -DPAYLOAD_MAX_SIZE=0x04000000ULL" \
  bash xnu-uefi/arch/arm64/boot/build.sh
```

The build still prints the placeholder message when
`../ios27/DeviceTree.bin` is not found beside the repository; it is harmless
when `LOADER_IDENTITY` is set (check for `iPhone12,1` in the loader's strings).
The generated `identity.h` is Apple's data: keep it in `~/k60-ios27/build/`,
never in a repository.

## Payload address

`0xB0000000` is the payload base for both OpenDuet's `PayloadBase`
(`Library/OcConfigurationLib.py`, `OcDuetLib.py`) and the loader's
`-DPAYLOAD_BASE`. The default `0xF0000000` is not free RAM on this phone.
