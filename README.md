# Blood 0.0.26 for older x86-64 processors (unofficial)

The official Linux build of [Blood](https://github.com/anomalyco/blood) needs a processor with AVX2.
On anything older it stops with:

```
CPU ISA level is lower than required
```

This is the same v0.0.26 source, compiled for plain x86-64. It is not made or supported by the Blood team.
If they publish their own baseline build, use that one. The upstream request is
[anomalyco/blood#4092](https://github.com/anomalyco/blood/issues/4092).

## Install

Get `blood-0.0.26-linux-x86_64-baseline.tar.gz` and `SHA256SUMS.txt` from the
[releases page](https://github.com/festeraeb/blood-baseline-x86-64/releases), then:

```sh
sha256sum -c SHA256SUMS.txt
mkdir blood-0.0.26 && tar -xzf blood-0.0.26-linux-x86_64-baseline.tar.gz -C blood-0.0.26
./blood-0.0.26/blood --version
```

Keep the files in the folder together. As with the official build, you need clang to compile programs.

## Set BLOOD_CPU when you build programs

The compiler runs on an old processor, but the programs it makes still target AVX2 unless you say otherwise:

```sh
export BLOOD_CPU=generic
```

## What was changed

No compiler source was changed. [`baseline.patch`](baseline.patch) adds a `linux-x86_64-baseline` target to
`tools/build-linux-compiler-release.sh`. It sets the processor to `x86-64` and leaves out the "needs x86-64-v3" mark.
Blood's own release checker already knew that target name.

## Build it yourself

You need an x86-64 Linux machine that can run the official v0.0.26 compiler, clang, and an AlmaLinux 8 sysroot
(the script checks the sysroot).

```sh
git clone --branch v0.0.26 --depth 1 https://github.com/anomalyco/blood
cd blood
git apply /path/to/baseline.patch
tools/build-linux-compiler-release.sh --target linux-x86_64-baseline /path/to/official/blood /path/to/almalinux8-sysroot /path/to/out
```

## Tested

- Blood's own strict release check (`blood-dev release-check --strict`): passes with nothing skipped. It found no AVX or
  BMI instructions, needs glibc 2.27 or newer, and starts on emulated Nehalem and qemu64 processors.
- Blood's own package smoke test: passes.
- A Xeon E5-2680 v2 (Ivy Bridge, AVX but no AVX2) and a Xeon E3-1265L v3 (Haswell): a small program's tests pass, and it
  builds and runs, with both `BLOOD_CPU=generic` and `BLOOD_CPU=x86-64`.
- Ubuntu 18.04 and Debian 11 containers: starts, and type-checks the same small program.

Not tested: Blood's full test suite, WebAssembly and cross-compiling, and speed compared with the official build.

## Licence

Blood is MIT licensed, copyright Anomaly. The patch is under the same licence. The archive carries Blood's licence and
third-party notices.
