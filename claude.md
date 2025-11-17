# Claude AI Guide for OpenBSD Source Code

## Project Identity

**OpenBSD Operating System** - A free, secure, Unix-like operating system emphasizing security, code correctness, and portability.

---

## Quick Reference

### What is This?

This is the complete source code for the OpenBSD operating system, including:
- **Kernel** (sys/) - 273MB of kernel code
- **User utilities** (bin/, sbin/, usr.bin/, usr.sbin/) - 351 programs
- **System libraries** (lib/) - 40+ libraries including libc, libcrypto, libssl
- **Build system** (Makefile, share/mk/) - BSD make-based build system
- **Documentation** (share/man/) - Comprehensive manual pages

### Supported Architectures

amd64, i386, arm, arm64, armv7, alpha, hppa, mips64, powerpc, powerpc64, sparc64, m88k, landisk, loongson, luna88k, macppc, octeon, sgi

---

## Directory Structure Quick Map

| Path | Purpose | Files |
|------|---------|-------|
| `sys/` | **Kernel source** | 31,961+ C files |
| `sys/kern/` | Core kernel (process, memory, VFS) | 100+ files |
| `sys/arch/` | Architecture-specific code | 21 architectures |
| `sys/dev/` | Device drivers | 996 files |
| `sys/net/` | Network stack (TCP/IP) | Protocol implementation |
| `sys/uvm/` | Virtual memory (UVM) | Memory management |
| `sys/fs/` | File systems (UFS, NFS, etc.) | FS implementations |
| `lib/` | System libraries | libc, libcrypto, libssl, etc. |
| `bin/` | Essential commands | cat, ls, cp, sh, etc. |
| `sbin/` | System admin tools | fsck, mount, ifconfig, etc. |
| `usr.bin/` | User utilities | vi, make, awk, gzip, etc. |
| `usr.sbin/` | System daemons | httpd, sshd, ntpd, etc. |
| `share/mk/` | Build system rules | BSD make files |
| `gnu/` | GNU toolchain | GCC, LLVM |
| `games/` | Games | 43 games |
| `regress/` | Test suites | Quality assurance |

---

## Key Source Files

### Kernel Core

**Process Management:**
- `sys/kern/kern_fork.c` - fork(), vfork() implementation
- `sys/kern/kern_exec.c` - execve() implementation
- `sys/kern/kern_exit.c` - exit(), wait() implementation
- `sys/kern/sched_bsd.c` - Process scheduler

**Memory Management:**
- `sys/uvm/uvm_map.c` - Virtual memory mapping
- `sys/uvm/uvm_fault.c` - Page fault handling
- `sys/uvm/uvm_page.c` - Physical page management

**File System:**
- `sys/kern/vfs_syscalls.c` - open(), read(), write() syscalls
- `sys/kern/vfs_lookup.c` - Path name lookup
- `sys/kern/vfs_vnops.c` - Vnode operations

**Networking:**
- `sys/netinet/tcp_input.c` - TCP input processing
- `sys/netinet/tcp_output.c` - TCP output processing
- `sys/netinet/ip_input.c` - IP packet processing
- `sys/net/if.c` - Network interface layer

**Security:**
- `sys/kern/kern_pledge.c` - pledge() and unveil() implementation

### Libraries

**Core Library (libc):**
- `lib/libc/stdlib/malloc.c` - Memory allocation
- `lib/libc/string/` - String operations (strlcpy, strlcat)
- `lib/libc/gen/` - General C library functions

**Crypto (LibreSSL):**
- `lib/libcrypto/` - Cryptographic algorithms
- `lib/libssl/` - TLS/SSL implementation

### Build System

- `Makefile` - Top-level build orchestration (116 lines)
- `share/mk/bsd.own.mk` - Build configuration variables
- `share/mk/bsd.prog.mk` - Program building rules
- `share/mk/bsd.lib.mk` - Library building rules

---

## Architecture Patterns

