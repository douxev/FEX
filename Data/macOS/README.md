# FEX on macOS (Apple Silicon)

FEX does not run natively on macOS, and cannot be made to with a small patch:

- **It emulates a Linux process, not just a CPU.** The JIT translates x86 code,
  but every guest syscall is forwarded to the host *Linux* kernel
  (`Source/Tools/LinuxEmulation`, ~30k lines relying on futex, epoll, seccomp,
  prctl, personality, binfmt_misc, `/proc`...). XNU offers none of these, so a
  native port means re-implementing the Linux ABI on top of Darwin.
- **Page size.** FEX and x86 guests assume 4 KiB pages; macOS on Apple Silicon
  only gives user processes 16 KiB pages.
- **Build system.** `CMakeLists.txt` only accepts Linux and Windows targets.

The supported path is a lightweight arm64 Linux VM: Apple's
Virtualization.framework boots a standard Ubuntu arm64 kernel with 4 KiB pages,
and FEX runs there unmodified at near-native JIT speed.

## Setup

Requirements: Apple Silicon Mac, macOS 13 or later, [Lima](https://lima-vm.io) 1.0 or later.

```sh
brew install lima
git clone https://github.com/douxev/FEX.git && cd FEX
git switch macos-lima
limactl start --name=fex --timeout=40m Data/macOS/fex.yaml
```

The first start downloads Ubuntu 24.04, builds FEX from this fork (about 5–10
minutes on an M5) and fetches an x86-64 Ubuntu RootFS (about 1 GB). Follow the
build with:

```sh
limactl shell fex sudo tail -f /var/log/cloud-init-output.log
```

## Use

```sh
limactl shell fex          # shell inside the VM
./some-x86_64-binary       # runs through FEX via binfmt_misc
FEXBash                    # bash where every command runs emulated
uname -m                   # inside FEXBash: x86_64
```

- Your macOS home directory is mounted read-only at the same path; `/tmp/lima`
  is shared read-write between the Mac and the VM.
- Install x86 libraries a program needs inside the RootFS
  (`~/.fex-emu/RootFS/...`) or use a statically linked binary.

## Develop on the fork

Push commits to a branch, then rebuild inside the running VM:

```sh
limactl shell fex sudo FEX_REF=my-branch fex-rebuild
```

To create a VM that builds another branch or repository from the start:

```sh
limactl start --name=fex-dev --timeout=40m \
  --set '.param.FEX_REF="my-branch"' Data/macOS/fex.yaml
```

## Limitations

- **Memory ordering.** Apple CPUs have a hardware TSO mode, but
  Virtualization.framework does not expose it to Linux guests. FEX therefore
  emulates x86 memory ordering in software (LRCPC/atomic loads and stores),
  which costs performance in multithreaded code. Single-threaded code is
  mostly unaffected.
- **No 3D acceleration.** Virtualization.framework gives Linux guests no
  GPU acceleration, so x86 games and OpenGL/Vulkan applications run on
  software rendering (llvmpipe) at best. Command-line and compute workloads
  are the good fit.
- **Rosetta must stay disabled** in this VM (it is by default): Rosetta for
  Linux registers its own binfmt_misc handler for x86-64 binaries and would
  take precedence over FEX.
- **FEXConfig and thunks are not built**, to keep the build free of Qt and
  cross-compilers. Use `FEXGetConfig` and `~/.fex-emu/Config.json` instead.
