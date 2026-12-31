GCC 15.2.0 for TightOS: gcc, g++, cc1 and cc1plus, and its C++ library. This is for all of it: Source/Common/Gcc and Gmp, LibStdCxx in the repository TightOS-System, and Source/Apps/Gcc,
G++, Cc1 and Cc1plus. Build.bat compiles it like everything else. Nothing here is needed for that, only for another version of GCC.
License: GPL 3, with the GCC Runtime Library Exception for what it links into applications.

From https://ftp.gnu.org/gnu/gcc/gcc-15.2.0/gcc-15.2.0.tar.xz, checked with its signature and the GNU keyring, and from
https://gcc.gnu.org/pub/gcc/infrastructure/, checked with contrib/prerequisites.sha512 of GCC: gmp-6.2.1, mpfr-4.1.0 and mpc-1.2.1. They go into the
directory of GCC as gmp, mpfr and mpc.

What is where:
  Original            The files of GCC that TightOS uses, with the changes of TightOS.patch.
  Generated           What the configure and make of GCC have made: most of it is from the description of the processor, i386.md.
                      Generated/mpn of Gmp has files that compile one of mpn/generic for one operation.
                      Generated/c++11/cxx11-ios_failure.S of LibStdCxx is cxx11-ios_failure.cc after -S, and the sed of its Makefile.
  Config              config.h of each part. Names.h has what the Makefile of GCC gives to some files with -D.
  Include             What goes to TightOS: the headers of the compiler, and those of libstdc++.
  Library.txt         The files and options, from the Makefiles.

Changed in Generated: in auto-host.h, DEFAULT_USE_CXA_ATEXIT, which --enable-__cxa_atexit would set, HAVE_AS_TLS for thread_local with the register FS, and
rlim_t and the size of ino_t, which Newlib has now. And the paths of the PC that made it are gone.
In LibStdCxx, config.h and c++config.h no longer say that there are links, openat() and the like: configure only looked at the headers of newlib.

TightOS.patch has all changes in Original, and those that configure and make need: "patch -p1 < TightOS.patch" in the directory of GCC.
  gcc/config/i386/tightos.h      The target x86_64-tightos: how applications and libraries are compiled and linked, as ApplicationBuilder does it. With
                                -ffreestanding, as TightOS is built, only the options count. So the result is the same as on the PC.
  gcc/config/i386/xm-tightos.h   For GCC in TightOS: its files are on the disk that it is on itself.
  libiberty/pex-tightos.c        Starts cc1, as and ld with spawnv() of Newlib.
  The others                    The name tightos, drive letters, ".bxe", and /tmp with its whole path, as each application has its own.

Generated is made in the shell of MSYS2, with its packages make, gcc, m4, diffutils, patch, bison, flex and texinfo. "sysroot" is a directory with a copy of
FileSystem/Apps/VisualDev/Development and FileSystem/System/Libraries.

1. Binutils 2.45 for the PC, with the changes of ld/ldelf.c and bfd/elf64-x86-64.c that Source/Common/Binutils/README.txt lists:
     configure --target=x86_64-elf --program-prefix=x86_64-tightos- --prefix=<cross> --disable-nls --disable-werror --disable-plugins --without-zstd
   Copy <cross>/x86_64-elf/bin to <cross>/x86_64-tightos/bin.
2. A compiler that runs on the PC, and libgcc and libstdc++ for TightOS: make all-gcc all-target-libgcc all-target-libstdc++-v3, after
     configure --build=x86_64-pc-cygwin --host=x86_64-pc-cygwin --target=x86_64-tightos --prefix=<cross> --with-sysroot=<sysroot> <options>
     CXX="g++ -std=gnu++14" CFLAGS=-O1 CXXFLAGS=-O1
3. The compiler that runs in TightOS: make -k all-gcc, after
     configure --build=x86_64-pc-cygwin --host=x86_64-tightos --target=x86_64-tightos --prefix=/Apps/VisualDev/Development --bindir=/Apps/VisualDev --libdir=/Apps/VisualDev/Development/Compilers
     --libexecdir=/Apps/VisualDev/Development/Compilers --with-sysroot=/ --with-build-sysroot=<sysroot> <options> CC="x86_64-tightos-gcc --sysroot=<sysroot>"
     CXX="x86_64-tightos-g++ --sysroot=<sysroot>" CXX_FOR_BUILD="g++ -std=gnu++14" CFLAGS=-O2 CXXFLAGS=-O2 LDFLAGS=-s
   Before make, or after it has made gcc/Makefile: PICFLAG and NO_PIE_CFLAGS in there have to be empty instead of -fno-PIE. Only gcov-tool fails,
   it needs ftw().

<options> are: --with-native-system-header-dir=/Apps/VisualDev/Development/Includes --with-gxx-include-dir=/Apps/VisualDev/Development/Includes/c++ --with-newlib --enable-languages=c,c++ --with-gcc-major-version-only --with-gnu-as
  --with-gnu-ld --disable-nls --disable-shared --disable-threads --disable-tls --disable-lto --disable-plugin --disable-multilib --disable-bootstrap
  --disable-libssp --disable-libquadmath --disable-libgomp --disable-libatomic --disable-libcc1 --disable-libstdcxx-pch --disable-fixincludes
  --disable-werror --enable-__cxa_atexit --without-isl --without-zstd --enable-checking=release MAKEINFO=true

Where the files go in TightOS:
  Apps                                              Gcc.bxe (xgcc), G++.bxe (xg++)
  Development/Compilers/gcc/x86_64-tightos/15         Cc1.bxe, Cc1plus.bxe, include
  Development/Libraries                             libgcc.a, libstdc++.a
  Development/Includes/c++                          The headers of libstdc++

To update: do these steps, and copy Original, Generated, Config and Include again. The lists of headers of the compiler (.deps) and a linker map
(LDFLAGS=-Wl,-Map) say which files are used. Afterwards compile the same files in TightOS and on the PC: the results must be the same.
