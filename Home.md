# TL;DR for _Software Counters mode_ rr

_Software Counters mode_ `rr`, is a modified version of the
[rr](https://github.com/rr-debugger/rr.git) debugger that
allows users to do record/replay style debugging _without_
needing access to CPU Hardware Performance counters.
[Upstream](https://github.com/rr-debugger/rr.git) `rr` requires access
to CPU HW performance counters to function.

This is a new feature provided to `rr`.

Access to CPU Hardware Performance counters is usually not permitted in cloud VMs and containers
due to security reasons. Even if CPU HW Performance counters are available, sometimes they may be 
unreliable, non-deterministic, broken or high latency. Removing this requirement allows `rr` 
to be used in many more scenarios.

_Instead of traditionally invoking:_
```bash
$ rr record <your-program>
# ‼️ Invariably debug issues on why rr is complaining about not having access
#    to hardware counters
# ‼️ On Zen CPUs need to disable hardware SpecLockMap optimization which requires root
#    access on bare metal
# ‼️ Possibly suffer from non-fully deterministic and/or high latency counters
# ‼️ Abandon rr if you are in a cloud VM or container. Most cloud providers or containers
#   don't give access to CPU Hardware Performance counters
 
# 🤞 Fingers crossed that the CPU HW counters work well during replay
$ rr replay
```

_With _Software counters mode_ rr, you simply invoke:_
```bash
# -W means Software Counters mode
$ rr record -W <your-program>
# Don't worry about CPU HW performance counters at all 😄 ! Profit !

# ⚠️ Must specify -W during replay also
$ rr replay -W 
# Profit 😄 !
```

> [!important]
> The _Software Counters mode_ `rr` executable is capable of running both _with_ and _without_ access to HW performance counters.
> In other words, the functionality of running _with_ HW performance counters is still available should you need it.
> Simply omit the `-W` flag when invoking `rr` !

Continue reading for detailed information on how to build _Software Counters mode_ `rr` on your machine.

## [Optional] Additional knobs

<details>

<summary>Click to expand/collapse</summary>

By default, there are various strategies to do dynamic instrumentation and they have their tradeoffs. Some dynamic
instrumentation approaches make record/replay more robust but slower. Others faster but then more fragile. 

By default, `rr record -W` will automatically choose a good default strategy and you should not have to worry about this. 

However, if you're encountering errors during record/replay you can try to the following and see if it fixes problems:

```bash
# Most thorough instrumentation strategy
$ rr record -W --scs=never-jii <your-program>

# Most minimalistic instrumentation strategy. Use only when you want raw speed
# **Also useful when you're facing problems when recording**
$ rr record -W --scs=minimal <your-program>

# The --scs flag is only relevant during recording. Omit it for replay.
$ rr replay -W 
```

Here `--scs` means "Software Counting Strategy". `never-jii` is a instrumentation strategy that does
more things upfront and less things "just in time" (hence the awkward "jii" moniker).

_TODO: Document the various strategies in more detail_

</details>

# What Linux distributions work with `rr.soft` ?

Linux `aarch64` and `x86-64` platforms are supported for software counters record/replay.

(32-bit) `x86` is not planned to be supported, even in the future.

Currently the following distributions have been tested:
- Fedora 40, 41, 42 [Fedora is tested with _Software Counters mode_ rr the most thoroughly so is the recommended distro]
- Ubuntu 24.10, 25.04
- Debian Unstable

#### Other Linux distributions can use the `nix` package manager

If your distribution is not listed above, don't worry, A `flake.nix`
file is also included in git repo. This means that if you have the `nix` package
manager installed on your Linux installation you can build and install
_Software Counters mode_ `rr` there too !

Here is a quick way to get started with `nix`. Make sure nix flakes are enabled.

<details>

<summary>Click to expand/collapse</summary>

```bash
$ git clone https://github.com/sidkshatriya/rr.soft
$ cd rr.soft
# Enter a shell with rr available
$ nix shell .#rr
# Execute `which rr` to make sure Software Counters mode rr is available
# You can now run Software Counters mode rr 😄 !
$ cd <wherever-you-need-to>
$ rr record -W -- <your-program>
...
# debug it 😄 !
$ rr replay -W 
```

Say you want to use one of the compiler plugins. **Static instrumentation
is optional when using software counters but can be useful for reliability
and robustness**.

Say you are using gcc:
```bash
# Assume you have gcc 14 installed.
# Therefore you need to compile your C/C++ programs with the gcc 14 compiler plugin
# (adjust the major version number for your particular compiler)
$ nix shell .#rr .#libSoftwareCountersGcc14
$ COMPILER_PLUGIN="$(nix eval --raw .#libSoftwareCountersGcc14)/lib64/libSoftwareCounters.so"

$ cd <wherever-you-need-to>
# or gcc for C programs
# (On aarch64 specify an additional flag -march=armv8.3-a+lse )
# (the plugin requires your aarch64 platform to support LSE instructions)
$ g++ -fplugin=$COMPILER_PLUGIN -o hello hello.cpp

# record
$ rr record -W -- hello

# replay
$ rr replay -W
```

For clang, this is very similar:
```bash
# Assume you have clang 19 installed.
# Therefore you need to compile your c/c++ programs with the clang 19 compiler plugin
# (adjust the major version number for your particular compiler)
$ nix shell .#rr .#libSoftwareCountersClang19
$ COMPILER_PLUGIN="$(nix eval --raw .#libSoftwareCountersClang19)/lib64/libSoftwareCounters.so"

$ cd <wherever-you-need-to>
# or clang for C programs
# (On aarch64 specify an additional flag -march=armv8.3-a+lse )
# (the plugin requires your aarch64 platform to support LSE instructions)
$ clang++ -fpass-plugin=$COMPILER_PLUGIN -o hello hello.cpp

# record
$ rr record -W -- hello

# replay
$ rr replay -W
```

</details>

#### aarch64 macOS 

To use _Software Counters mode_ `rr` on apple silicon (i.e. aarch64) macOS, you need to
first install one of the above distributions on a Linux VM (Virtual Machine) and then 
follow the standard installation instructions.

#### Other tips

_If you are using aarch64, please use distributions with Linux kernel version >= 6.12
for best results._

### Running _Software Counters mode_ `rr` within a container

You could simply run the distribution in a container
using something like [podman](https://github.com/containers/podman) or 
[distrobox](https://github.com/89luca89/distrobox).

```bash
$ distrobox enter fedora41
$ distrobox create --image fedora:42 --name fedora42
# Build Software Counters mode rr
# Run it !
```

# Install Build Dependencies
 
Note that this is slightly different from upstream https://github.com/rr-debugger/rr/wiki/Building-And-Installing
because of additional packages needed when doing record/replay with software counters. 

Please note that `rr.soft` requires clang versions 18/19/20 or gcc versions 13/14/15 to build properly.
 
## Fedora (Tested on Fedora 40, 41 and 42)

```bash
$ sudo dnf upgrade -y
$ sudo dnf install cmake ninja-build g++ gcc clang llvm-devel rocksdb rocksdb-devel \
bzip2-devel gflags gflags-devel snappy snappy-devel zlib zlib-devel lz4 lz4-devel \
zstd libzstd-devel zlib-ng-compat-devel zydis zydis-devel zycore-c zycore-c-devel \
capnproto capnproto-libs capnproto-devel gdb lldb python3-pexpect fd-find \
gcc-plugin-devel openssl-devel git-core
```

## Ubuntu (Tested on 24.10 and 25.04, Very minimally tested on 24.04)

For `24.04`, `24.10` and `25.04`:
```bash
$ sudo apt update -y
$ sudo apt upgrade -y
$ sudo apt install cmake ninja-build gcc g++ clang librocksdb-dev gdb lldb libzydis-dev \
pkg-config python3-pexpect capnproto libcapnp-dev fd-find g++ libssl-dev git
```

For `24.10` and `25.04`:
```bash
$ sudo apt install gcc-14-plugin-dev
```

For `24.04`
```bash
$ sudo apt install gcc-13-plugin-dev
```

## Debian (Tested on Debian Unstable)

```bash
$ sudo apt update -y
$ sudo apt upgrade -y
$ sudo apt install cmake ninja-build clang gcc g++ librocksdb-dev gdb lldb \
libzydis-dev pkg-config python3-pexpect capnproto libcapnp-dev \
fd-find gcc-14-plugin-dev libssl-dev git
```

# Building & Installing

After you have installed the build dependencies for your particular distribution, we can build and install
Software Counters mode `rr`.

## Step 0: Clone the repository and checkout `software-counters-mode` branch

```
$ git clone https://github.com/sidkshatriya/rr.soft
$ git checkout software-counters-mode
```

## Step 1: Build a compiler plugin

The `clang` and `gcc` compiler plugins can statically instrument your code with software counters to 
increment "ticks" during program execution. This speeds up record/replay. However, it is not necessary
to use them if you don't want to.

Even if you _don't_ intend to use the compiler plugins to speed up reverse debugging,
it is necessary to build the `clang` plugin at least (as that is used by Software Counters
mode rr internally).
 
### Step 1a: Building the `clang` plugin (compulsory)

Please note that the `clang` plugin can be built with `clang` 18, 19 and 20.

Please note that the compiler plugins depend on compiler internals. If you built the `clang` plugin with `clang` 18 then use the plugin with `clang` 18 only. If you built it with `clang` 19 then use with `clang` 19 only (and so forth).

```bash
$ cd rr.soft/compiler-plugins/SoftwareCountersClangPlugin

# This will build and install libSoftwareCountersClang.so to ~/
$ make install INSTALL_PATH=~/
```

### Step 1b: Building the `gcc` plugin (optional)

Please note that the `gcc` plugin can be built with `gcc` 13, 14 and 15.

Please note that the compiler plugins depend on compiler internals. If you built the `gcc` plugin with `gcc` 13 then use the plugin with `gcc` 13 only. If you built it with `gcc` 14 then use with `gcc` 14 only (and so forth).

```bash
$ cd rr.soft/compiler-plugins/SoftwareCountersGccPlugin

# This will build and install libSoftwareCountersGcc.so to ~/
$ make install INSTALL_PATH=~/
```

## Step 2: Build and install Software Counters mode rr

It is critical to build rr in Release mode for good performance.

```bash
# enter the top level directory which you had git cloned above
$ cd rr.soft
$ mkdir build
$ cd build

# Make sure ~/.local/bin is in your PATH environment variable
# ‼️ It is critical to build rr in Release mode for good performance
# Assuming the Software Counters Plugin is `~/libSoftwareCountersClang.so`
# This builds rr.soft using clang and clang++ by default
$ cmake .. -GNinja -DCMAKE_INSTALL_PREFIX=~/.local -DCMAKE_BUILD_TYPE=Release \
  -DSOFTWARE_COUNTERS_PLUGIN=~/libSoftwareCountersClang.so
$ ninja install -j

# Test that record/replay works !
$ rr record -W -- ls

# ⚠️ Must specify -W during replay also
$ rr replay -W

# if you don't want gdb to launch
# rr replay -W -a
```

The above instructions build _Software Counters mode_ rr with `clang` and `clang++` which is recommended. 
To build with `gcc` and `g++` instead, substitute the above `cmake` command with the following command (everything else
remains the same):

```
# Assuming the GCC Software Counters Plugin is `~/libSoftwareCountersGcc.so`
$ cmake .. -GNinja -DCMAKE_INSTALL_PREFIX=~/.local -DCMAKE_BUILD_TYPE=Release \
  -DSOFTWARE_COUNTERS_PLUGIN=~/libSoftwareCountersGcc.so -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++
```

> [!important]
> It is critical to build with `-DCMAKE_BUILD_TYPE=Release` for good performance in _Software Counters mode_.
> Otherwise dynamic instrumentation can become too slow.  

## Step 3: [Optional] Run the test suite to make sure everything works
```bash
# This runs the test suite WITHOUT hardware performance counters
# - Use higher levels of parallelization if you have more spare CPUs
# - Assuming you are currently in the rr.soft/build directory
$ ctest -j 4

# This runs the test suite WITHOUT hardware performance counters also,
# but it uses a more thorough and potentially slower approach to dynamic instrumentation
# You should see LESS test failures when invoking like this
$ SOFTWARE_COUNTING_STRATEGY='never-jii' ctest -j 4

# If your machine gives you access to HW performance counters AND you 
# want to run  the test suite WITH hardware performance counters enabled
$ TEST_HARDWARE_PMU=1 ctest -j 4
# BTW you usually don't want to run the test suite with TEST_HARDWARE_PMU=1 
# unless you are are developer and want to compare how a test is doing with 
# HW performance counters enabled/disabled
```

Please note that fresh builds can sometimes take ~10s (depending on your internet connection) for the `ctest` to start showing output as debugging information is fetched and processed. Subsequent `ctest` runs will not have this delay.

Running the test suite should take some time. You should see a few failures but otherwise 98% or 99% of the tests should pass

# How does Software Counters mode `rr` work ?

CPU HW performance counters help measure the exact "progress" of a program being recorded. The progress is measured as e.g. "Number of conditional branches executed since thread start." This "progress" is commonly called "ticks". These "ticks" are critical for exact program replay and/or reverse debugging. When running rr in Software Counters mode,
rr doesn't ask the Linux kernel for "ticks". But some deterministic measure of "ticks" is required. So Software Counters mode `rr` dynamically inserts code that performs the incrementing of program progress. This happens at selected conditional jumps in the program. An unconditional jump instruction (`jmp`) overwrites the conditional jump instruction to jump to a dynamically allocated code stub that performs the increment of the current "ticks" and then performs the original conditional jump that jumps back to the original program execution. This tick increment happens transparently to normal program logical flow. Note that this dynamic instrumentation is only necessary for programs that have not received static instrumentation via custom compiler plugins (see below).

# What are the files being created in `~/.cache/rr` ?

See the above FAQ answer before reading this answer first for background.

As mentioned in the above answer, Software Counters mode `rr` needs to know where conditional branch instructions are in a binary or shared object. Once it knows that, it will dynamically patch some of them so when the program runs under `rr` program progress or "ticks" can be incremented. This needs to be done as CPU HW performance counters are not used when running in Software Counters mode.

If Software Counters mode `rr` had to hunt again and again for these conditional branch instructions, it would cost CPU time. `~/.cache/rr` stores the location of these conditional jump instructions that need to be patched. Each file in `~/.cache/rr` stores the location of various conditional jump instructions for a particular binary / shared object only. As each ELF object contains a unique build id, each file is named after the build id. So if there are two versions of `firefox` each on would have a separate file in `~/.cache/rr`.

The cache is just a real cache. You could delete it and Software Counters mode record/replay would still work properly. The purpose of this cache is just to avoid "hunting" for the locations of these conditional branch instructions repeatedly.

# Isn't dynamic instrumentation slow and/or fragile ?
_Or how I learned to love compiler plugins_ 

Software Counters mode `rr` does lightweight dynamic instrumentation of programs since "ticks" from CPU HW performance counters are not available. Yes, dynamic instrumentation of code to provide required deterministic "ticks" slows things down and can sometimes be fragile.

But if record/replay *without* access to CPU HW peformance counters is valuable to you and you're finding things
a bit slow, compiler plugins have been made available to compile your C++/C program programs and bake in statically instrumented software counters.

Think of this as conceptually similar to compiling your program with ASAN i.e. `-fsanitize=address` 
Here the custom compiler plugin **statically instruments code** to provide deterministic "ticks" to `rr` so that 
(a) you still don't need access to CPU HW performance counters; _and_ (b) you don't get the biggish slow-down associated with 
pure dynamic instrumentation.

Record/replay for the statically instrumented code, while faster than dynamically instrumented code, is sadly still slower than traditional `rr` with HW performance counters but using software counters can be (a) more reliable in some contexts 
(CPU HW performance counters are supposed to be fully deterministic and reliable but sometimes that is not the case) and; (b) the only possibility in some environments like containers or cloud VMs.

The statically instrumented binary built using the compiler plugin will run more reliably when compared with pure dynamic instrumented. Note that dynamic instrumentation for some parts of the program e.g. the dynamically loaded `libc.so` will still happen automatically though, even though the main program may have been statically instrumented
with the compiler plugin.

**Please note that using this compiler plugins is optional for the programs you are developing, the fallback is always dynamic instrumentation. Reach for these compiler plugins only when the deterministic record/replay is slow or fragile**

Static instrumentation will only work for C/C++ programs you choose to statically instrument with the compiler plugins as the
compiler plugins are only available for `gcc` and `clang`.

## Compiler Plugin usage example

There are two versions of the compiler plugin `libSoftwareCountersGcc.so` for gcc 13/14/15 
and `libSoftwareCountersClang.so` for clang 18/19/20.

```bash
# Please note that it is NOT compulsory to do statically instrument with the plugin !
# The fallback is dynamic instrumentation

# GCC plugin will work with gcc and g++
# Assume the plugin is stored in $HOME for the purposes of this example
# (On aarch64 specify an additional flag -march=armv8.3-a+lse )
# (the plugin requires your aarch64 platform to support LSE instructions)
$ g++ -g -O2 -o hello -fplugin=$HOME/libSoftwareCountersGcc.so hello.cpp

# Clang plugin will work with clang and clang++
# Assume the plugin is stored in $HOME for the purposes of this example
# (On aarch64 specify an additional flag -march=armv8.3-a+lse )
# (the plugin requires your aarch64 platform to support LSE instructions)
$ clang++ -g -O2 -o hello -fpass-plugin=$HOME/libSoftwareCountersClang.so hello.cpp

# Due to static instrumentation, software counters record/replay can be faster and more robust
$ rr record -W ./hello
$ rr replay -W
```

## Statically instrumented programs will run normally without `rr`

Please note the statically instrumented program can still run normally without `rr`
```bash
$ ./hello
# Runs normally
```

# Why is Software Counters mode feature not upstreamed to [`rr`](https://github.com/rr-debugger/rr.git) ?

The ability to run `rr` without CPU HW performance counters is a large feature patch and 
would require additional time and effort to get merged upstream. It also depends on whether `rr` maintainers
want dynamic/static instrumentation in their codebase or wish to continue keeping `rr` purely CPU HW performance
counters based.

The current objective is to get people to get playing with this feature and see how it goes from there !

---
Copyright (C) 2025 Sidharth Kshatriya

This Wiki is made available under the MIT License