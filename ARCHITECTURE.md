# OpenBSD System Architecture

## Overview

This document provides an in-depth analysis of the OpenBSD operating system architecture, focusing on the kernel design, subsystem interactions, and architectural decisions.

---

## Table of Contents

1. [Kernel Architecture](#kernel-architecture)
2. [Process Management](#process-management)
3. [Memory Management (UVM)](#memory-management-uvm)
4. [File System Architecture](#file-system-architecture)
5. [Network Stack Architecture](#network-stack-architecture)
6. [Device Driver Framework](#device-driver-framework)
7. [Security Architecture](#security-architecture)
8. [Boot Process](#boot-process)

---

## Kernel Architecture

### Design Philosophy

OpenBSD uses a **monolithic kernel** architecture with modular components:

- **Single address space** for kernel code
- **Loadable kernel modules** (limited use compared to other systems)
- **Tight integration** between subsystems for performance
- **Clear abstractions** for portability
- **Security by design** at every layer

### Kernel Layout

```
Kernel Address Space
┌─────────────────────────────────────┐  High Memory
│      Kernel Text (Code)             │
│      - .text section                │
│      - Read-only, executable        │
├─────────────────────────────────────┤
│      Kernel Read-Only Data          │
│      - .rodata section              │
├─────────────────────────────────────┤
│      Kernel Data                    │
│      - .data section                │
│      - Global variables             │
├─────────────────────────────────────┤
│      Kernel BSS                     │
│      - Uninitialized data           │
├─────────────────────────────────────┤
│      Kernel Heap                    │
│      - Dynamic memory allocation    │
│      - malloc/free                  │
├─────────────────────────────────────┤
│      Kernel Stacks                  │
│      - Per-process kernel stacks    │
│      - Interrupt stacks             │
├─────────────────────────────────────┤
│      Direct-Mapped Physical Memory  │
│      - All physical RAM mapped      │
│      - On 64-bit architectures      │
└─────────────────────────────────────┘  Low Memory
```

### Subsystem Organization

```
┌──────────────────────────────────────────────────────────┐
│                    System Call Interface                 │
│              (sys/kern/syscalls.c, syscalls.master)      │
└────────────────────┬─────────────────────────────────────┘
                     │
    ┌────────────────┼────────────────┬─────────────────┐
    │                │                │                 │
┌───▼────┐    ┌──────▼──────┐   ┌────▼──────┐   ┌─────▼────┐
│Process │    │   Memory    │   │   File    │   │ Network  │
│  Mgmt  │    │Management   │   │  System   │   │  Stack   │
│        │    │    (UVM)    │   │   (VFS)   │   │          │
└───┬────┘    └──────┬──────┘   └────┬──────┘   └─────┬────┘
    │                │               │                 │
    └────────────────┼───────────────┴─────────────────┘
                     │
            ┌────────▼────────┐
            │  Device Drivers │
            │   (sys/dev/)    │
            └────────┬────────┘
                     │
            ┌────────▼────────┐
            │   Hardware      │
            │  Abstraction    │
            │  (sys/arch/)    │
            └─────────────────┘
```

---

## Process Management

### Process Structure

Each process is represented by `struct proc` (sys/sys/proc.h):

```c
struct proc {
    LIST_ENTRY(proc) p_list;        // Process list
    struct process  *p_p;           // Parent process group

    // Scheduling
    u_char    p_priority;           // Process priority
    u_char    p_usrpri;            // User-mode priority
    int       p_stat;              // Process state (SRUN, SSLEEP, etc.)

    // Memory management
    struct vmspace *p_vmspace;     // Address space

    // Credentials
    struct ucred *p_ucred;         // User credentials

    // Signal handling
    sigset_t p_sigmask;            // Signal mask
    sigset_t p_siglist;            // Pending signals

    // File descriptors
    struct filedesc *p_fd;         // Open files

    // Resource usage
    struct rusage p_ru;            // Resource usage stats
};
```

### Process States

```
    NEW
     │
     ▼
   RUNNABLE ←──────┐
     │             │
     ▼             │
   RUNNING        │
     │             │
     ├─→ SLEEPING ─┘
     │
     ├─→ STOPPED
     │
     ▼
   ZOMBIE
     │
     ▼
   DEAD
```

**State Descriptions:**
- **SIDL** - Process being created
- **SRUN** - Runnable, waiting for CPU
- **SSLEEP** - Sleeping on an address
- **SSTOP** - Stopped (debugger)
- **SZOMB** - Zombie (awaiting parent wait())
- **SDEAD** - Process terminated

### Scheduling

OpenBSD uses a **multi-level feedback queue** scheduler (sys/kern/sched_bsd.c):

**Priority Levels:**
- **0-31**: Kernel priorities (interrupts, real-time)
- **32-127**: User priorities (time-shared)

**Scheduling Algorithm:**
1. Processes start at base priority
2. CPU-bound processes get lower priority
3. I/O-bound processes get higher priority
4. Priority decays with CPU usage
5. Round-robin within priority level

**Priority Calculation:**
```
priority = base_priority + recent_cpu_usage/4 + nice*2
```

### Context Switching

Context switch flow (sys/kern/kern_synch.c):

```
1. Save current process state
   - CPU registers
   - Program counter
   - Stack pointer
   - FPU state

2. Select next process
   - Scan runqueue
   - Pick highest priority
   - Round-robin if equal

3. Restore new process state
   - Load registers
   - Switch page tables
   - Update kernel stack

4. Jump to new process
```

---

## Memory Management (UVM)

### UVM Architecture

**UVM (Unified Virtual Memory)** manages all memory in OpenBSD (sys/uvm/):

```
┌─────────────────────────────────────────────────┐
│          Virtual Address Space                  │
│  (per-process view of memory)                   │
└───────────────┬─────────────────────────────────┘
                │
        ┌───────▼───────┐
        │   VM Map      │  (sys/uvm/uvm_map.c)
        │  Entries      │  - Virtual address mappings
        └───────┬───────┘  - Protection, sharing
                │
        ┌───────▼───────┐
        │   VM Object   │  (sys/uvm/uvm_object.c)
        │               │  - Backing store abstraction
        └───────┬───────┘  - Files, swap, anonymous
                │
        ┌───────▼───────┐
        │   VM Pages    │  (sys/uvm/uvm_page.c)
        │               │  - Physical page management
        └───────┬───────┘  - Page states, queues
                │
        ┌───────▼───────┐
        │  Physical     │
        │  Memory       │
        └───────────────┘
```

### Address Space Layout

**64-bit Process Layout (amd64):**

```
0xFFFFFFFFFFFFFFFF  ┌───────────────────┐
                    │   Kernel Space    │
                    │  (not accessible) │
0x0000800000000000  ├───────────────────┤
                    │      Stack        │
                    │        ↓          │
                    ├───────────────────┤
                    │                   │
                    │   (unallocated)   │
                    │                   │
                    ├───────────────────┤
                    │        ↑          │
                    │       Heap        │
                    ├───────────────────┤
                    │       BSS         │
                    │  (uninitialized)  │
                    ├───────────────────┤
                    │       Data        │
                    │   (initialized)   │
                    ├───────────────────┤
                    │       Text        │
                    │   (code, r-x)     │
0x0000000000000000  └───────────────────┘
```

### Page Management

**Page States:**
- **Active** - Recently accessed, in use
- **Inactive** - Not recently used, candidate for eviction
- **Wired** - Locked in memory (kernel buffers, DMA)
- **Free** - Available for allocation
- **Cache** - Clean pages, can be reused

**Page Fault Handling** (sys/uvm/uvm_fault.c):

```
Page Fault
    │
    ├─→ Valid mapping?
    │   ├─ No → SIGSEGV
    │   └─ Yes ↓
    │
    ├─→ Page in memory?
    │   ├─ Yes → Update TLB
    │   └─ No ↓
    │
    ├─→ Copy-on-Write?
    │   ├─ Yes → Allocate new page, copy
    │   └─ No ↓
    │
    ├─→ In swap?
    │   ├─ Yes → Read from swap
    │   └─ No ↓
    │
    ├─→ File-backed?
    │   ├─ Yes → Read from file
    │   └─ No → Allocate zero page
    │
    └─→ Update page tables
```

### Memory Allocator

**Kernel Memory Allocation:**

1. **malloc/free** (sys/kern/kern_malloc.c)
   - Small allocations (< 1 page)
   - Type-based allocation
   - Statistics tracking

2. **Pool allocator** (sys/kern/subr_pool.c)
   - Fixed-size objects
   - Efficient allocation/free
   - Low fragmentation

3. **Page allocator** (sys/uvm/uvm_page.c)
   - Physical page allocation
   - Free list management
   - DMA-capable pages

---

## File System Architecture

### Virtual File System (VFS)

The VFS layer provides a common interface to different file systems (sys/kern/vfs_*.c):

```
┌─────────────────────────────────────────────────┐
│        System Calls (open, read, write)         │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│          File Descriptor Layer                  │
│    (sys/kern/kern_descrip.c)                    │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│             VFS Layer                           │
│    (sys/kern/vfs_*.c)                          │
│    - vnode operations                           │
│    - pathname lookup                            │
│    - mount management                           │
└────┬────────────┬────────────┬──────────────────┘
     │            │            │
┌────▼───┐   ┌───▼────┐  ┌────▼────┐
│  UFS   │   │  NFS   │  │ MSDOS   │  (File Systems)
└────┬───┘   └───┬────┘  └────┬────┘
     │            │            │
┌────▼────────────▼────────────▼──────────────────┐
│          Buffer Cache                           │
│    (sys/kern/vfs_bio.c)                        │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│          Device Drivers                         │
└─────────────────────────────────────────────────┘
```

### Vnode Structure

**Vnode** - Virtual inode representing a file:

```c
struct vnode {
    struct vops *v_op;           // Operations vector
    enum vtype v_type;           // File type (VREG, VDIR, etc.)
    u_int v_flag;               // Flags

    struct mount *v_mount;       // Mount point
    void *v_data;               // FS-specific data

    struct uvm_object v_uobj;    // VM object for mmap

    int v_usecount;             // Reference count
    int v_writecount;           // Writers count
};
```

### File Operations

**VFS Operations** (vnode operations):

```c
struct vops {
    int (*vop_lookup)(struct vnode *, struct vnode **,
                      struct componentname *);
    int (*vop_create)(struct vnode *, struct vnode **,
                      struct componentname *, struct vattr *);
    int (*vop_open)(struct vnode *, int, struct ucred *);
    int (*vop_close)(struct vnode *, int, struct ucred *);
    int (*vop_read)(struct vnode *, struct uio *, int);
    int (*vop_write)(struct vnode *, struct uio *, int);
    // ... many more operations
};
```

### Buffer Cache

The buffer cache (sys/kern/vfs_bio.c) caches disk blocks:

**Features:**
- **Caches disk blocks** in memory
- **Write-back** or **write-through** modes
- **Hash table** for fast lookup
- **LRU replacement** policy
- **Dirty buffer flushing** (sync daemon)

---

## Network Stack Architecture

### Protocol Stack

```
┌─────────────────────────────────────────────────┐
│        Application Layer                        │
│    (user space - sockets API)                   │
└───────────────────┬─────────────────────────────┘
                    │ (system calls)
┌───────────────────▼─────────────────────────────┐
│        Socket Layer                             │
│    (sys/kern/uipc_socket.c)                     │
│    - socket buffer management                   │
│    - connection management                      │
└────┬───────────────────────────────────────┬────┘
     │                                       │
┌────▼─────────┐                    ┌───────▼─────┐
│ TCP/UDP      │                    │  Raw        │
│ (transport)  │                    │  Sockets    │
│ sys/netinet/ │                    └─────────────┘
└────┬─────────┘
     │
┌────▼─────────────────────────────────────────────┐
│        IP Layer                                  │
│    (sys/netinet/ip_*.c)                         │
│    - routing, forwarding                         │
│    - fragmentation/reassembly                    │
│    - IPsec processing                            │
└────┬─────────────────────────────────────────────┘
     │
┌────▼─────────────────────────────────────────────┐
│        Link Layer                                │
│    (sys/net/if.c, if_ethersubr.c)               │
│    - Ethernet framing                            │
│    - ARP                                         │
└────┬─────────────────────────────────────────────┘
     │
┌────▼─────────────────────────────────────────────┐
│        Network Device Drivers                    │
│    (sys/dev/pci/, sys/dev/usb/)                 │
└──────────────────────────────────────────────────┘
```

### Packet Flow

**Receive Path:**

```
1. Hardware interrupt
   └─> Device driver interrupt handler
       └─> Allocate mbuf (memory buffer)
           └─> Copy packet from NIC
               └─> Queue to protocol input
                   └─> Software interrupt (netisr)
                       └─> Link layer processing
                           └─> IP layer processing
                               └─> Transport layer (TCP/UDP)
                                   └─> Socket buffer
                                       └─> Wake application
```

**Transmit Path:**

```
1. Application write() to socket
   └─> Copy data to socket buffer
       └─> Protocol output (TCP/UDP)
           └─> Add transport header
               └─> IP output
                   └─> Routing lookup
                       └─> Add IP header
                           └─> Link layer output
                               └─> Add Ethernet header
                                   └─> Device driver transmit
                                       └─> DMA to NIC
```

### mbuf System

**mbuf** - Network memory buffer (sys/sys/mbuf.h):

```
┌──────────────┐
│  mbuf header │  - Packet metadata
├──────────────┤
│  m_data  →   │  - Pointer to data
├──────────────┤
│  m_next  →   │  - Next mbuf in chain
├──────────────┤
│  m_nextpkt → │  - Next packet in queue
├──────────────┤
│     data     │  - Actual packet data
│     ...      │
└──────────────┘
```

**Types:**
- **M_PKTHDR** - Packet header mbuf
- **M_EXT** - External data storage (cluster)
- **M_EOR** - End of record marker

---

## Device Driver Framework

### Driver Architecture

```
┌─────────────────────────────────────────────────┐
│         Device Driver                           │
│    (sys/dev/pci/if_em.c, etc.)                 │
├─────────────────────────────────────────────────┤
│    - Probe/attach/detach functions              │
│    - Interrupt handlers                         │
│    - DMA management                             │
│    - Device-specific operations                 │
└────────────┬────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────┐
│         Bus Framework                           │
│    (sys/dev/pci/, sys/dev/usb/)                │
├─────────────────────────────────────────────────┤
│    - Device enumeration                         │
│    - Resource allocation                        │
│    - Interrupt routing                          │
└────────────┬────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────┐
│    Hardware Abstraction (sys/arch/)             │
└─────────────────────────────────────────────────┘
```

### Driver Registration

**autoconf** - Automatic configuration (sys/kern/subr_autoconf.c):

```c
// Driver declaration
struct cfdriver em_cd = {
    NULL, "em", DV_IFNET
};

struct cfattach em_ca = {
    sizeof(struct em_softc),
    em_probe,
    em_attach,
    em_detach
};

// Probe function - detect device
int em_probe(struct device *parent, void *match, void *aux) {
    // Check if device is supported
    // Return 1 if match, 0 otherwise
}

// Attach function - initialize device
void em_attach(struct device *parent, struct device *self, void *aux) {
    // Allocate resources
    // Map I/O space
    // Setup interrupts
    // Register device
}
```

---

## Security Architecture

### Multi-Layer Security Model

```
┌─────────────────────────────────────────────────┐
│     Application Security                        │
│  - pledge() - system call whitelisting          │
│  - unveil() - filesystem access control         │
└────────────┬────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────┐
│     Process Security                            │
│  - Privilege separation                         │
│  - Credential management                        │
│  - chroot jails                                 │
└────────────┬────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────┐
│     Memory Security                             │
│  - W^X (write XOR execute)                      │
│  - ASLR (address randomization)                 │
│  - Guard pages                                  │
│  - Stack protection                             │
└────────────┬────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────┐
│     Kernel Security                             │
│  - Kernel W^X                                   │
│  - Kernel ASLR                                  │
│  - Restricted DMA                               │
└─────────────────────────────────────────────────┘
```

### Pledge System

Implementation (sys/kern/kern_pledge.c):

**System call filtering:**
1. Process calls `pledge(promises, execpromises)`
2. Kernel stores promise bitmask in process structure
3. On each system call, kernel checks if allowed
4. If not allowed, process terminated with SIGABRT

**Promise categories** (64 different promises):
- File system access (rpath, wpath, cpath, etc.)
- Network access (inet, unix, dns)
- Process operations (proc, exec, settime)
- System operations (vminfo, ps, audio)

---

## Boot Process

### Boot Sequence

```
1. BIOS/UEFI
   └─> Boot loader (sys/stand/)
       ├─> Load kernel
       ├─> Parse boot arguments
       └─> Jump to kernel entry
           │
2. Kernel Entry (sys/arch/*/locore.S)
   └─> Assembly initialization
       ├─> Setup page tables
       ├─> Enable MMU
       └─> Jump to C code
           │
3. Kernel Initialization (sys/kern/init_main.c)
   └─> main()
       ├─> CPU initialization
       ├─> Memory detection
       ├─> Device probing (autoconf)
       ├─> File system mounting (/)
       ├─> Process 0 (swapper)
       ├─> Process 1 (init)
       └─> Start scheduler
           │
4. Init Process (sbin/init/)
   └─> /sbin/init
       ├─> Single-user or multi-user mode
       ├─> Run /etc/rc (startup script)
       ├─> Mount file systems
       ├─> Start daemons
       └─> Spawn login sessions
```

### Autoconf Process

**Device Detection** (sys/kern/subr_autoconf.c):

1. **Mainbus attachment** - Root of device tree
2. **Bus enumeration** - Scan PCI, USB, etc.
3. **Driver probing** - Call probe functions
4. **Device attachment** - Call attach functions
5. **Build device tree** - Create /dev entries

---

## Performance Considerations

### Optimization Strategies

1. **Zero-copy Networking**
   - sendfile() system call
   - DMA directly to NIC

2. **Soft Updates** (FFS)
   - Delayed metadata updates
   - Ordering constraints
   - Crash recovery

3. **Buffer Cache Tuning**
   - Adaptive cache size
   - Read-ahead
   - Write clustering

4. **Interrupt Mitigation**
   - Interrupt coalescing
   - NAPI-like polling
   - Deferred processing

---

## Portability

### Architecture Abstraction

**Machine-Independent Code** (MI):
- sys/kern/, sys/net/, sys/uvm/
- Portable C code
- Standard interfaces

**Machine-Dependent Code** (MD):
- sys/arch/*/
- Assembly code
- Hardware-specific operations

**Portability Mechanisms:**
- Conditional compilation (#ifdef)
- Function pointers for arch-specific ops
- Standard interfaces (pmap, bus_space)

---

*OpenBSD Architecture Documentation*
*Comprehensive System Design Reference*
