# OpenBSD Security Features and Implementation

## Overview

OpenBSD is renowned for its security-first approach to operating system design. This document details the security mechanisms, their implementation, and best practices.

**Security Philosophy:**
- **Secure by Default** - Minimal services enabled
- **Proactive Security** - Fix bugs before exploitation
- **Code Auditing** - Continuous security review
- **Modern Cryptography** - Strong, vetted algorithms
- **Defense in Depth** - Multiple security layers

---

## Table of Contents

1. [Pledge - System Call Restriction](#pledge---system-call-restriction)
2. [Unveil - Filesystem Access Control](#unveil---filesystem-access-control)
3. [Memory Protection](#memory-protection)
4. [Privilege Separation](#privilege-separation)
5. [Cryptography](#cryptography)
6. [Network Security](#network-security)
7. [Randomization](#randomization)
8. [Audit and Tracing](#audit-and-tracing)

---

## Pledge - System Call Restriction

### Overview

**Pledge** is a system call whitelisting mechanism that allows processes to voluntarily restrict their own system call access (sys/kern/kern_pledge.c).

### Implementation Location
- **Kernel:** sys/kern/kern_pledge.c
- **Header:** sys/sys/pledge.h
- **Man page:** pledge(2)

### How It Works

```c
#include <unistd.h>

int pledge(const char *promises, const char *execpromises);
```

**Parameters:**
- `promises` - Capabilities for current process
- `execpromises` - Capabilities for child processes after exec()

**Return value:**
- 0 on success
- -1 on error (errno set)

### Promise Categories

| Promise | Description | System Calls Allowed |
|---------|-------------|---------------------|
| `stdio` | Standard I/O | read, write, close, dup, fstat, etc. |
| `rpath` | Read filesystem | open(O_RDONLY), stat, readlink, etc. |
| `wpath` | Write filesystem | open(O_WRONLY), unlink, mkdir, etc. |
| `cpath` | Create filesystem paths | rename, link, symlink, etc. |
| `dpath` | Create special files | mknod, mkfifo |
| `tmppath` | Use /tmp | Limited to /tmp directory |
| `inet` | IPv4/IPv6 sockets | socket(AF_INET), listen, connect, etc. |
| `unix` | Unix domain sockets | socket(AF_UNIX) |
| `dns` | DNS queries | Specific to DNS resolution |
| `getpw` | User/group database | getpwnam, getgrnam, etc. |
| `proc` | Process operations | fork, kill, setpgid, etc. |
| `exec` | Execute programs | execve |
| `prot_exec` | mmap/mprotect PROT_EXEC | Memory execution |
| `settime` | Set system time | settimeofday, adjtime |
| `ps` | Process inspection | getpid, getppid, getrusage |
| `vminfo` | Virtual memory info | Inspect memory stats |
| `id` | Change user/group | setuid, setgid, setresuid |
| `tape` | Tape operations | Tape device ioctls |
| `tty` | Terminal operations | ioctl on terminals |
| `recvfd` | Receive file descriptors | recvmsg with SCM_RIGHTS |
| `sendfd` | Send file descriptors | sendmsg with SCM_RIGHTS |
| `flock` | File locking | flock, fcntl F_SETLK |
| `fattr` | Change file attributes | chmod, chown, utimes |
| `chown` | Change ownership | chown, fchown, lchown |
| `audio` | Audio devices | /dev/audio access |
| `video` | Video devices | /dev/video access |
| `bpf` | Berkeley Packet Filter | BPF device access |
| `unveil` | Filesystem unveiling | unveil() calls |
| `error` | Violation returns error | Don't kill on violation |

### Usage Examples

**Simple HTTP client:**
```c
#include <unistd.h>
#include <err.h>

int main() {
    // After network setup, restrict to network I/O only
    if (pledge("stdio inet dns", NULL) == -1)
        err(1, "pledge");

    // Now can only do I/O and network operations
    // Any other system calls will kill the process

    // ... HTTP client code ...

    return 0;
}
```

**File processor:**
```c
#include <unistd.h>
#include <err.h>

int main(int argc, char *argv[]) {
    // Initially need to read files
    if (pledge("stdio rpath", NULL) == -1)
        err(1, "pledge");

    // Open files...
    int fd = open("/etc/config", O_RDONLY);

    // After opening, drop file system access
    if (pledge("stdio", NULL) == -1)
        err(1, "pledge");

    // Now can only do I/O, cannot open more files

    return 0;
}
```

**Daemon with privilege separation:**
```c
int main() {
    // Parent process - needs everything during setup
    setup_networking();
    setup_chroot();

    if (fork() == 0) {
        // Child - unprivileged worker
        if (pledge("stdio inet", NULL) == -1)
            err(1, "pledge");

        worker_loop();  // Cannot do anything but I/O and network
    } else {
        // Parent - privileged master
        if (pledge("stdio proc", NULL) == -1)
            err(1, "pledge");

        master_loop();  // Can manage processes
    }
}
```

### Implementation Details

**Kernel enforcement** (sys/kern/kern_pledge.c):

1. Process calls `pledge()`
2. Kernel parses promise strings
3. Sets bitmask in `struct process`
4. On every system call:
   ```c
   if (pr->ps_pledge) {
       error = pledge_syscall(p, code, &tval);
       if (error) {
           // Kill process with SIGABRT
           sigexit(p, SIGABRT);
       }
   }
   ```

**Data structures:**
```c
struct process {
    uint64_t ps_pledge;        // Current promises
    uint64_t ps_execpledge;    // Exec promises
    // ...
};
```

### Security Benefits

1. **Limit attack surface** - Reduce available system calls
2. **Prevent privilege escalation** - Cannot gain new capabilities
3. **Contain exploits** - Even if compromised, limited damage
4. **Defense in depth** - Additional layer beyond DAC/MAC
5. **Easy to use** - Simple API, minimal overhead

---

## Unveil - Filesystem Access Control

### Overview

**Unveil** restricts filesystem access to specific paths and permissions (sys/kern/kern_pledge.c).

### Implementation Location
- **Kernel:** sys/kern/kern_pledge.c (shares implementation with pledge)
- **Header:** sys/sys/pledge.h
- **Man page:** unveil(2)

### How It Works

```c
#include <unistd.h>

int unveil(const char *path, const char *permissions);
```

**Parameters:**
- `path` - Filesystem path to allow (NULL to lock)
- `permissions` - Access permissions ("r", "w", "x", "c")

**Permissions:**
- `r` - Read access
- `w` - Write access
- `x` - Execute access
- `c` - Create/delete access
- `""` - No access (make path invisible)

### Usage Examples

**Read-only configuration:**
```c
#include <unistd.h>
#include <err.h>

int main() {
    // Allow read access to /etc and /usr/share
    if (unveil("/etc", "r") == -1)
        err(1, "unveil /etc");
    if (unveil("/usr/share", "r") == -1)
        err(1, "unveil /usr/share");

    // Lock unveil list - no more additions
    if (unveil(NULL, NULL) == -1)
        err(1, "unveil lock");

    // Now can only access /etc and /usr/share for reading
    // Any other file access fails with ENOENT

    return 0;
}
```

**Web server:**
```c
int main() {
    // Allow read access to web root
    unveil("/var/www", "r");

    // Allow write access to logs
    unveil("/var/log/httpd", "rwc");

    // Allow execute for CGI
    unveil("/var/www/cgi-bin", "rx");

    // Lock it down
    unveil(NULL, NULL);

    // Combine with pledge
    pledge("stdio rpath wpath cpath inet", NULL);

    httpd_main();
}
```

**Temporary file creator:**
```c
int main() {
    // Allow create/write in /tmp
    unveil("/tmp", "rwc");
    unveil(NULL, NULL);

    pledge("stdio rpath wpath cpath tmppath", NULL);

    // Can only access /tmp
    create_temp_files();
}
```

### Implementation Details

**Path tree structure:**
```c
struct unvname {
    struct unvname *un_child;     // Child nodes
    struct unvname *un_next;      // Sibling nodes
    char *un_name;                // Path component
    uint8_t un_perms;             // Permissions
};
```

**Kernel enforcement:**
1. Process calls `unveil(path, perms)`
2. Kernel builds tree of allowed paths
3. On file access (open, stat, etc.):
   ```c
   error = unveil_check(p, path, requested_perms);
   if (error == ENOENT) {
       // Path not unveiled - deny access
   }
   ```

### Security Benefits

1. **Minimize filesystem exposure** - Only see needed paths
2. **Prevent directory traversal** - Cannot access parent dirs
3. **Simple to audit** - Clear whitelist of accessible paths
4. **Composable with pledge** - Use both for strong restriction
5. **Irreversible** - Cannot regain access once locked

---

## Memory Protection

### W^X (Write XOR Execute)

**Principle:** Memory pages cannot be both writable and executable simultaneously.

**Implementation:**
- **Hardware:** Uses CPU page table protection bits (NX/XD bit)
- **Kernel:** sys/uvm/uvm_map.c enforces W^X
- **Loader:** Maps code as R-X, data as RW-

**Benefits:**
- Prevents code injection attacks
- Stops ROP chain execution in data
- Requires kernel support + hardware

**Enforcement:**
```c
// In sys/uvm/uvm_map.c
if ((prot & PROT_WRITE) && (prot & PROT_EXEC)) {
    // Deny - cannot be both writable and executable
    return EACCES;
}
```

### ASLR (Address Space Layout Randomization)

**Randomizes memory layout:**
- Stack location
- Heap location
- Shared library addresses
- Executable base (PIE - Position Independent Executable)
- Memory mappings (mmap)

**Implementation:**
- **Kernel:** sys/kern/kern_exec.c
- **Randomness:** arc4random() for offsets
- **Range:** Architecture-dependent (typically 28-32 bits entropy)

**ASLR regions:**
```c
// Example ASLR offsets (amd64)
stack_base = USRSTACK - random(256MB);
heap_base = data_end + random(256MB);
lib_base = 0x0000800000000000 + random(1GB);
exec_base = random(16MB);  // PIE executables
```

### Stack Protection

**Stack canaries:**
- Random value placed before return address
- Checked on function return
- Detects stack buffer overflows

**Implementation:**
- **Compiler:** GCC/Clang insert canaries (-fstack-protector)
- **Runtime:** libc initializes canary at startup
- **Detection:** __stack_chk_fail() called on mismatch

```c
// Compiler-generated code
void function() {
    long canary = __stack_chk_guard;
    char buffer[256];

    // ... function body ...

    if (canary != __stack_chk_guard)
        __stack_chk_fail();  // Stack overflow detected
}
```

### Guard Pages

**Unmapped pages between regions:**
- Detect buffer overflows
- Catch stack overflow
- Prevent heap spray attacks

**Implementation:**
- Automatically inserted by kernel (sys/uvm/uvm_map.c)
- Typically one page (4KB) gaps
- Access triggers SIGSEGV

### Memory Protections Summary

| Protection | Purpose | Implementation |
|-----------|---------|----------------|
| W^X | Prevent code injection | Page table NX bit |
| ASLR | Randomize addresses | Kernel exec loader |
| Stack canaries | Detect overflows | Compiler + libc |
| Guard pages | Catch buffer overruns | Kernel VM |
| RELRO | Read-only relocations | Linker |
| PIE | Randomize executable | Compiler + linker |

---

## Privilege Separation

### Concept

**Split programs into multiple processes:**
- **Privileged process:** Minimal code, high privileges
- **Unprivileged process:** Complex code, low privileges
- **IPC:** Communication via sockets/pipes

### Examples in OpenBSD

**sshd (SSH daemon):**
```
sshd (root)
  ├─> Monitor process (root, minimal code)
  │   └─> Only handles authentication
  └─> Child process (nobody user)
      └─> Handles network protocol
          └─> Chrooted, pledge restricted
```

**httpd (web server):**
```
httpd (root) - parent
  ├─> Logger process (www user)
  │   └─> pledge("stdio rpath wpath cpath")
  │   └─> Only writes logs
  └─> Worker processes (www user)
      └─> pledge("stdio rpath inet")
      └─> Serve HTTP requests
      └─> unveil("/var/www", "r")
```

**smtpd (mail server):**
```
smtpd (root) - parent
  ├─> Queue process (_smtpq user)
  ├─> SMTP process (_smtpd user)
  ├─> MTA process (_smtpd user)
  └─> MDA process (_smtpd user)
```

### Implementation Pattern

```c
int main() {
    int sock[2];
    socketpair(AF_UNIX, SOCK_STREAM, 0, sock);

    switch (fork()) {
    case -1:
        err(1, "fork");

    case 0:
        /* Child - unprivileged worker */
        close(sock[0]);

        // Drop privileges
        setuid(NOBODY_UID);

        // Restrict capabilities
        pledge("stdio", NULL);

        // Do complex work
        worker(sock[1]);
        exit(0);

    default:
        /* Parent - privileged master */
        close(sock[1]);

        // Restrict capabilities
        pledge("stdio proc", NULL);

        // Handle privileged operations only
        master(sock[0]);
    }
}
```

### Benefits

1. **Minimize privileged code** - Less code running as root
2. **Isolate complex code** - Parsing in unprivileged process
3. **Limit blast radius** - Compromise doesn't gain root
4. **Defense in depth** - Multiple security boundaries

---

## Cryptography

### LibreSSL

**Fork of OpenSSL** with focus on:
- Code cleanup and simplification
- Removal of legacy code
- Modern API design
- Security-first approach

**Location:** lib/libssl/, lib/libcrypto/

### Cryptographic Algorithms

**Symmetric Encryption:**
- **AES** - 128, 192, 256-bit (sys/crypto/aes.c)
- **ChaCha20** - Stream cipher (sys/crypto/chacha.c)
- **Blowfish** - Legacy support (sys/crypto/blowfish.c)

**Hash Functions:**
- **SHA-2** - SHA-256, SHA-384, SHA-512 (sys/crypto/sha2.c)
- **SHA-1** - Legacy (deprecated for security)
- **HMAC** - Keyed hash (sys/crypto/hmac.c)

**Public Key:**
- **RSA** - 2048, 4096-bit minimum
- **ECDSA** - Elliptic curve signatures
- **Ed25519** - Modern EdDSA
- **X25519** - Key exchange

**Key Derivation:**
- **bcrypt** - Password hashing (lib/libc/crypt/bcrypt.c)
- **PBKDF2** - Password-based KDF
- **HKDF** - HMAC-based KDF

### Random Number Generation

**arc4random() family:**
- **ChaCha20-based** PRNG
- **Automatically reseeded** from kernel entropy
- **Fork-safe** - Reseeds after fork()
- **Thread-safe** - No locking required

**Kernel entropy:**
- Hardware RNG (RDRAND on x86)
- Interrupt timing
- Disk I/O timing
- Network packet timing
- Mouse/keyboard timing

**Implementation:** sys/dev/rnd.c

### Cryptographic APIs

**User space (LibreSSL):**
```c
#include <openssl/evp.h>
#include <openssl/aes.h>

// AES encryption
EVP_CIPHER_CTX *ctx = EVP_CIPHER_CTX_new();
EVP_EncryptInit_ex(ctx, EVP_aes_256_cbc(), NULL, key, iv);
EVP_EncryptUpdate(ctx, ciphertext, &len, plaintext, plaintext_len);
```

**Kernel crypto:**
```c
// IPsec crypto (sys/netinet/ip_esp.c)
struct cryptop *crp;
crp = crypto_getreq(1);  // Allocate crypto operation
crp->crp_op = CRYPTO_OP_ENCRYPT;
crp->crp_alg = CRYPTO_AES_CBC;
crypto_dispatch(crp);  // Submit to crypto framework
```

---

## Network Security

### Packet Filter (pf)

**Location:** sys/net/pf*.c

**Features:**
- Stateful packet filtering
- NAT and redirection
- Traffic shaping
- Load balancing
- Logging

**Example ruleset:**
```
# /etc/pf.conf
block all
pass in on egress proto tcp to port 80
pass in on egress proto tcp to port 443
pass out all keep state
```

### IPsec

**Protocol support:**
- **ESP** - Encapsulating Security Payload (encryption)
- **AH** - Authentication Header (authentication)
- **IKEv2** - Key exchange (isakmpd/iked)

**Implementation:**
- sys/netinet/ip_esp.c
- sys/netinet/ip_ah.c
- sys/netinet/ip_ipsp.c

### Network Stack Hardening

**SYN flood protection:**
- SYN cookies
- SYN cache
- Connection rate limiting

**Fragment handling:**
- Fragment reassembly limits
- Overlap detection
- Timeout enforcement

**TCP hardening:**
- ISN randomization
- Timestamp randomization
- TCP MD5 signatures

---

## Randomization

### Sources of Entropy

1. **Hardware RNG** - RDRAND/RDSEED on modern CPUs
2. **Interrupt timing** - Unpredictable timing
3. **Disk I/O** - Seek timing variations
4. **Network** - Packet arrival timing
5. **User input** - Keyboard/mouse events

### Random Number APIs

**User space:**
```c
#include <stdlib.h>

uint32_t arc4random(void);
void arc4random_buf(void *buf, size_t nbytes);
uint32_t arc4random_uniform(uint32_t upper_bound);
```

**Kernel space:**
```c
#include <dev/rndvar.h>

void arc4random_buf(void *buf, size_t nbytes);
uint32_t arc4random(void);
```

### Applications of Randomness

- **ASLR** - Memory layout randomization
- **TCP ISN** - Initial sequence numbers
- **DNS ID** - Query identifiers
- **PIDs** - Process IDs (partially random)
- **Port selection** - Ephemeral port selection
- **Session IDs** - Web session tokens

---

## Audit and Tracing

### ktrace - Kernel Tracing

**System call tracing:**
```bash
# Trace a program
ktrace program args

# View trace
kdump

# Trace specific process
ktrace -p pid
```

**What it traces:**
- System calls
- Signals
- I/O operations
- Process events (fork, exec, exit)
- Namei operations (pathname lookup)

**Implementation:** sys/kern/kern_ktrace.c

### aucat - Audio Tracing

**Audio system auditing and debugging**

### lastcomm - Command Accounting

**Tracks executed commands:**
- Command name
- User
- Terminal
- Exit status
- Resource usage

**Implementation:** /var/account/acct

---

## Security Best Practices

### For Developers

1. **Use pledge() and unveil()** in all programs
2. **Privilege separation** for complex daemons
3. **Check return values** - Handle errors
4. **Avoid fixed buffers** - Use dynamic allocation
5. **Use strlcpy/strlcat** - Not strcpy/strcat
6. **arc4random()** - Not rand()
7. **Explicit_bzero()** - Clear sensitive data

### For System Administrators

1. **Minimal services** - Disable unused daemons
2. **Use pf** - Configure firewall
3. **Regular updates** - Apply security patches
4. **Monitor logs** - Check /var/log
5. **Strong passwords** - Use password managers
6. **Encrypted disks** - Full disk encryption
7. **Secure boot** - Verify boot chain

### For Users

1. **Keep system updated**
2. **Use strong passphrases**
3. **Enable full disk encryption**
4. **Be cautious with permissions**
5. **Review running processes**

---

## Security Resources

### Documentation
- **Man pages:** pledge(2), unveil(2), pf.conf(5)
- **Website:** https://www.openbsd.org/security.html
- **Mailing lists:** security@openbsd.org

### Security Announcements
- Regular errata updates
- Security advisories
- CVE tracking

---

*OpenBSD Security Documentation*
*Comprehensive Security Reference*
