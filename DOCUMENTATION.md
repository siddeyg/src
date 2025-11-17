# OpenBSD Operating System - Comprehensive Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Directory Structure](#directory-structure)
4. [Core Components](#core-components)
5. [Build System](#build-system)
6. [Security Features](#security-features)
7. [Development Guide](#development-guide)
8. [Contributing](#contributing)

---

## Project Overview

OpenBSD is a free, multi-platform UNIX-like operating system based on BSD (Berkeley Software Distribution). The project emphasizes portability, standardization, correctness, proactive security, and integrated cryptography.

**Key Characteristics:**
- **Security-First Design**: "Secure by Default" philosophy
- **Portability**: Supports 15+ CPU architectures
- **Code Correctness**: Rigorous code review and auditing
- **Integrated Cryptography**: Built-in cryptographic support
- **Comprehensive Documentation**: Extensive manual pages
- **BSD License**: Permissive open-source licensing

**Supported Architectures:**
- amd64, i386 (x86 family)
- arm, arm64, armv7 (ARM family)
- alpha (DEC Alpha)
- hppa (HP PA-RISC)
- mips64, loongson, octeon, sgi (MIPS family)
- powerpc, macppc, powerpc64 (PowerPC family)
- sparc64 (SPARC)
- m88k, luna88k (Motorola 88k)
- landisk (SH4)

---

## Architecture

### System Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                 User Space Applications                     │
│  (bin/, sbin/, usr.bin/, usr.sbin/ - 351+ programs)        │
├─────────────────────────────────────────────────────────────┤
│              System Libraries (lib/)                        │
│  libc, libcrypto, libssl, libpthread, libevent, etc.       │
├─────────────────────────────────────────────────────────────┤
│           System Call Interface (syscalls)                  │
├─────────────────────────────────────────────────────────────┤
│                  Kernel Core (sys/kern/)                    │
│  Process Management | Memory Management | Scheduler         │
├─────────────────────────────────────────────────────────────┤
│  Network Stack    │  File Systems  │  Crypto   │  Drivers  │
│  (net/, netinet/) │  (sys/fs/)     │ (crypto/) │ (sys/dev/)│
├─────────────────────────────────────────────────────────────┤
│        Hardware Abstraction Layer (sys/arch/)               │
├─────────────────────────────────────────────────────────────┤
│                      Hardware                               │
└─────────────────────────────────────────────────────────────┘
```

### Kernel Architecture

The OpenBSD kernel is **monolithic** but highly modular:

1. **Process Management** (`sys/kern/kern_fork.c`, `kern_exec.c`)
   - Process creation, execution, and termination
   - Process scheduling and context switching
   - Signal handling

2. **Memory Management** (`sys/uvm/`)
   - Virtual memory management
   - Page fault handling
   - Memory mapping and protection
   - Swap space management

3. **File System Layer** (`sys/kern/vfs_*.c`)
   - Virtual File System (VFS) interface
   - Multiple file system support (UFS, NFS, MSDOSFS, etc.)
   - Buffer cache management
   - File descriptor management

4. **Network Stack** (`sys/net*/`)
   - Protocol implementations (TCP/IP, IPv6, UDP)
   - Socket interface
   - Network device drivers
   - Packet filtering (pf)

5. **Device Drivers** (`sys/dev/`)
   - Character and block devices
   - Bus-specific drivers (PCI, USB, ISA)
   - Network interface cards
   - Storage controllers

6. **Security Subsystems**
   - Pledge system call whitelisting
   - Unveil filesystem access control
   - W^X memory protection
   - ASLR (Address Space Layout Randomization)

---

## Directory Structure

### Top-Level Directories

| Directory | Purpose | Size/Contents |
|-----------|---------|---------------|
| `bin/` | Essential user commands | 32 programs (cat, ls, cp, etc.) |
| `sbin/` | System administration programs | 66 programs (fsck, ifconfig, mount, etc.) |
| `usr.bin/` | Standard user utilities | 207 programs (awk, make, vi, etc.) |
| `usr.sbin/` | Standard system utilities | 146 programs (httpd, sshd, ntpd, etc.) |
| `lib/` | System libraries | 40+ libraries (libc, libcrypto, etc.) |
| `libexec/` | Private executables | 28 programs |
| `sys/` | Kernel source code | 273 MB, 31,961+ C files |
| `include/` | Public header files | System APIs |
| `share/` | Architecture-independent files | Man pages, docs, mk files |
| `etc/` | Configuration file templates | System configuration |
| `gnu/` | GNU software | GCC, LLVM toolchain |
| `games/` | Game programs | 43 games |
| `distrib/` | Distribution and installation | Install tools, ramdisks |
| `regress/` | Regression test suites | Quality assurance |

### Kernel Source Structure (`sys/`)

| Directory | Purpose | File Count |
|-----------|---------|------------|
| `sys/kern/` | Core kernel functionality | 100+ files |
| `sys/arch/` | Architecture-specific code | 21 architectures |
| `sys/dev/` | Device drivers | 996 files |
| `sys/net/` | Network stack | Protocol implementations |
| `sys/netinet/` | IPv4 networking | TCP/IP stack |
| `sys/netinet6/` | IPv6 networking | IPv6 stack |
| `sys/uvm/` | Virtual memory system | UVM implementation |
| `sys/fs/` | File system implementations | UFS, NFS, MSDOSFS, etc. |
| `sys/crypto/` | Cryptographic subsystem | Crypto algorithms |
| `sys/ddb/` | Kernel debugger | In-kernel debugger |
| `sys/conf/` | Configuration system | Kernel config tools |
| `sys/stand/` | Boot loader code | Firmware and bootloaders |

### User Space Programs

#### Essential Commands (`bin/`)
Core utilities needed for basic system operation:
- File operations: `cat`, `cp`, `dd`, `ls`, `mkdir`, `mv`, `rm`
- Process control: `kill`, `ps`
- Shell utilities: `echo`, `test`, `expr`
- Text processing: `ed`

#### System Administration (`sbin/`)
Programs for system configuration and maintenance:
- Disk management: `disklabel`, `fdisk`, `fsck`, `mount`, `newfs`
- Network: `dhclient`, `ifconfig`, `route`, `ping`
- System: `init`, `reboot`, `shutdown`, `sysctl`
- Security: `bioctl` (crypto devices)

#### User Utilities (`usr.bin/`)
Standard UNIX utilities:
- Text processing: `awk`, `sed`, `grep`, `cut`, `sort`, `uniq`
- Development: `cc`, `make`, `gdb`, `ld`, `ar`
- Compression: `gzip`, `bzip2`, `compress`, `tar`
- Editors: `vi`, `mg` (emacs-like)
- Version control: `cvs`, `diff`, `patch`

#### System Daemons (`usr.sbin/`)
Network services and system daemons:
- Web: `httpd` (web server)
- Security: `sshd` (SSH daemon), `isakmpd` (IKE daemon)
- Network: `ntpd`, `dhcpd`, `named` (DNS)
- Routing: `bgpd`, `ospfd`, `ripd`
- Mail: `smtpd`, `spamd`
- Monitoring: `syslogd`, `cron`

---

## Core Components

### 1. Kernel Core (`sys/kern/`)

**Process Management:**
- `kern_fork.c` - Process creation (fork, vfork)
- `kern_exec.c` - Program execution
- `kern_exit.c` - Process termination
- `kern_sig.c` - Signal handling
- `sched_bsd.c` - Process scheduler

**Memory Management:**
- `uvm/` directory - Unified Virtual Memory
- Page-based virtual memory
- Copy-on-write optimization
- Memory mapping support
- Swap space management

**System Calls:**
- `syscalls.c` - System call table
- 300+ system calls
- System call tracing (ktrace)

**Synchronization:**
- `kern_lock.c` - Locking primitives
- `kern_synch.c` - Sleep/wakeup
- Mutexes, semaphores, condition variables

### 2. Device Drivers (`sys/dev/`)

**Bus Support:**
- **PCI** (`pci/`) - PCI/PCIe devices
- **USB** (`usb/`) - USB 1.0, 2.0, 3.0
- **ISA** (`isa/`) - Legacy ISA bus
- **CardBus** (`cardbus/`) - PCMCIA/CardBus
- **I2C** (`i2c/`) - Inter-Integrated Circuit

**Storage:**
- **ATA/IDE** (`ata/`) - IDE controllers
- **SCSI** (`scsi/`) - SCSI subsystem
- **RAID** - Software RAID support
- **NVMe** - Modern SSD support

**Network:**
- **Ethernet** - Intel, Broadcom, Realtek, etc.
- **Wireless** (`net80211/`) - 802.11 support
- **WAN** - Serial interfaces

**Input Devices:**
- **HID** (`hid/`) - Human Interface Devices
- Keyboards, mice, touchpads
- USB input devices

**Graphics:**
- **DRM** (`drm/`) - Direct Rendering Manager
- Intel, AMD, NVIDIA graphics
- Framebuffer support

### 3. Network Stack

**IPv4 (`sys/netinet/`):**
- TCP implementation
- UDP implementation
- ICMP, IGMP
- IP forwarding and routing
- ARP (Address Resolution Protocol)

**IPv6 (`sys/netinet6/`):**
- IPv6 protocol stack
- ICMPv6, MLD
- Neighbor discovery
- Auto-configuration

**Network Features:**
- **Packet Filter (pf)** - Firewall and NAT
- **Bridge** - Network bridging
- **VLAN** - Virtual LAN support
- **MPLS** - Multi-Protocol Label Switching
- **Wireless** - 802.11 a/b/g/n

### 4. File Systems (`sys/fs/`)

**Supported File Systems:**

- **UFS (Unix File System)** - Native file system
  - Fast File System (FFS)
  - Soft updates journaling
  - Extended attributes

- **NFS (Network File System)** - Network storage
  - NFS v2, v3 support
  - Client and server implementation

- **MSDOSFS** - FAT12/16/32 compatibility
  - DOS/Windows file systems
  - Long filename support

- **CD9660** - ISO 9660 (CD-ROM)
  - Rock Ridge extensions
  - Joliet support

- **TMPFS** - Memory-based temporary file system

- **NTFS** - Read-only NTFS support

### 5. System Libraries (`lib/`)

**Core Libraries:**

- **libc** - C standard library
  - POSIX compliance
  - BSD extensions
  - String, stdio, stdlib functions
  - System call wrappers

- **libcrypto** - Cryptographic library
  - AES, DES, 3DES, Blowfish, ChaCha20
  - RSA, DSA, ECDSA
  - SHA-1, SHA-2, SHA-3
  - HMAC, CMAC
  - X.509 certificate handling

- **libssl** - TLS/SSL library
  - TLS 1.0, 1.1, 1.2, 1.3
  - SSL/TLS protocol implementation
  - Certificate verification

- **libpthread** - POSIX threads
  - Thread creation and management
  - Mutexes, condition variables
  - Thread-local storage

**Utility Libraries:**

- **libevent** - Event-driven I/O
- **libedit** - Command-line editing
- **libpcap** - Packet capture
- **libutil** - BSD utility functions
- **libz** - Compression (zlib)
- **libcurses** - Terminal control

---

## Build System

### Building from Source

**Prerequisites:**
```bash
# Ensure source is in /usr/src
cd /usr/src

# Create object directory structure
make obj

# Install header files
make includes
```

**Full System Build:**
```bash
# Build entire system (requires root)
make build

# Or step-by-step:
make cleandir        # Clean build directories
make includes        # Install header files
cd lib && make depend && make && make install
cd ../gnu/lib && make depend && make && make install
cd ../usr.bin && make depend && make && make install
cd ../usr.sbin && make depend && make && make install
```

**Kernel Build:**
```bash
cd sys/arch/$(machine)/conf
config GENERIC
cd ../compile/GENERIC
make clean
make depend
make
make install
```

### Build System Structure

**Make Infrastructure (`share/mk/`):**

- `bsd.own.mk` - Global configuration variables
- `bsd.prog.mk` - Rules for building programs
- `bsd.lib.mk` - Rules for building libraries
- `bsd.sys.mk` - Kernel building rules
- `bsd.man.mk` - Manual page installation
- `bsd.dep.mk` - Dependency generation

**Key Variables:**

| Variable | Purpose |
|----------|---------|
| `MACHINE` | Target architecture |
| `COMPILER_VERSION` | GCC or Clang version |
| `WARNINGS` | Enable compiler warnings |
| `DEBUG` | Include debugging symbols |
| `NOPROFILE` | Skip profiled libraries |

### Cross-Compilation

Build for different architectures:

```bash
# Set target architecture
make -f Makefile.cross TARGET=arm64 cross-gcc

# Supported targets:
# amd64, i386, arm, arm64, armv7, hppa, alpha,
# mips64, powerpc, sparc64, etc.
```

---

## Security Features

### 1. Pledge - System Call Restriction

Pledge allows programs to restrict their system call access:

```c
// Example: Restrict process to stdio and network only
if (pledge("stdio inet", NULL) == -1)
    err(1, "pledge");
```

**Common promise categories:**
- `stdio` - Basic I/O
- `rpath` - Read-only file access
- `wpath` - Write file access
- `inet` - Network sockets
- `dns` - DNS resolution
- `proc` - Process operations
- `exec` - Execute programs

### 2. Unveil - File System Access Control

Unveil restricts file system access to specific paths:

```c
// Allow read access to /etc and /usr/share
unveil("/etc", "r");
unveil("/usr/share", "r");
unveil(NULL, NULL);  // Lock unveil list
```

**Permission flags:**
- `r` - Read access
- `w` - Write access
- `x` - Execute access
- `c` - Create files

### 3. Memory Protection

**W^X (Write XOR Execute):**
- Memory pages cannot be both writable and executable
- Prevents code injection attacks
- Enforced by hardware and kernel

**ASLR (Address Space Layout Randomization):**
- Randomizes memory layout
- Stack, heap, libraries at random addresses
- Makes exploitation harder

### 4. Privilege Separation

Many daemons use privilege separation:
- Split into privileged and unprivileged processes
- Privileged process has minimal code
- Unprivileged process handles complex operations
- Examples: `sshd`, `httpd`, `smtpd`

### 5. Cryptographic Support

**Kernel Crypto (`sys/crypto/`):**
- Hardware crypto acceleration
- IPsec (cryptographic VPN)
- Disk encryption
- Random number generation

**User Space Crypto:**
- LibreSSL (fork of OpenSSL)
- Modern algorithms (ChaCha20, Poly1305)
- TLS 1.3 support
- FIDO2/WebAuthn (libfido2)

---

## Development Guide

### Code Style

OpenBSD follows strict coding standards (KNF - Kernel Normal Form):

```c
// Function definition
int
function_name(int arg1, char *arg2)
{
    int local_var;

    if (condition) {
        /* Comment style */
        statement;
    }

    return 0;
}
```

**Style Guidelines:**
- Use tabs for indentation (8 spaces)
- Opening brace on same line for control structures
- Opening brace on new line for functions
- Space after keywords: `if (`, `while (`, `for (`
- No space after function names: `function(`

### Debugging

**Kernel Debugging (DDB):**

```
# Boot into kernel debugger
boot -d

# Or trigger from running kernel
ddb> trace        # Stack trace
ddb> show proc    # Process list
ddb> ps           # Process status
ddb> x/x addr     # Examine memory
```

**User Space Debugging:**

```bash
# System call tracing
ktrace program args
kdump

# Core dumps
ulimit -c unlimited
gdb program core

# Library debugging
LD_DEBUG=1 program
```

### Testing

**Regression Tests (`regress/`):**

```bash
cd /usr/src/regress
make regress

# Test specific component
cd sys/kern
make regress
```

### Performance Analysis

```bash
# System profiling
systat          # Real-time system statistics
vmstat          # Virtual memory statistics
iostat          # I/O statistics
top             # Process monitoring

# Kernel profiling
sysctl kern.profiling=1
```

---

## Contributing

### Development Process

1. **Subscribe to Mailing Lists:**
   - tech@openbsd.org - Technical discussions
   - bugs@openbsd.org - Bug reports

2. **Code Review:**
   - All changes reviewed by developers
   - High standards for code quality
   - Security implications carefully considered

3. **Patch Submission:**
   - Use `diff -up` format
   - Include clear description
   - Test thoroughly
   - Follow coding style

4. **CVS Repository:**
   - OpenBSD uses CVS for version control
   - Anonymous CVS access available
   - Commit access granted to trusted developers

### Bug Reporting

```bash
# Use sendbug(1)
sendbug

# Include:
# - System architecture and version
# - Exact error messages
# - Steps to reproduce
# - Relevant logs
```

### Resources

- **Website:** https://www.openbsd.org
- **Manual Pages:** man pages for all commands
- **FAQ:** Comprehensive frequently asked questions
- **Mailing Lists:** Active community support
- **Source Code:** Well-commented and readable

---

## Appendix: Key Files Reference

### Configuration Files

| File | Purpose |
|------|---------|
| `/etc/rc` | System startup script |
| `/etc/fstab` | File system mount table |
| `/etc/hostname.if` | Network interface config |
| `/etc/sysctl.conf` | Kernel parameters |
| `/etc/pf.conf` | Packet filter rules |

### Important Kernel Files

| File | Purpose |
|------|---------|
| `sys/kern/init_main.c` | Kernel initialization |
| `sys/kern/vfs_syscalls.c` | File system system calls |
| `sys/kern/uipc_socket.c` | Socket implementation |
| `sys/uvm/uvm_map.c` | Virtual memory mapping |

### Build Files

| File | Purpose |
|------|---------|
| `Makefile` | Top-level build file |
| `share/mk/bsd.own.mk` | Build configuration |
| `sys/conf/GENERIC` | Default kernel config |

---

## Glossary

- **BSD** - Berkeley Software Distribution
- **DDB** - Kernel debugger
- **FFS** - Fast File System
- **KNF** - Kernel Normal Form (coding style)
- **pledge** - System call restriction
- **UVM** - Unified Virtual Memory
- **unveil** - File system access control
- **VFS** - Virtual File System
- **W^X** - Write XOR Execute protection

---

*Last Updated: 2025*
*OpenBSD Source Documentation*