### Coding Style (KNF - Kernel Normal Form)

```c
/*
 * Comment style - block comments
 */

// Single line comments with //

int
function_name(int arg1, char *arg2)
{
	int local_var;		/* Tab indentation */

	if (condition) {	/* Brace on same line */
		statement;
	}

	while (condition) {
		/* Loop body */
	}

	return 0;
}
```

**Key points:**
- **Tabs** for indentation (8 spaces wide)
- Opening brace on **same line** for control structures
- Opening brace on **new line** for functions
- Space after keywords: `if (`, `for (`, `while (`
- No space after function names: `function(`
- Return type on separate line for functions

### Common Patterns

**Error Handling:**
```c
if (error = function())
	return error;

if (condition == NULL)
	return ENOMEM;
```

**Kernel Allocation:**
```c
ptr = malloc(size, M_TEMP, M_WAITOK);
if (ptr == NULL)
	return ENOMEM;
```

**Locking:**
```c
mutex_enter(&lock);
/* Critical section */
mutex_exit(&lock);
```

---

## Build System

### Building from Source

```bash
# Prerequisites
cd /usr/src
make obj            # Create object directories
make includes       # Install header files

# Full build
make build          # Build entire system

# Kernel build
cd sys/arch/$(machine)/conf
config GENERIC
cd ../compile/GENERIC
make clean && make depend && make
```

### Key Makefile Variables

- `MACHINE` - Target architecture (amd64, i386, etc.)
- `COMPILER_VERSION` - gcc3, gcc4, or clang
- `WARNINGS` - Enable extra warnings
- `DEBUG` - Include debug symbols
- `BSDSRCDIR` - Source directory (/usr/src)
- `BSDOBJDIR` - Object directory (/usr/obj)

---

## Security Features

### Pledge System

**System call whitelisting:**
```c
if (pledge("stdio rpath inet", NULL) == -1)
	err(1, "pledge");
```

**Common promises:**
- `stdio` - Basic I/O
- `rpath` - Read files
- `wpath` - Write files
- `inet` - Network (IPv4/IPv6)
- `dns` - DNS resolution
- `proc` - Process operations
- `exec` - Execute programs

### Unveil System

**Filesystem access control:**
```c
unveil("/etc", "r");          // Read /etc
unveil("/var/www", "r");      // Read /var/www
unveil("/tmp", "rwc");        // Read/write/create in /tmp
unveil(NULL, NULL);           // Lock unveil list
```

### Memory Protection

- **W^X** - Write XOR Execute (no writable+executable pages)
- **ASLR** - Address Space Layout Randomization
- **Stack Canaries** - Detect buffer overflows
- **Guard Pages** - Unmapped pages between regions

---

## Common Tasks for Claude

### Reading Kernel Code

**To understand a system call:**
1. Check `sys/kern/syscalls.master` for definition
2. Find implementation in `sys/kern/` or subsystem
3. Read related man page in `share/man/man2/`

**To understand a driver:**
1. Look in `sys/dev/<bus>/` (pci, usb, etc.)
2. Check probe/attach functions
3. Review interrupt handlers

### Finding Implementations

**System calls:** `sys/kern/*_syscalls.c`
**Network protocols:** `sys/netinet/` or `sys/netinet6/`
**File systems:** `sys/fs/<fstype>/` or `sys/ufs/`
**Device drivers:** `sys/dev/<bus>/`
**Libraries:** `lib/<libname>/`
**Utilities:** `bin/`, `sbin/`, `usr.bin/`, `usr.sbin/`

### Understanding Subsystems

**Process Management:** Start at `sys/kern/init_main.c`
**Memory Management:** Start at `sys/uvm/uvm_map.c`
**File System:** Start at `sys/kern/vfs_syscalls.c`
**Networking:** Start at `sys/netinet/ip_input.c`

---

## Important Conventions

### Function Prefixes

