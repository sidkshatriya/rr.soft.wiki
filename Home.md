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

By default, there are various strategies to do dynamic instrumentation and they have their tradeoffs. Some dynamic
instrumentation approaches make record/replay more robust but slower. Others faster but then more fragile. 

By default, `rr record -W` will automatically choose a good default strategy and you should not have to worry about this. 

However, if you're encountering errors during record/replay you can try to the following and see if it fixes problems:

```bash
# Most thorough instrumentation strategy
$ rr record -W --scs=never-jii <your-program>

# Most minimalistic instrumentation strategy. Use only when you want raw speed
$ rr record -W --scs=minimal <your-program>

# The --scs flag is only relevant during recording. Omit it for replay.
$ rr replay -W 
```

Here `--scs` means "Software Counting Strategy". `never-jii` is a instrumentation strategy that does
more things upfront and less things "just in time" (hence the awkward "jii" moniker).

_TODO: Document the various strategies in more detail_

# What Linux distributions are supported ?

Currently the following distributions are supported:
- Fedora 40, 41
- Ubuntu 24.10
- Debian Unstable

Why so few ? In short the distribution needs *robust* [`debuginfod`](https://documentation.ubuntu.com/server/reference/debugging/about-debuginfod/index.html) support. See [here](#how-does-software-counters-mode-rr-work--why-does-it-require-debuginfod-) for more detailed information on why `debuginfod` is necessary.

Additionally *only* x86-64 support is currently available. Support for aarch64 exists, but it has not been publicly released, see [below](https://github.com/sidkshatriya/rr.soft/wiki#why-does-software-counters-mode-not-support-aarch64-).

### Running _Software Counters mode_ `rr` within a container

Note that it is _not_ neccessary that to run the above distributions
in a VM or on bare metal. You could simply run the distribution in a container
using something like [podman](https://github.com/containers/podman) or 
[distrobox](https://github.com/89luca89/distrobox).

```bash
$ distrobox enter fedora41
$ distrobox create --image fedora:41 --name fedora41
# Build Software Counters mode rr
# Run it !
```

# Install Build Dependencies
 
Note that this is slightly different from https://github.com/rr-debugger/rr/wiki/Building-And-Installing
because of additional packages needed when doing record/replay with software counters. 

Also, Ubuntu and Debian requires setting a environment variable (see below).

## Fedora (Works on Fedora 40 & Fedora 41)

```bash
$ sudo dnf upgrade -y
$ sudo dnf install cmake ninja-build g++ gcc clang llvm-devel rocksdb rocksdb-devel \
bzip2-devel gflags gflags-devel snappy snappy-devel zlib zlib-devel lz4 lz4-devel \
zstd libzstd-devel zlib-ng-compat-devel zydis zydis-devel zycore-c zycore-c-devel \
capnproto capnproto-libs capnproto-devel gdb lldb python3-pexpect fd-find \
elfutils-debuginfod-client gcc-plugin-devel
```

Fedora provides great support for `debuginfod` out of the box. No specfic
configuration or environment variables need to be set explicitly.

However, to make sure `debuginfod` will work fine, verify that:

```bash
$ env | grep DEBUGINFOD_
DEBUGINFOD_IMA_CERT_PATH=/etc/keys/ima
DEBUGINFOD_URLS=https://debuginfod.fedoraproject.org/
```
If you don't see these environment variables defined then you should define
them manually. _Software Counters mode_ `rr` won't work properly without it.

> [!important]
> These `debuginfod` instructions may not always be most appropriate or upto date. Please refer to https://fedoraproject.org/wiki/Debuginfod to ensure you've got the appropriate/recommended configuration for your system.

## Ubuntu (Works on Oracular Oriole 24.10)

```bash
$ sudo apt update -y
$ sudo apt upgrade -y
$ sudo apt install cmake ninja-build gcc g++ clang librocksdb-dev gdb lldb libzydis-dev \
pkg-config python3-pexpect capnproto libcapnp-dev debuginfod fd-find gcc-14-plugin-dev g++
```

Invoke the following command in your shell as we need the following environment variable:
```bash
# if using bash
$ export DEBUGINFOD_URLS="https://debuginfod.ubuntu.com"
# if using fish
$ set -gx DEBUGINFOD_URLS "https://debuginfod.ubuntu.com"
```

> [!important]
> This environment variable must defined when running with software counters otherwise record/replay wont work properly.

It is best to add this to startup `config.fish` or `.bashrc` as this is a critical environmental variable when using software counters. (Setting this environment variable is usually not necessary on Fedora)

> [!important]
> These `debuginfod` instructions may not always be most appropriate or upto date. Please refer to https://ubuntu.com/server/docs/about-debuginfod to ensure you've got the appropriate/recommended configuration for your system.

### Issues for other Ubuntu releases

- Ubuntu `24.04` is not supported as the following command (for example) fails:
```bash
$ debuginfod-find -v debuginfo /usr/bin/ls
```
- Strangely Plucky Puffin `25.04` seems to have problems with the above command also. This could be a regression as `24.10` works well

## Debian (Works on Debian Unstable)

```bash
$ sudo apt update -y
$ sudo apt upgrade -y
$ sudo apt install cmake ninja-build clang gcc g++ librocksdb-dev gdb lldb \
libzydis-dev pkg-config python3-pexpect capnproto libcapnp-dev \
debuginfod fd-find gcc-14-plugin-dev
```

Invoke the following command in your shell as we need the following environment variable:
```bash
# if using bash
$ export DEBUGINFOD_URLS="https://debuginfod.debian.net"
# if using fish
$ set -gx DEBUGINFOD_URLS "https://debuginfod.debian.net"
```

> [!important]
> This environment variable must defined when running with software counters otherwise record/replay wont work properly

It is best to add this to startup `config.fish` or `.bashrc` as this is a critical environmental variable when using software counters.

> [!important]
> These `debuginfod` instructions may not always be most appropriate or upto date. Please refer to https://wiki.debian.org/Debuginfod to ensure you've got the appropriate/recommended configuration for your system.

### Issues for older Debian releases only

- Compile of the `clang` plugin does not work on Debian bookworm is using an old version of llvm i.e. llvm 14
- Compile of the `gcc` plugin fails on `gcc-12`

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
```bash
$ cd rr.soft/compiler-plugins/SoftwareCountersClangPlugin

# This will build and install libSoftwareCounters.so to ~/
$ make install INSTALL_PATH=~/
```

### Step 1b: Building the `gcc` plugin (optional)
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
# Assuming the Software Counters Plugin is `~/libSoftwareCounters.so`
$ cmake .. -GNinja -DCMAKE_INSTALL_PREFIX=~/.local -DCMAKE_BUILD_TYPE=Release \
  -DSOFTWARE_COUNTERS_PLUGIN=~/libSoftwareCounters.so
$ ninja install -j

# Test that record/replay works !
# ⚠️ Make sure DEBUGINFO_URLS environment variable is defined
# Make sure your network connection is available so that debuginfo can be fetch from
# distribution servers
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

# How does Software Counters mode `rr` work ? Why does it require `debuginfod` ?

CPU HW performance counters help measure the exact "progress" of a program being recorded. The progress is measured as e.g. "Number of conditional branches executed since thread start." This "progress" is commonly called "ticks". These "ticks" are critical for exact program replay and/or reverse debugging. When running rr in Software Counters mode,
rr doesn't ask the Linux kernel for "ticks". But some deterministic measure of "ticks" is required. So Software Counters mode `rr` dynamically inserts code that performs the incrementing of program progress. This happens at selected conditional jumps in the program. An unconditional jump instruction (`jmp`) overwrites the conditional jump instruction to jump to a dynamically allocated code stub that performs the increment of the current "ticks" and then performs the original conditional jump that jumps back to the original program execution. This tick increment happens transparently to normal program logical flow. Note that this dynamic instrumentation is only necessary for programs that have not received static instrumentation via custom compiler plugins (see below).

In order to do this whole process outlined above, `rr` must know how to hunt for conditional jumps in program code. It is difficult to simply start searching the whole binary for conditional jump instructions. Here symbol tables help. Linux distributions usually strip out all symbol information from programs. Using `debuginfod`, Software Counters mode `rr` can download the debug information files to get the function address range information. This allows Software Counters mode `rr` to know which address ranges to hunt for conditional jumps in the binary/shared object. (For programs _you_ are creating/customizing, don't strip the symbol table as the debugging information is not available from the Linux distribution's `debuginfod` servers)

Fetching of debugging info happens transparently and automatically. Sometimes it may take some time to download stuff from the `debuginfod` servers. When it is taking too long, `rr` when recording may show you a message on stderr like this (example):

```
=== Please wait, it might take some more time to fetch debugging information for /usr/bin/gcc 
   (it will be cached for fast access in the future)...
```

# What are the files being created in `~/.cache/rr` ?

See the above FAQ answer before reading this answer first for background.

As mentioned in the above answer, Software Counters mode `rr` needs to know where conditional branch instructions are in a binary or shared object. Once it knows that, it will dynamically patch some of them so when the program runs under `rr` program progress or "ticks" can be incremented. This needs to be done as CPU HW performance counters are not used when running in Software Counters mode.

If Software Counters mode `rr` had to hunt again and again for these conditional branch instructions, it would cost CPU time. `~/.cache/rr` stores the location of these conditional jump instructions that need to be patched. Each file in `~/.cache/rr` stores the location of various conditional jump instructions for a particular binary / shared object only. As each ELF object contains a unique build id, each file is named after the build id. So if there are two versions of `firefox` each on would have a separate file in `~/.cache/rr`.

The cache is just a real cache. You could delete it and Software Counters mode record/replay would still work properly. The purpose of this cache is just to avoid "hunting" for the locations of these conditional branch instructions repeatedly.

# Is an internet connection required to run the Software Counters mode `rr` ?

Short answer: _Sometimes during recording. It depends._

Longer answer: Software Counters mode `rr` when debugging a program will occationally need to fetch
debugging information (this debugging information is stored in `~/.cache/debuginfod_client`). When
it does that, an internet connection is required. When recording the program _again_, an internet
connection will usually _not_ be required due to caching in `~/.cache/debuginfod_client`.

During replay, debugging information would have already been fetched and stored in `~/.cache/debuginfod_client`
so an internet connection would not be required.

# Are there some special settings required to debug programs in `gdb` ?

`rr replay -W` will start debugging the program in `gdb` with the ability to run the program in reverse as expected.

In general it is a very useful to type:

```gdb
(gdb) set debuginfod enabled on
```

Equivalently, you can also add this line to your `~/.config/gdb/gdbinit`

```
set debuginfod enable on
```

This additional line is useful even when doing `rr` record/replay with HW performance counters.

This line will allow `gdb` to automatically use debuginfod when you want to debug binaries / shared libraries provided by the system e.g. libc.so.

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

The statically instrumented binary built using the compiler plugin will run faster when compared with pure dynamic
instrumented. Note that **dynamic instrumentation for some parts of the program e.g. the dynamically
loaded `libc.so` will still happen automatically though, even though the main program may have been statically instrumented
with the compiler plugin**.

**Please note that using this compiler plugins is optional for the programs you are developing, the fallback is always dynamic instrumentation. Reach for these compiler plugins only when the deterministic record/replay is slow or fragile**

Static instrumentation will only work for C/C++ programs you choose to statically instrument with the compiler plugins as the
compiler plugins are only available for `gcc` and `clang`.

## Compiler Plugin usage example

There are two versions of the compiler plugin `libSoftwareCountersGcc.so` for gcc 13/14 
and `libSoftwareCounters.so` for clang 18/19/20.

```bash
# Please note that it is NOT compulsory to do statically instrument with the plugin !
# The fallback is dynamic instrumentation

# GCC plugin will work with gcc and g++
# Assume the plugin is stored in $HOME for the purposes of this example
$ g++ -g -O2 -o hello -fplugin=$HOME/libSoftwareCountersGcc.so hello.cpp

# Clang plugin will work with clang and clang++
# Assume the plugin is stored in $HOME for the purposes of this example
$ clang++ -g -O2 -o hello -fpass-plugin=$HOME/libSoftwareCounters.so hello.cpp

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

It may be in the future.

The ability to run `rr` without CPU HW performance counters is a large feature patch and 
would require additional time and effort to get merged upstream. It also depends on whether `rr` maintainers
want dynamic/static instrumentation in their codebase or wish to continue keeping `rr` purely CPU HW performance
counters based.

The current objective is to get people to get playing with this feature and see how it goes from there !

# Why does Software Counters mode not support aarch64 ?

Support for aarch64 exists, but it has not been publicly released. Watch this space !

---
Copyright (C) 2025 Sidharth Kshatriya

This Wiki is made available under the MIT License