- `sys_*` - System call entry points
- `uvm_*` - Virtual memory functions
- `vfs_*` - Virtual file system functions
- `pf_*` - Packet filter functions
- `m_*` - mbuf (network buffer) functions
- `bus_space_*` - Bus access functions
- `pmap_*` - Physical map (MMU) functions

### Common Macros

```c
#define	KASSERT(x)	/* Kernel assertion */
#define	MALLOC(ptr, type, size, pool, flags)
#define	FREE(ptr, pool)
#define	LIST_FOREACH(var, head, field)
#define	TAILQ_INSERT_TAIL(head, elm, field)
```

### Return Values

- **0** - Success
- **-1** - Error (user space, errno set)
- **ERRNO** - Error code (kernel space)

**Common errno values:**
- `ENOMEM` - Out of memory
- `EINVAL` - Invalid argument
- `ENOENT` - No such file or directory
- `EACCES` - Permission denied
- `EFAULT` - Bad address

---

## Debugging Hints

### Kernel Debugging

**DDB (kernel debugger):**
```
boot -d               # Boot into debugger
ddb> trace           # Stack trace
ddb> show proc       # Process list
ddb> ps              # Process status
```

**ktrace (system call tracing):**
```bash
ktrace program       # Trace program
kdump                # View trace
```

### Common Issues

**Build failures:**
- Check `COMPILER_VERSION` matches architecture
- Ensure dependencies built (libraries before programs)
- Clean and rebuild: `make clean && make`

**Kernel panics:**
- Check DDB output for stack trace
- Review recent code changes
- Check locking (mutex, rwlock)

---

## Testing

### Regression Tests

```bash
cd /usr/src/regress
make regress         # Run all tests

# Test specific subsystem
cd sys/kern
make regress
```

---

## Important Notes for Claude

1. **This is production OS code** - Changes must be carefully tested
2. **Security is paramount** - Review all changes for security implications
3. **Follow KNF style** - Maintain consistent coding style
4. **Check man pages** - Documentation is comprehensive and authoritative
5. **Architecture differences** - Code must work on all supported architectures
6. **Backward compatibility** - ABI/API changes require careful consideration

---

## Resources

### Documentation
- **Man pages:** `man <topic>` or `share/man/`
- **Source comments:** Most code is well-commented
- **README files:** Some directories have README files

### Online Resources
- **Website:** https://www.openbsd.org
- **FAQ:** https://www.openbsd.org/faq/
- **Mailing lists:** tech@, bugs@
- **CVS Web:** Browse source online

---

## Common Questions

**Q: How do I find where a system call is implemented?**
A: Check `sys/kern/syscalls.master`, then look in `sys/kern/*_syscalls.c`

**Q: Where is the TCP/IP stack?**
A: `sys/netinet/` for IPv4, `sys/netinet6/` for IPv6

**Q: How do I add a new device driver?**
A: Create driver in `sys/dev/<bus>/`, add to `files.<bus>`, implement probe/attach

**Q: What's the difference between lib/ and libexec/?**
A: `lib/` contains libraries (.a, .so), `libexec/` contains helper executables

**Q: Where are configuration files?**
A: Templates in `etc/`, kernel configs in `sys/arch/*/conf/`

---

## File Naming Conventions

- `*.c` - C source files
- `*.h` - Header files
- `*.S` - Assembly source
- `*.[0-9]` - Manual pages (section number)
- `Makefile` - Build rules
- `files.*` - Device driver configuration

---

## Summary

OpenBSD is a **mature, secure, well-documented operating system** with:
- **Clean, auditable code** following strict standards
- **Comprehensive security features** (pledge, unveil, W^X, ASLR)
- **Excellent documentation** (man pages, source comments)
- **Portable design** supporting 15+ architectures
- **Active development** with regular security updates

When working with this code:
1. **Read the man pages first**
2. **Follow the coding style**
3. **Test thoroughly**
4. **Consider security implications**
5. **Check all architectures**

---

*This guide is for Claude AI to understand and work effectively with the OpenBSD source code.*
