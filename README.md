#### Zevo JAB: The Ethical Hacker in DevSecOps:

---

<h3>Try messing up your own computer first; with authorization, go ahead and mess up other people's computers too.</h3>

---

### Zevo JAB: The kernel KOKO produces this is a Shit Boot.

<img width="1366" height="741" alt="23" src="https://github.com/user-attachments/assets/1eb9669b-66b5-4a91-a39d-44c5b9054f92" />

---

https://github.com/user-attachments/assets/fc752274-54bc-4497-a6ab-9d8c8284cedc

---

### This is a Dmesg Boot UEFI of a Fedora 45 (7.3.9-300.fc45.x86_64) kernel and initramfs inside QEMU (i440FX + PIIX) with rd.break on the kernel command line, captured via the serial console (ttyS0).

---

<h3>

qemu-system-x86_64 \
-kernel vmlinuz/vmlinuz-7.3.9-300.fc45.x86_64 \
-initrd initramfs/initramfs-7.3.9-300.fc45.x86_64.img  \
-m 2048 \
-serial stdio \
-display gtk,zoom-to-fit=on \
-netdev user,id=net0 \
-device virtio-net-pci,netdev=net0 \
-append "console=ttyS0 rd.break"

</h3>

---

```text
evolutia@fedora:~/Documents/fedora-43$ qemu-system-x86_64 -kernel vmlinuz/vmlinuz-7.3.9-300.fc45.x86_64 -initrd initramfs/initramfs-7.3.9-300.fc45.x86_64.img  -m 2048 -serial stdio -display gtk,zoom-to-fit=on -netdev user,id=net0 -device virtio-net-pci,netdev=net0 -append "console=ttyS0 rd.break"
[    0.000000] Linux version 7.3.9-300.fc45.x86_64 (mockbuild@a64bea9368b84bfaa8ec39b2982e1740) (gcc (GCC) 16.2.1 20261029 (Red Hat 16.2.1-3), GNU ld version 2.47.20260726) #1 SMP PREEMPT_DYNAMIC Mon Dec 14 15:21:30 UTC 2026
[    0.000000] Command line: console=ttyS0 rd.break
[    0.000000] BIOS-provided physical RAM map:
[    0.000000] BIOS-e820: [mem 0x0000000000000000-0x000000000009fbff]  System RAM
[    0.000000] BIOS-e820: [mem 0x000000000009fc00-0x000000000009ffff]  device reserved
[    0.000000] BIOS-e820: [gap 0x00000000000a0000-0x00000000000effff]
[    0.000000] BIOS-e820: [mem 0x00000000000f0000-0x00000000000fffff]  device reserved
[    0.000000] BIOS-e820: [mem 0x0000000000100000-0x000000007ffdffff]  System RAM
[    0.000000] BIOS-e820: [mem 0x000000007ffe0000-0x000000007fffffff]  device reserved
[    0.000000] BIOS-e820: [gap 0x0000000080000000-0x00000000fffbffff]
[    0.000000] BIOS-e820: [mem 0x00000000fffc0000-0x00000000ffffffff]  device reserved
[    0.000000] BIOS-e820: [gap 0x0000000100000000-0x000000fcffffffff]
[    0.000000] BIOS-e820: [mem 0x000000fd00000000-0x000000ffffffffff]  device reserved
[    0.000000] NX (Execute Disable) protection: active
[    0.000000] APIC: Static calls initialized
[    0.000000] DMI: SMBIOS 2.8 present.
[    0.000000] DMI: QEMU Standard PC (i440FX + PIIX, 1996), BIOS 1.17.0-17.fc45 06/10/2025
[    0.000000] DMI: Memory slots populated: 1/1
[    0.000000] tsc: Fast TSC calibration failed
[    0.000000] last_pfn = 0x7ffe0 max_arch_pfn = 0x400000000
[    0.000000] MTRR map: 4 entries (3 fixed + 1 variable; max 19), built from 8 variable MTRRs
[    0.000000] x86/PAT: Configuration [0-7]: WB  WC  UC- UC  WB  WP  UC- WT  
[    0.000000] found SMP MP-table at [mem 0x000f54e0-0x000f54ef]
[    0.000000] RAMDISK: [mem 0x7a5c8000-0x7ffdffff]
[    0.000000] ACPI: Early table checksum verification disabled
[    0.000000] ACPI: RSDP 0x00000000000F5320 000014 (v00 BOCHS )
[    0.000000] ACPI: RSDT 0x000000007FFE2329 000034 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.000000] ACPI: FACP 0x000000007FFE21DD 000074 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.000000] ACPI: DSDT 0x000000007FFE0040 00219D (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.000000] ACPI: FACS 0x000000007FFE0000 000040
[    0.000000] ACPI: APIC 0x000000007FFE2251 000078 (v03 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.000000] ACPI: HPET 0x000000007FFE22C9 000038 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.000000] ACPI: WAET 0x000000007FFE2301 000028 (v01 BOCHS  BXPC     00000001 BXPC 00000001)
[    0.000000] ACPI: Reserving FACP table memory at [mem 0x7ffe21dd-0x7ffe2250]
[    0.000000] ACPI: Reserving DSDT table memory at [mem 0x7ffe0040-0x7ffe21dc]
[    0.000000] ACPI: Reserving FACS table memory at [mem 0x7ffe0000-0x7ffe003f]
[    0.000000] ACPI: Reserving APIC table memory at [mem 0x7ffe2251-0x7ffe22c8]
[    0.000000] ACPI: Reserving HPET table memory at [mem 0x7ffe22c9-0x7ffe2300]
[    0.000000] ACPI: Reserving WAET table memory at [mem 0x7ffe2301-0x7ffe2328]
[    0.000000] No NUMA configuration found
[    0.000000] Faking a node at [mem 0x0000000000000000-0x000000007ffdffff]
[    0.000000] NODE_DATA(0) allocated [mem 0x7a59cf80-0x7a5c7fff]
[    0.000000] ACPI: PM-Timer IO Port: 0x608
[    0.000000] ACPI: LAPIC_NMI (acpi_id[0xff] dfl dfl lint[0x1])
[    0.000000] IOAPIC[0]: apic_id 0, version 32, address 0xfec00000, GSI 0-23
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 5 global_irq 5 high level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 9 global_irq 9 high level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 10 global_irq 10 high level)
[    0.000000] ACPI: INT_SRC_OVR (bus 0 bus_irq 11 global_irq 11 high level)
[    0.000000] ACPI: Using ACPI (MADT) for SMP configuration information
[    0.000000] ACPI: HPET id: 0x8086a201 base: 0xfed00000
[    0.000000] CPU topo: Max. logical packages:   1
[    0.000000] CPU topo: Max. logical nodes:      1
[    0.000000] CPU topo: Num. nodes per package:  1
[    0.000000] CPU topo: Max. logical dies:       1
[    0.000000] CPU topo: Max. dies per package:   1
[    0.000000] CPU topo: Max. threads per core:   1
[    0.000000] CPU topo: Num. cores per package:     1
[    0.000000] CPU topo: Num. threads per package:   1
[    0.000000] CPU topo: Allowing 1 present CPUs plus 0 hotplug CPUs
[    0.000000] PM: hibernation: Registered nosave memory: [mem 0x00000000-0x00000fff]
[    0.000000] PM: hibernation: Registered nosave memory: [mem 0x0009f000-0x000fffff]
[    0.000000] [gap 0x80000000-0xfffbffff] available for PCI devices
[    0.000000] Booting paravirtualized kernel on bare hardware
[    0.000000] clocksource: refined-jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1910969940391419 ns
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000000001000-0x0000000000ffffff]
[    0.000000]   DMA32    [mem 0x0000000001000000-0x000000007ffdffff]
[    0.000000]   Normal   empty
[    0.000000]   Device   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000001000-0x000000000009efff]
[    0.000000]   node   0: [mem 0x0000000000100000-0x000000007ffdffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000001000-0x000000007ffdffff]
[    0.000000] On node 0, zone DMA: 1 pages in unavailable ranges
[    0.000000] On node 0, zone DMA: 97 pages in unavailable ranges
[    0.000000] On node 0, zone DMA32: 32 pages in unavailable ranges
[    0.000000] setup_percpu: NR_CPUS:8192 nr_cpumask_bits:1 nr_cpu_ids:1 nr_node_ids:1
[    0.000000] percpu: Embedded 85 pages/cpu s225280 r8192 d114688 u2097152
[    0.000000] Kernel command line: console=ttyS0 rd.break
[    0.000000] printk: log buffer data + meta data: 262144 + 1114112 = 1376256 bytes
[    0.000000] Dentry cache hash table entries: 262144 (order: 9, 2097152 bytes, linear)
[    0.000000] Inode-cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Fallback order for Node 0: 0 
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 524158
[    0.000000] Policy zone: DMA32
[    0.000000] mem auto-init: stack:all(zero), heap alloc:on, heap free:off
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] ftrace: allocating 65369 entries in 256 pages
[    0.000000] ftrace: allocated 256 pages with 1 groups
[    0.000000] Dynamic Preempt: lazy
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] rcu: 	RCU event tracing is enabled.
[    0.000000] rcu: 	RCU restricting CPUs from NR_CPUS=8192 to nr_cpu_ids=1.
[    0.000000] 	Trampoline variant of Tasks RCU enabled.
[    0.000000] 	Rude variant of Tasks RCU enabled.
[    0.000000] 	Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 100 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=1
[    0.000000] RCU Tasks: Setting shift to 0 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=1.
[    0.000000] RCU Tasks Rude: Setting shift to 0 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=1.
[    0.000000] NR_IRQS: 524544, nr_irqs: 256, preallocated irqs: 16
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 1911260446275000 ns
[    0.000000] kfence: initialized - using 2097152 bytes for 255 objects at 0x(____ptrval____)-0x(____ptrval____)
[    0.000000] Console: colour VGA+ 80x25
[    0.000000] printk: console [ttyS0] enabled
[    0.000000] ACPI: Core revision 20260408
[    0.000000] clocksource: hpet: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    0.003000] APIC: Switch to symmetric I/O mode setup
[    0.009000] ..TIMER: vector=0x30 apic1=0 pin1=2 apic2=-1 pin2=-1
[    0.018000] tsc: Unable to calibrate against PIT
[    0.018000] tsc: using HPET reference calibration
[    0.018000] tsc: Detected 2794.767 MHz processor
[    0.000760] clocksource: tsc-early: mask: 0xffffffffffffffff max_cycles: 0x2848f13eec7, max_idle_ns: 440795205099 ns
[    0.002951] Calibrating delay loop (skipped), value calculated using timer frequency.. 5589.53 BogoMIPS (lpj=2794767)
[    0.008504] Last level iTLB entries: 4KB 512, 2MB 255, 4MB 127
[    0.008835] Last level dTLB entries: 4KB 512, 2MB 255, 4MB 127, 1GB 0
[    0.009609] mitigations: Enabled attack vectors: user_kernel, user_user, guest_host, guest_guest, SMT mitigations: auto
[    0.010884] Spectre V2 : Mitigation: Retpolines
[    0.011609] Spectre V1 : Mitigation: usercopy/swapgs barriers and __user pointer sanitization
[    0.011993] Spectre V2 : Spectre v2 / SpectreRSB: Filling RSB on context switch and VMEXIT
[    0.016114] x86/fpu: x87 FPU will use FXSAVE
[    0.226071] pid_max: default: 32768 minimum: 301
[    0.247064] Yama: becoming mindful.
[    0.247472] SELinux:  Initializing.
[    0.257652] LSM support for eBPF active
[    0.258175] landlock: Up and running.
[    0.263971] VFS: Disk quotas dquot_6.6.0
[    0.264466] VFS: Dquot-cache hash table entries: 512 (4096 bytes)
[    0.265679] Mount-cache hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.265889] Mountpoint-cache hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.282871] VFS: Finished mounting rootfs on nullfs
[    0.424813] smpboot: CPU0: AMD QEMU Virtual CPU version 2.5+ (family: 0xf, model: 0x6b, stepping: 0x1)
[    0.441570] Performance Events: PMU not available due to virtualization, using software events only.
[    0.445497] signal: max sigframe size: 1440
[    0.450874] rcu: Hierarchical SRCU implementation.
[    0.451155] rcu: 	Max phase no-delay instances is 400.
[    0.463207] NMI watchdog: Perf NMI watchdog permanently disabled
[    0.469128] smp: Bringing up secondary CPUs ...
[    0.471670] smp: Brought up 1 node, 1 CPU
[    0.472046] smpboot: Total of 1 processors activated (5589.53 BogoMIPS)
[    0.484341] Memory: 1888248K/2096632K available (24859K kernel code, 4821K rwdata, 19012K rodata, 5380K init, 6168K bss, 201352K reserved, 0K cma-reserved)
[    0.496683] devtmpfs: initialized
[    0.503379] x86/mm: Memory block size: 128MB
[    0.519497] posixtimers hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.520296] futex hash table entries: 256 (16384 bytes on 1 NUMA nodes, total 16 KiB, linear).
[    0.542033] PM: RTC time: 16:04:36, date: 2026-12-21
[    0.561677] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.571402] DMA: preallocated 256 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.572031] DMA: preallocated 256 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.573468] audit: initializing netlink subsys (disabled)
[    0.576195] audit: type=2000 audit(1797869075.593:1): state=initialized audit_enabled=0 res=1
[    0.668434] thermal_sys: Registered thermal governor 'fair_share'
[    0.668513] thermal_sys: Registered thermal governor 'bang_bang'
[    0.668908] thermal_sys: Registered thermal governor 'step_wise'
[    0.669122] thermal_sys: Registered thermal governor 'user_space'
[    0.670134] cpuidle: using governor menu
[    0.673210] acpiphp: ACPI Hot Plug PCI Controller Driver version: 0.5
[    0.679345] PCI: Using configuration type 1 for base access
[    0.680380] virt/tdx: TDX not supported by the host platform
[    0.685594] kprobes: kprobe jump-optimization is enabled. All kprobes are optimized if possible.
[    0.725028] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.725163] HugeTLB: 28 KiB vmemmap can be freed for a 2.00 MiB page
[    0.808547] raid6: using intx1 recovery algorithm
[    0.826640] ACPI: Added _OSI(Module Device)
[    0.826701] ACPI: Added _OSI(Processor Device)
[    0.826709] ACPI: Added _OSI(Processor Aggregator Device)
[    0.907286] ACPI: 1 ACPI AML tables successfully acquired and loaded
[    0.953332] ACPI: \_SB_: platform _OSC: OS support mask [006e7eff]
[    0.973682] ACPI: Interpreter enabled
[    0.985037] ACPI: PM: (supports S0 S3 S4 S5)
[    0.985118] ACPI: Using IOAPIC for interrupt routing
[    0.987526] PCI: Using host bridge windows from ACPI; if necessary, use "pci=nocrs" and report a bug
[    0.987583] PCI: Ignoring E820 reservations for host bridge windows
[    0.994994] ACPI: Enabled 2 GPEs in block 00 to 0F
[    1.108442] ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
[    1.112162] acpi PNP0A03:00: fail to add MMCONFIG information, can't access extended configuration space under this bridge
[    1.129730] acpiphp: Slot [3] registered
[    1.132140] acpiphp: Slot [4] registered
[    1.132365] acpiphp: Slot [5] registered
[    1.132442] acpiphp: Slot [6] registered
[    1.132528] acpiphp: Slot [7] registered
[    1.132606] acpiphp: Slot [8] registered
[    1.132681] acpiphp: Slot [9] registered
[    1.132756] acpiphp: Slot [10] registered
[    1.135948] acpiphp: Slot [11] registered
[    1.136161] acpiphp: Slot [12] registered
[    1.136243] acpiphp: Slot [13] registered
[    1.136332] acpiphp: Slot [14] registered
[    1.136408] acpiphp: Slot [15] registered
[    1.136524] acpiphp: Slot [16] registered
[    1.136601] acpiphp: Slot [17] registered
[    1.136674] acpiphp: Slot [18] registered
[    1.136747] acpiphp: Slot [19] registered
[    1.138329] acpiphp: Slot [20] registered
[    1.138459] acpiphp: Slot [21] registered
[    1.138536] acpiphp: Slot [22] registered
[    1.138614] acpiphp: Slot [23] registered
[    1.138689] acpiphp: Slot [24] registered
[    1.141916] acpiphp: Slot [25] registered
[    1.142009] acpiphp: Slot [26] registered
[    1.142086] acpiphp: Slot [27] registered
[    1.142160] acpiphp: Slot [28] registered
[    1.142233] acpiphp: Slot [29] registered
[    1.142315] acpiphp: Slot [30] registered
[    1.142497] acpiphp: Slot [31] registered
[    1.144024] PCI host bridge to bus 0000:00
[    1.144443] pci_bus 0000:00: root bus resource [io  0x0000-0x0cf7 window]
[    1.144603] pci_bus 0000:00: root bus resource [io  0x0d00-0xffff window]
[    1.144613] pci_bus 0000:00: root bus resource [mem 0x000a0000-0x000bffff window]
[    1.144655] pci_bus 0000:00: root bus resource [mem 0x80000000-0xfebfffff window]
[    1.144664] pci_bus 0000:00: root bus resource [mem 0x100000000-0x17fffffff window]
[    1.146267] pci_bus 0000:00: root bus resource [bus 00-ff]
[    1.146451] acpi PNP0A03:00: OS native features: SHPCHotplug- PCIeHotplug- PME- AER- DPC- LTR-
[    1.151133] pci 0000:00:00.0: [8086:1237] type 00 class 0x060000 conventional PCI endpoint
[    1.167434] pci 0000:00:01.0: [8086:7000] type 00 class 0x060100 conventional PCI endpoint
[    1.169012] pci 0000:00:01.1: [8086:7010] type 00 class 0x010180 conventional PCI endpoint
[    1.173082] pci 0000:00:01.1: BAR 4 [io  0xc020-0xc02f]
[    1.173176] pci 0000:00:01.1: BAR 0 [io  0x01f0-0x01f7]: legacy IDE quirk
[    1.173202] pci 0000:00:01.1: BAR 1 [io  0x03f6]: legacy IDE quirk
[    1.173243] pci 0000:00:01.1: BAR 2 [io  0x0170-0x0177]: legacy IDE quirk
[    1.173267] pci 0000:00:01.1: BAR 3 [io  0x0376]: legacy IDE quirk
[    1.176304] pci 0000:00:01.3: [8086:7113] type 00 class 0x068000 conventional PCI endpoint
[    1.179936] pci 0000:00:01.3: quirk: [io  0x0600-0x063f] claimed by PIIX4 ACPI
[    1.180030] pci 0000:00:01.3: quirk: [io  0x0700-0x070f] claimed by PIIX4 SMB
[    1.182465] pci 0000:00:02.0: [1234:1111] type 00 class 0x030000 conventional PCI endpoint
[    1.186316] pci 0000:00:02.0: BAR 0 [mem 0xfd000000-0xfdffffff pref]
[    1.186429] pci 0000:00:02.0: BAR 2 [mem 0xfebd0000-0xfebd0fff]
[    1.186449] pci 0000:00:02.0: ROM [mem 0xfebc0000-0xfebcffff pref]
[    1.188101] pci 0000:00:02.0: Video device with shadowed ROM at [mem 0x000c0000-0x000dffff]
[    1.192566] pci 0000:00:03.0: [1af4:1000] type 00 class 0x020000 conventional PCI endpoint
[    1.193897] pci 0000:00:03.0: BAR 0 [io  0xc000-0xc01f]
[    1.193946] pci 0000:00:03.0: BAR 1 [mem 0xfebd1000-0xfebd1fff]
[    1.193997] pci 0000:00:03.0: BAR 4 [mem 0xfe000000-0xfe003fff 64bit pref]
[    1.194048] pci 0000:00:03.0: ROM [mem 0xfeb80000-0xfebbffff pref]
[    1.229239] ACPI: PCI: Interrupt link LNKA configured for IRQ 10
[    1.234552] ACPI: PCI: Interrupt link LNKB configured for IRQ 10
[    1.238562] ACPI: PCI: Interrupt link LNKC configured for IRQ 11
[    1.239588] ACPI: PCI: Interrupt link LNKD configured for IRQ 11
[    1.240343] ACPI: PCI: Interrupt link LNKS configured for IRQ 9
[    1.253452] iommu: Default domain type: Translated
[    1.253514] iommu: DMA domain TLB invalidation policy: lazy mode
[    1.259526] SCSI subsystem initialized
[    1.265244] ACPI: bus type USB registered
[    1.268999] usbcore: registered new interface driver usbfs
[    1.269463] usbcore: registered new interface driver hub
[    1.269675] usbcore: registered new device driver usb
[    1.271424] pps_core: LinuxPPS API ver. 1 registered
[    1.271455] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    1.271509] PTP clock support registered
[    1.276105] EDAC MC: Ver: 3.0.0
[    1.293046] NetLabel: Initializing
[    1.293090] NetLabel:  domain hash size = 128
[    1.293107] NetLabel:  protocols = UNLABELED CIPSOv4 CALIPSO
[    1.294574] NetLabel:  unlabeled traffic allowed by default
[    1.294656] mctp: management component transport protocol core
[    1.294670] NET: Registered PF_MCTP protocol family
[    1.296062] PCI: Using ACPI for IRQ routing
[    1.296757] e820: register RAM buffer resource [mem 0x0009fc00-0x0009ffff]
[    1.298154] e820: register RAM buffer resource [mem 0x7ffe0000-0x7fffffff]
[    1.304813] pci 0000:00:02.0: vgaarb: setting as boot VGA device
[    1.304813] pci 0000:00:02.0: vgaarb: bridge control possible
[    1.304813] pci 0000:00:02.0: vgaarb: VGA device added: decodes=io+mem,owns=io+mem,locks=none
[    1.305946] vgaarb: loaded
[    1.308735] hpet: 3 channels of 0 reserved for per-cpu timers
[    1.309498] hpet0: at MMIO 0xfed00000, IRQs 2, 8, 0
[    1.309614] hpet0: 3 comparators, 64-bit 100.000000 MHz counter
[    1.315569] clocksource: Switched to clocksource tsc-early
[    1.344055] pnp: PnP ACPI init
[    1.349607] ACPI: IRQ 4 override to edge(!), high(!)
[    1.352058] pnp: PnP ACPI: found 5 devices
[    1.391025] clocksource: acpi_pm: mask: 0xffffff max_cycles: 0xffffff, max_idle_ns: 2085701024 ns
[    1.393989] NET: Registered PF_INET protocol family
[    1.396398] IP idents hash table entries: 32768 (order: 6, 262144 bytes, linear)
[    1.408079] tcp_listen_portaddr_hash hash table entries: 1024 (order: 2, 16384 bytes, linear)
[    1.408452] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    1.410257] TCP established hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    1.410747] TCP bind hash table entries: 16384 (order: 7, 524288 bytes, linear)
[    1.411900] TCP: Hash tables configured (established 16384 bind 16384)
[    1.417410] MPTCP token hash table entries: 2048 (order: 4, 49152 bytes, linear)
[    1.418350] UDP hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    1.421614] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    1.422510] NET: Registered PF_XDP protocol family
[    1.424129] pci_bus 0000:00: resource 4 [io  0x0000-0x0cf7 window]
[    1.424171] pci_bus 0000:00: resource 5 [io  0x0d00-0xffff window]
[    1.424181] pci_bus 0000:00: resource 6 [mem 0x000a0000-0x000bffff window]
[    1.424190] pci_bus 0000:00: resource 7 [mem 0x80000000-0xfebfffff window]
[    1.424199] pci_bus 0000:00: resource 8 [mem 0x100000000-0x17fffffff window]
[    1.424801] pci 0000:00:01.0: PIIX3: Enabling Passive Release
[    1.426601] pci 0000:00:00.0: Limiting direct PCI/PCI transfers
[    1.426780] PCI: CLS 0 bytes, default 64
[    1.439440] Trying to unpack rootfs image as initramfs...
[    1.471980] Initialise system trusted keyrings
[    1.478087] Key type blacklist registered
[    1.483576] workingset: timestamp_bits=36 (anon: 31) max_order=19 bucket_order=0 (anon: 0)
[    1.565276] integrity: Platform Keyring initialized
[    1.567164] integrity: Machine keyring initialized
[    1.575598] cryptd: max_cpu_qlen set to 1000
[    1.722949] NET: Registered PF_ALG protocol family
[    1.723215] Key type asymmetric registered
[    1.723327] Asymmetric key parser 'x509' registered
[    1.755598] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 244)
[    1.760999] io scheduler mq-deadline registered
[    1.761133] io scheduler kyber registered
[    1.765630] io scheduler bfq registered
[    1.781173] xor: measuring software checksum speed
[    1.797497]    prefetch64-sse  :  1687 MB/sec
[    1.815582]    sse             :  1572 MB/sec
[    1.815682] xor: using function: prefetch64-sse (1687 MB/sec)
[    1.815782] raid6: skipped pq benchmark and selected sse2x4
[    1.822971] atomic64_test: passed for x86-64 platform with CX8 and with SSE
[    1.837099] input: Power Button as /devices/platform/LNXPWRBN:00/input/input0
[    1.840672] ACPI: button: Power Button [PWRF]
[    1.884446] ACPI: \_SB_.LNKC: Enabled at IRQ 11
[    1.897930] Serial: 8250/16550 driver, 32 ports, IRQ sharing enabled
[    1.912177] 00:04: ttyS0 I/O:0x3f8 (irq = 4, base_baud = 115200) is a 16550A
[    2.016456] Non-volatile memory driver v1.3
[    2.026182] ACPI: bus type drm_connector registered
[    2.069022] scsi host0: ata_piix
[    2.080766] scsi host1: ata_piix
[    2.082762] ata1: PATA max MWDMA2 cmd 0x1f0 ctl 0x3f6 bmdma 0xc020 irq 14 lpm-pol 0
[    2.084075] ata2: PATA max MWDMA2 cmd 0x170 ctl 0x376 bmdma 0xc028 irq 15 lpm-pol 0
[    2.096984] CAN device driver interface
[    2.108601] usbcore: registered new interface driver usbserial_generic
[    2.110040] usbserial: USB Serial support registered for generic
[    2.113503] i8042: PNP: PS/2 Controller [PNP0303:KBD,PNP0f13:MOU] at 0x60,0x64 irq 1,12
[    2.124205] serio: i8042 KBD port at 0x60,0x64 irq 1
[    2.124545] serio: i8042 AUX port at 0x60,0x64 irq 12
[    2.129782] mousedev: PS/2 mouse device common for all mice
[    2.139314] rtc_cmos PNP0B00:00: RTC can wake from S4
[    2.141463] input: AT Translated Set 2 keyboard as /devices/platform/i8042/serio0/input/input1
[    2.154526] rtc_cmos PNP0B00:00: registered as rtc0
[    2.157803] rtc_cmos PNP0B00:00: setting system clock to 2026-12-21T16:04:37 UTC (1797869077)
[    2.165592] rtc_cmos PNP0B00:00: alarms up to one day, y3k, 242 bytes nvram
[    2.168677] device-mapper: core: CONFIG_IMA_DISABLE_HTABLE is disabled. Duplicate IMA measurements will not be recorded in the IMA log.
[    2.171433] device-mapper: uevent: version 1.0.3
[    2.176216] input: ImExPS/2 Generic Explorer Mouse as /devices/platform/i8042/serio1/input/input3
[    2.176664] device-mapper: ioctl: 4.50.0-ioctl (2025-04-28) initialised: dm-devel@lists.linux.dev
[    2.192203] hid: raw HID events driver (C) Jiri Kosina
[    2.197129] usbcore: registered new interface driver usbhid
[    2.197180] usbhid: USB HID core driver
[    2.202807] drop_monitor: Initializing network drop monitor service
[    2.208290] Initializing XFRM netlink socket
[    2.211760] NET: Registered PF_INET6 protocol family
[    2.242332] Segment Routing with IPv6
[    2.242405] RPL Segment Routing with IPv6
[    2.242612] In-situ OAM (IOAM) with IPv6
[    2.244507] mip6: Mobile IPv6
[    2.246355] NET: Registered PF_PACKET protocol family
[    2.246526] can: controller area network core
[    2.249721] NET: Registered PF_CAN protocol family
[    2.255325] ata2: found unknown device (class 0)
[    2.266189] IPI shorthand broadcast: enabled
[    2.271011] ata2.00: ATAPI: QEMU DVD-ROM, 2.5+, max UDMA/100
[    2.324273] scsi 1:0:0:0: CD-ROM            QEMU     QEMU DVD-ROM     2.5+ PQ: 0 ANSI: 5
[    2.388145] sched_clock: Marking stable (2406046593, -18186221)->(2400346675, -12486303)
[    2.389727] sr 1:0:0:0: [sr0] scsi3-mmc drive: 4x/4x cd/rw xa/form2 tray
[    2.403399] cdrom: Uniform CD-ROM driver Revision: 3.20
[    2.410099] registered taskstats version 1
[    2.426260] Loading compiled-in X.509 certificates
[    2.443040] sr 1:0:0:0: Attached scsi generic sg0 type 5
[    2.444325] alg: No test for mldsa87 (mldsa87-lib)
[    2.447080] tsc: Refined TSC clocksource calibration: 2794.754 MHz
[    2.447487] clocksource: tsc: mask: 0xffffffffffffffff max_cycles: 0x2848e4f69de, max_idle_ns: 440795216991 ns
[    2.457526] clocksource: Switched to clocksource tsc
[    2.466790] Loaded X.509 cert 'Fedora kernel signing key: ec991954af23101e162674e270b936aebe275c94'
[    4.889186] Freeing initrd memory: 92256K
[    5.224628] Loaded X.509 cert 'Fedora IMA CA: a8a00c31663f853f9c6ff2564872e378af026b28'
[    5.274219] Demotion targets for Node 0: null
[    5.274641] page_owner is disabled
[    5.275753] Key type .fscrypt registered
[    5.275784] Key type fscrypt-provisioning registered
[    5.287464] Btrfs loaded, zoned=yes, fsverity=yes
[    5.289213] Key type big_key registered
[    5.296400] Key type encrypted registered
[    5.296829] ima: No TPM chip found, activating TPM-bypass!
[    5.297590] Loading compiled-in module X.509 certificates
[    5.301903] Loaded X.509 cert 'Fedora kernel signing key: ec991954af23101e162674e270b936aebe275c94'
[    5.304243] ima: Allocated hash algorithm: sha256
[    5.310775] ima: No architecture policies found
[    5.312599] evm: Initialising EVM extended attributes:
[    5.312652] evm: security.selinux
[    5.312691] evm: security.SMACK64 (disabled)
[    5.312698] evm: security.SMACK64EXEC (disabled)
[    5.312702] evm: security.SMACK64TRANSMUTE (disabled)
[    5.312707] evm: security.SMACK64MMAP (disabled)
[    5.312712] evm: security.apparmor (disabled)
[    5.312716] evm: security.ima
[    5.312720] evm: security.capability
[    5.312734] evm: HMAC attrs: 0x1
[    5.321316] alg: No test for 842 (842-scomp)
[    5.456580] alg: No test for mldsa65 (mldsa65-lib)
[    5.461683] alg: No test for mldsa44 (mldsa44-lib)
[    5.483030] PM:   Magic number: 6:825:85
[    5.496458] RAS: Correctable Errors collector initialized.
[    5.531471] clk: Disabling unused clocks
[    5.531710] PM: genpd: Disabling unused power domains
[    5.706156] Freeing unused decrypted memory: 2028K
[    5.763310] random: crng init done
[    6.084424] Freeing unused kernel image (initmem) memory: 5380K
[    6.084771] Write protecting the kernel read-only data: 47104k
[    6.095038] Freeing unused kernel image (text/rodata gap) memory: 1764K
[    6.099664] Freeing unused kernel image (rodata/data gap) memory: 1468K
[    6.379383] x86/mm: Checked W+X mappings: passed, no W+X pages found.
[    6.379677] Run /init as init process
[    6.489642] systemd[1]: Terminfo xterm-256color not found for /dev/console.
[    6.603574] systemd[1]: Successfully made /usr/ read-only.
[    6.635321] systemd[1]: systemd 262.2-1.fc45 running in system mode (+PAM +AUDIT +SELINUX -APPARMOR +IMA +IPE +SMACK +SECCOMP +GNUTLS +OPENSSL +ACL +BLKID +CURL +ELFUTILS +FIDO2 +IDN2 +KMOD +LIBCRYPTSETUP +LIBCRYPTSETUP_PLUGINS +LIBFDISK +PCRE2 +PWQUALITY +P11KIT +QRENCODE +TPM2 +BZIP2 +LZ4 +XZ +ZLIB +ZSTD +BPF_FRAMEWORK +BTF +XKBCOMMON +UTMP +LIBARCHIVE)
[    6.635479] systemd[1]: Detected virtualization qemu.
[    6.637668] systemd[1]: Detected architecture x86-64.
[    6.637741] systemd[1]: Running in initrd.
Booting initrd of Fedora Linux 45 (Workstation Edition) dracut-111-5.fc45 (Initramfs).
[    6.653391] systemd[1]: No hostname configured, using default hostname.
[    6.656135] systemd[1]: Hostname set to <fedora>.
[    7.699138] systemd[1]: bpf-restrict-fs: LSM BPF program attached
[    8.903163] systemd[1]: Queued start job for default target initrd.target.
[    8.951328] systemd[1]: Reached target slices.target - Slice Units.
[  OK  ] Reached target slices.target - Slice Units.
[  OK  ] Reached target swap.target - Swaps.
[    8.966807] systemd[1]: Reached target swap.target - Swaps.
[    8.969275] systemd[1]: Reached target timers.target - Timer Units.
[  OK  ] Reached target timers.target - Timer Units.
[    8.978489] systemd[1]: Listening on systemd-journald-dev-log.socket - Journal Socket (/dev/log).
[  OK  ] Listening on systemd-journald-dev-log.socket - Journal Socket (/dev/log).
[    8.983773] systemd[1]: Listening on systemd-journald.socket - Journal Sockets.
[  OK  ] Listening on systemd-journald.socket - Journal Sockets.
[    8.988158] systemd[1]: Listening on systemd-udevd-kernel.socket - udev Kernel Socket.

[    8.995822] systemd[1]: Listening on systemd-udevd-varlink.socket - udev Varlink Socket.

[    8.998717] systemd[1]: Reached target sockets.target - Socket Units.
[  OK  ] Reached target sockets.target - Socket Units.
[    9.075188] systemd[1]: Starting kmod-static-nodes.service - Create List of Static Device Nodes...
         Starting kmod-static-nodes.service - Create List of Static Device Nodes...
[    9.085716] systemd[1]: memstrack.service - Memstrack Anylazing Service skipped, no trigger condition checks were met.
[    9.208136] systemd[1]: Starting systemd-journald.service - Journal Service...
         Starting systemd-journald.service - Journal Service...
[    9.334143] systemd[1]: Starting systemd-modules-load.service - Load Kernel Modules...
         Starting systemd-modules-load.service - Load Kernel Modules...
[    9.358565] systemd[1]: systemd-pcrphase-initrd.service - TPM PCR Barrier (initrd) skipped, unmet condition check ConditionSecurity=measured-os
[    9.471274] systemd[1]: Starting systemd-vconsole-setup.service - Virtual Console Setup...
         Starting systemd-vconsole-setup.service - Virtual Console Setup...
[    9.733594] systemd[1]: Finished kmod-static-nodes.service - Create List of Static Device Nodes.
[  OK  ] Finished kmod-static-nodes.service - Create List of Static Device Nodes.
[    9.928372] systemd[1]: Starting systemd-tmpfiles-setup-dev-early.service - Create Static Device Nodes in /dev gracefully...
         Starting systemd-tmpfiles-setup-dev-early.service - Create Static Device Nodes in /dev gracefully...
[   10.701312] fuse: init (API version 7.46)
[   10.743528] systemd-journald[149]: Collecting audit messages is disabled.
[   10.804856] i2c_dev: i2c /dev entries driver
[   10.876577] systemd[1]: Finished systemd-tmpfiles-setup-dev-early.service - Create Static Device Nodes in /dev gracefully.
[  OK  ] Finished systemd-tmpfiles-setup-dev-early.service - Create Static Device Nodes in /dev gracefully.
[   10.935547] systemd[1]: Finished systemd-modules-load.service - Load Kernel Modules.
[  OK  ] Finished systemd-modules-load.service - Load Kernel Modules.
[   11.024138] systemd[1]: Starting systemd-sysctl.service - Apply Kernel Variables...

[   11.156590] systemd[1]: Starting systemd-tmpfiles-setup-dev.service - Create Static Device Nodes in /dev...
         Starting systemd-tmpfiles-setup-dev.service - Create Static Device Nodes in /dev...
[   11.928614] systemd[1]: Finished systemd-sysctl.service - Apply Kernel Variables.
[  OK  ] Finished systemd-sysctl.service - Apply Kernel Variables.
[   12.030807] systemd[1]: Finished systemd-tmpfiles-setup-dev.service - Create Static Device Nodes in /dev.
[  OK  ] Finished systemd-tmpfiles-setup-dev.service - Create Static Device Nodes in /dev.
[   12.061418] systemd[1]: Reached target local-fs-pre.target - Preparation for Local File Systems.
[  OK  ] Reached target local-fs-pre.target - Preparation for Local File Systems.
[   12.067376] systemd[1]: Reached target local-fs.target - Local File Systems.

[   12.461610] systemd[1]: Started systemd-journald.service - Journal Service.
[  OK  ] Started systemd-journald.service - Journal Service.
         Starting systemd-tmpfiles-setup.service - Create System Files and Directories...
[  OK  ] Finished systemd-vconsole-setup.service - Virtual Console Setup.
         Starting dracut-cmdline.service - dracut cmdline hook...
[  OK  ] Finished systemd-tmpfiles-setup.service - Create System Files and Directories.
[  OK  ] Finished dracut-cmdline.service - dracut cmdline hook.
         Starting dracut-pre-udev.service - dracut pre-udev hook...
[  OK  ] Finished dracut-pre-udev.service - dracut pre-udev hook.
         Starting systemd-udevd.service - Rule-based Manager for Device Events and Files...
[  OK  ] Started systemd-udevd.service - Rule-based Manager for Device Events and Files.
         Starting systemd-udev-trigger.service - Coldplug All udev Devices...
[  OK  ] Created slice system-modprobe.slice - Slice /system/modprobe.
         Mounting sys-kernel-config.mount - Kernel Configuration File System...
[  OK  ] Mounted sys-kernel-config.mount - Kernel Configuration File System.
[  OK  ] Finished systemd-udev-trigger.service - Coldplug All udev Devices.
[  OK  ] Reached target sysinit.target - System Initialization.
         Starting dracut-initqueue.service - dracut initqueue hook...
         Starting plymouth-start.service - Show Plymouth Boot Screen...
[  OK  ] Finished dracut-initqueue.service - dracut initqueue hook.
[  OK  ] Started plymouth-start.service - Show Plymouth Boot Screen.
[  OK  ] Started systemd-ask-password-plymouth.path - Forward Password Requests to Plymouth Directory Watch.
[  OK  ] Reached target paths.target - Path Units.
[  OK  ] Reached target basic.target - Basic System.
[  OK  ] Reached target remote-fs-pre.target - Preparation for Remote File Systems.
[  OK  ] Reached target remote-fs.target - Remote File Systems.
[  OK  ] Reached target initrd-root-fs.target - Initrd Root File System.
         Starting initrd-parse-etc.service - Mountpoints Configured in the Real Root...
[  OK  ] Reached target initrd-root-device.target - Initrd Root Device.
[  OK  ] Finished initrd-parse-etc.service - Mountpoints Configured in the Real Root.
[  OK  ] Reached target initrd-fs.target - Initrd File Systems.
[  OK  ] Reached target initrd.target - Initrd Default Target.
         Starting dracut-pre-pivot.service - dracut pre-pivot and cleanup hook...
[   23.101977] dracut-pre-pivot[262]: Warning: Break before switch_root
         Starting dracut-emergency.service - Dracut Emergency Shell...

Generating "/run/initramfs/rdsosreport.txt"


Entering emergency mode. Exit the shell to continue.
Type "journalctl" to view system logs.
You might want to save "/run/initramfs/rdsosreport.txt" to a USB stick or /boot
after mounting them and attach it to a bug report.


Enter root password for system maintenance
(or press Control-D to continue): 

```

---

### This Zevo Spiking GNU Opensource Projects is protected by international copyright laws, in compliance with the ISO-690:2021 standard and the GNU License. The collaborative opensource project is complete freely international permitted modification and replication mirror and citation; however, cloning or creating forks of the opensource project is internationally prohibited without written authorization from those responsible for the Zevo Spiking GNU Opensource Projects.

---

<img width="832" height="448" alt="HdGnaCO-" src="https://github.com/user-attachments/assets/25f29e2b-900c-49f3-a914-e3d4b7995364" />

---

#### Davada Zaita Beni Elohim and Bob Root Black Cat 

---

<img width="832" height="448" alt="lDErF6bb" src="https://github.com/user-attachments/assets/285925fe-87c0-4eaa-9ec6-76ba9e67ba5b" />

---

### Zevo Spiking Europe Vehicle Prototype Version

---

<img width="832" height="448" alt="-3-avIfU" src="https://github.com/user-attachments/assets/7cabf6d7-32ef-4db9-8cf6-d9ab725f43a0" />

---

## Zevo Bizu: Zevo Spiking GNU - ZSG OS Research - References Books

<h3>C The Complete Reference - Herbert Schildt | Artificial Intelligence Using C - Herbert Schildt | Compiler Design In C - Allen I. Holub | Expert Systems - Principles and Programming - Giarranto & Riley and Zevo Spiking GNU Research using GNU TOOLS ANSI C89/90 freestanding within Inline Assembly without GNU GAS for implementation Zevo Spiking GNU - ZSG OS (SNN + STDP + Hebbian Learning) using neural nodes and synaptic edges for calculation dynamic synaptic edge-weights using matrix 2⁸= 256 as [8][256] on Multidimensional Cartesian Plane System Render on Real Time within Zero Space within 5 or 9 Axis per Zero Space and 256 maximum dimensions per Axis, Render Kernel Core Runtime in 2D VGA message within x,y because standard VGA is a 2D raster signal (x column, y row, RGB color, and HSYNC/VSYNC) and serial log I/O), using exclusive Posix Multi-thread within Pthreads, for fast access dynamic memory storage adopting  In-memory vector database implementation within external library as OpenCL using GPGPU, adopting implementation static pure function wrappers only in user application running as service on Zevo Spiking GNU Operation System x86_64 Architecture. </h3>

---

#### Zevo GNU cognitive spiking hypervisor system from scratch for Legacy Bios (Sea Bios)

---

### Zevo Bizu : on x86_64 Architecture in Baremetal Hypervisor System adopting Low Memory Address (LMA) and on the Virtualization Operation System adopting High Memory Address (HMA) or Virtual Memory Address (VMA)

---

<h3>Zevo GNU Bootchain stages within entry point kmain on kmain.c within headers and sources for building professional production spiking cognitive (SNN + STPD + Hebbian Learning) hypervisor system from scratch within FSM control on autonomous make-decision anchored fuzzy logic within deterministic shannon entropy rules available low and medium and high entropy measure non deterministic mandani inference neural facts though spiking (SNN + STPD + Hebbian Learning) and anchored on QEMU/KVM kernel source.</h3>

---

<h3>On x86_64, notation like q.8 and q.16. and q.32 and q.64 in x86_64 Architecture</h3>

---

```text

On **x86_64**, notation like `q.8`, `q.16`, `q.32`, and `q.64` usually comes up in one of two ways:
1. **Fixed-point fractional bit widths (`Q<int>.<frac>`, e.g., `Q8.8`, `Q16.16`, `Q32.32`)**—where the number after the dot specifies fractional bits scaled by $2^n$.
2. **Data/operand widths (`8-bit`, `16-bit`, `32-bit`, `64-bit`)**—written with a dot as shorthand for byte/word/doubleword/quadword or fixed-point formats in kernel notes (`q.8` = 8-bit/Q8, `q.16` = 16-bit/Q16, `q.32` = 32-bit/Q32, `q.64` = 64-bit/Q64).

On **x86_64**, `long` is 64-bit (LP64 on Linux/SysV ABI), `int` is 32-bit, `short` is 16-bit, and `char` is 8-bit. Wide `Q32.32` (64-bit) or `Q64`-scale accumulators easily overflow during multiplication if you multiply two scaled values without shifting or using a wider intermediate (`__int128` where available, or splitting into high/low parts in strict ANSI C89/90).

---

### 1. Format & Width Behavior on x86_64

* **`q.8` / `Q8.8` (8-bit unit / 16-bit Q8.8 with scale $256$):** Compact and fast, fits in a single byte (`8-bit`) or 16-bit register/halfword (`Q8.8`), but saturates quickly when summing across multiple inputs or neurons.
* **`q.16` / `Q16.16` (16-bit unit / 32-bit Q16.16 with scale $65{,}536$):** Good balance of range and precision for control loops, gains, and weights; `a * b` produces a 64-bit product on x86_64 before shifting right by `16`.
* **`q.32` / `Q32.32` (32-bit unit / 64-bit Q32.32 with scale $2^{32}$):** High range and fine resolution, but multiplying two `Q32.32` values needs a 128-bit intermediate or explicit high/low decomposition so upper bits are not lost.
* **`q.64` (64-bit quadword / 64-bit value):** Matches native x86_64 general-purpose registers (`RAX..R15`), pointers, and `unsigned long` (`8` bytes). If used as a fixed-point scale or 64-bit accumulator, you cannot shift left by `64` inside a 64-bit integer—use `Q32.32` or a 128-bit/multi-word representation instead.

---

### 2. Bare-Metal Hypervisor vs. Virtualized OS on x86_64

| Aspect | Bare-Metal Hypervisor (Host / Ring-0 / Root Mode) | Virtualized OS (Guest / Non-Root / DomU or VM) |
| :--- | :--- | :--- |
| **Hardware & Registers** | Directly programs `CR0`, `CR3`, `CR4`, `IA32_EFER`, GDT/IDT, APIC/IOMMU, and VMX/SVM (`VMCS`/`VMCB`). | Sees virtualized/shadowed control registers, guest physical addresses (`GPA` -> hypervisor `HPA` via EPT/NPT/stage-2 tables), and hypercalls. |
| **Execution & Preemption** | Runs directly on physical cores; only preempted by hardware interrupts, NMIs, MCIs, or its own scheduler. | Can be preempted at any instruction when the hypervisor deschedules the vCPU or injects virtual interrupts/events. |
| **FPU / SIMD State** | Must explicitly enable and save/restore x87/SSE/AVX/XSAVE state; early boot/hypervisor code often avoids FP to keep context switches lean. | Hypervisor manages host vs. guest FPU/SIMD state across VM exits; guest OS manages thread FPU state, though fixed-point still avoids FP state overhead. |
| **Memory & Coherency** | Owns physical RAM layout and MMIO; must guard DMA/MMIO/shared structures with `volatile` and barriers (`mfence`/`lfence`/`sfence` or `dmb`-style ordering). | Shares memory/rings (such as Xen shared pages/grant tables/event channels) with the hypervisor; strict ordering and bounds checks prevent hypercall/ring races. |

---

### 3. Practical Takeaway for Your Kernel

For a **bare-metal hypervisor or early kernel core** on x86_64, keep hot inner loops (`SNN`, `STPD`, `Hebbian`, entropy/fuzzy evaluation) on **integer/fixed-point math** (`Q8.8` for bounded weights/scores, `Q16.16` or `Q32.32` in 64-bit `long` accumulators where needed) so execution stays deterministic without enabling FPU/SIMD early. When running as a **virtualized guest OS**, keep the exact same fixed-point math for determinism, and add `volatile` / barrier discipline around any hypervisor-shared memory or event rings.

``` 
---

```text

Here is a focused technical breakdown covering all three parts—fixed-point multiplication in strict ANSI C89/90 on x86_64, hypervisor root vs. non-root execution states, and concrete Q-format choices for your SNN, STPD/Hebbian plasticity, Shannon entropy, and Mamdani fuzzy engine.

---

### 1. Comparing `Q16.16` vs. `Q32.32` Multiplication in Strict C90 on x86_64

In strict C90 (`-ansi -pedantic -ffreestanding`), you cannot rely on C99 `long long` (though common on LP64 GCC/Clang, `long` is 64-bit on x86_64 SysV ABI) or non-standard `__int128`. Multiplication of two scaled fixed-point numbers requires scaling back down by $2^n$ while avoiding overflow:

#### `Q16.16` (16-bit integer, 16-bit fractional; scale $2^{16} = 65{,}536$)
* **Storage:** Fits in a 32-bit `long` on ILP32 or a 64-bit `long` on x86_64 LP64.
* **Multiplication on x86_64 (`long` = 64-bit):** If `a` and `b` are `long` holding `Q16.16` values (`|val| < 2^15 * 65536`), `a * b` produces a `Q32.32` product inside a 64-bit `long` without overflowing 64 bits. Shifting right by `16` (`(a * b) >> 16`) returns `Q16.16` (note: arithmetic right shift of negative numbers in C is implementation-defined, so clamp or mask/sign-handle explicitly if strict portability matters).
* **Strengths:** Fast single `imul` + shift on x86_64; generous dynamic range (`~±32768`) and ~`0.000015` step resolution.

#### `Q32.32` (32-bit integer, 32-bit fractional; scale $2^{32} = 4{,}294{,}967{,}296$)
* **Storage:** Requires 64-bit `long` on x86_64 LP64.
* **Multiplication hazard:** Multiplying two `Q32.32` values produces a `Q64.64` result (128-bit total), which **cannot** fit in a single 64-bit `long` in strict C90.
* **Strict C90 split-word multiply:** Decompose each operand into 32-bit high (`hi = v >> 32`) and low (`lo = v & 0xFFFFFFFFUL`) halves using `unsigned long` on x86_64:
  * `(hi_a * hi_b) << 32` (high part)
  * `((hi_a * lo_b) + (lo_a * hi_b))` (middle `Q32.32` part)
  * `(lo_a * lo_b) >> 32` (fractional carry into `Q32.32`)
* **When to pick which:** Use `Q16.16` whenever `±32768` range and ~`1.5e-5` step size suffice—it is simpler and less error-prone in C90. Use `Q32.32` only when accumulating very large counters/timestamps or high-precision phase integrators where `Q16.16` would saturate or quantize too coarsely.

---

### 2. x86_64 Root vs. Non-Root Hypervisor States

On x86_64 hardware virtualization (Intel VMX / AMD SVM), CPUs separate hypervisor and guest execution into **root** and **non-root** modes, each with privilege rings (`Ring 0` .. `Ring 3`):

| Dimension | Hypervisor Root Mode (Host) | Hypervisor Non-Root Mode (Guest) |
| :--- | :--- | :--- |
| **Role** | Runs the hypervisor (`VMM` / Xen hypervisor); manages physical hardware, memory mappings, and guest scheduling. | Runs guest OS/kernel (`Ring 0` guest) and guest user space (`Ring 3` guest). |
| **Address Translation** | Uses host page tables (`CR3`); controls second-level address translation (`EPT` on Intel, `NPT`/RVI on AMD) mapping guest physical (`GPA`) to host physical (`HPA`). | Uses guest page tables (`GVA -> GPA`), which the hardware translates to `HPA` via `EPT`/`NPT` without a VM exit on normal hits. |
| **Privileged / Sensitive Ops** | Direct access to `CR0..CR4`, `IA32_EFER`, MSRs, `IN`/`OUT`, `HLT`, `LGDT`/`LIDT`, and `VMXON`/`VMXOFF` or `SVM` controls. | Sensitive instructions or configured MSR/port/CR accesses trigger a **VM exit** back into root mode so the hypervisor can emulate or policy-check them. |
| **Interrupts & Events** | Receives hardware interrupts, NMIs, and exceptions; can inject virtual interrupts/events or use posted interrupts / event channels into guests. | Receives virtualized interrupts/events; hypervisor state and guest state are swapped on VM entry / VM exit. |

* **How this relates to Xen 4.22.1 & your boot chain:** Your `stage01..stage03` -> `kmain` sequence brings an x86_64 core into 64-bit mode (`Long Mode`). A bare-metal hypervisor runs in **root mode** (`Ring 0`), whereas a guest OS/unikernel runs in **non-root mode** (`Ring 0` guest) and communicates with the hypervisor via hypercalls, shared memory rings, and event channels.

---

### 3. Recommended Fixed-Point Formats for Your SNN, Plasticity, Entropy & Fuzzy Engine

Keeping everything in integer/fixed-point arithmetic avoids FPU/SSE setup in early freestanding C90 code while matching each signal's range and update rate:

| Subsystem / Variable | Recommended Format | Typical Scale / Range | Why This Format Fits |
| :--- | :--- | :--- | :--- |
| **Membrane potential & leak** (`V_mem`, threshold, leak) | **Q8.8** (in `long` for safe headroom) or **Q16.16** | Scale `256` (`Q8.8`) or `65536` (`Q16.16`) | `Q8.8` is compact for small 16-neuron networks; `Q16.16` prevents rounding drift during repeated exponential/multiplicative leak decay over many ticks. |
| **Synaptic weights** (`w[post][pre]`, `STPD` + `Hebbian` `Δw`) | **Q16.16** (or **Q8.8** for small static prototypes) | Clamped to bounds (e.g., `[-0.5, +1.5]` in scaled units) | Small `STPD` (`LTP`/`LTD`) and `Hebbian` learning steps accumulate gradually; `Q16.16` preserves fine incremental weight changes without stair-stepping. |
| **Shannon entropy score** (`H` across spike distribution) | **Q8.8** | Normalized `[0..256]` (`0.00` to `1.00`) | Entropy is bounded on `[0, 1]`; `256` (`0x0100`) maps cleanly to `0..100%` and compares directly against `LOW` / `MEDIUM` / `HIGH` thresholds. |
| **Fuzzy memberships & Mamdani rule strengths** (`μ_LOW`, `μ_MED`, `μ_HIGH`, `MIN`/`MAX`) | **Q8.8** | Clamped `[0..256]` (`0.0` to `1.0`) | Triangular/trapezoidal memberships and `min`/`max` implication/aggregation stay naturally inside `[0, 1]`; `Q8.8` gives ~`0.004` resolution with fast integer `min`/`max`. |
| **Mamdani defuzzified output gains** (drive gain, plasticity gain) | **Q8.8** or **Q16.16** | Around `1.0x` (`256` in Q8.8, `65536` in Q16.16) | Multiplies input currents or learning rates; `Q16.16` reduces rounding error when scaling small `Δw` increments. |

``` 

---

```text

In your cognitive spiking and fuzzy-inference code, **"Q8.8"** (often written casually as `q.8`), **"Q16.16"** (`q16`), and **"Q32.32"** (`q32`) refer to **fixed-point binary representations** (`Qm.n` = `m` integer bits + `n` fractional bits). They are distinct from x86_64 **register/operand widths** (`8-bit`, `16-bit`, `32-bit`, `64-bit`), though choosing a Q format determines how wide your C types and arithmetic instructions must be.

---

### 1. What `Q8.8`, `Q16.16`, and `Q32.32` Mean in Fixed-Point Math

In fixed-point arithmetic, a value is stored as an integer scaled by $2^n$ (where $n$ is the number of fractional bits):

| Format | Total Bits (Signed) | Integer Bits | Fractional Bits | Scale Factor ($2^n$) | Typical Range & Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Q8.8** | 16-bit (`short` / `int`) | 8 (incl. sign) | 8 | $2^8 = 256$ | $\approx -128.0$ to $+127.996$, step $\approx 0.0039$ |
| **Q16.16** | 32-bit (`int` / `long` on ILP32) | 16 (incl. sign) | 16 | $2^{16} = 65{,}536$ | $\approx -32{,}768.0$ to $+32{,}767.99998$, step $\approx 0.000015$ |
| **Q32.32** | 64-bit (`long` on x86_64 LP64) | 32 (incl. sign) | 32 | $2^{32} = 4{,}294{,}967{,}296$ | Huge dynamic range + fine fractional precision, but watch intermediate products |

* **Multiplying two Q$m.n$ numbers** produces a Q$2m.2n$ product—so you must shift right by $n$ (and guard against overflow) to stay in Q$m.n$:
  $$\text{prod}_{Q(m.n)} = \frac{a_{Q(m.n)} \times b_{Q(m.n)}}{2^n}$$
* **Why avoid floating-point (`float`/`double`) early in boot/kernel code?** Floating-point requires x87/SSE/AVX initialization (`CR0.EM`, `CR0.MP`, `CR4.OSFXSR`, `CR4.OSXMMEXCPT`) and risks lazy/eager FPU state corruption across traps, interrupts, or hypervisor context switches. Fixed-point uses plain integer ALU instructions (`ADD`, `SUB`, `IMUL`, `SAR`/`SHR`).

---

### 2. Bare-Metal / Hypervisor vs. Virtualized OS on x86_64

On **x86_64** (System V AMD64 ABI on Linux/Unix, where `long` is **64-bit** and `int` is **32-bit**), running as a **bare-metal hypervisor / R0 kernel** versus a **virtualized guest OS** changes how fixed-point code behaves in practice:

#### Bare-Metal Hypervisor / Early R0 Kernel (Your `stage01..stage03` -> `kmain` Path)
* **Full hardware ownership:** You control `CR0`, `CR3`, `CR4`, `IA32_EFER`, GDT/IDT, and physical memory (`0x00100000`+ in your linker script). There is no host OS scheduler preempting you unless you configure interrupts/timers yourself.
* **Overflow & saturation are yours to enforce:** In a hypervisor or spiking control loop, an unguarded `Q8.8` sum (`+256` per spike) can quickly saturate if accumulated across many neurons/ticks, whereas `Q16.16` gives wider headroom at the cost of larger memory tables (`4` bytes per element instead of `2` bytes, or `8` bytes if stored in `long`).
* **Synaptic matrix size matters:** A `16 x 16` matrix is only `256` entries (`512` B as 16-bit, `2,048` B as 64-bit `long`), which fits easily in L1 cache. Scaling to hundreds of neurons makes `Q8.8` or `Q16.16` compact enough to stay cache-resident.

#### Virtualized OS (Guest Running Under a Hypervisor Such as Xen 4.22.1)
* **Preemption & vCPU scheduling:** A guest OS or vCPU can be descheduled by the hypervisor (`HVM`/`PVH`/Xen scheduler), and interrupts/events (`event channels` / virtual IRQs) arrive asynchronously. Any shared state or ring buffer read/written alongside a hypervisor needs `volatile` / memory barriers (`"memory"` clobber / `mfence` / atomic ops).
* **FPU/SIMD context is saved/restored by OS/hypervisor:** Once a full OS kernel sets up `XSAVE`/`FXSAVE` and `CR4.OSFXSR`, `float`/`double`/SIMD become usable—yet **fixed-point (`Q8.8` / `Q16.16`) remains superior** for deterministic real-time control loops, bounded worst-case execution time (WCET), and strict C89/90 freestanding portability without FPU state overhead.

---

### 3. Practical Rule of Thumb for Your Kernel

* Use **Q8.8** (`256` scale) for compact normalized probabilities, fuzzy memberships (`[0..256]`), entropy scores (`[0..256]`), and small gain multipliers where `0.004` resolution and tiny memory footprint are enough.
* Promote accumulators, membrane potentials, or synaptic weights to **Q16.16** (`65536` scale, stored in `long` on x86_64) whenever small plasticity steps (`STPD`/`Hebbian`) accumulate over many ticks without losing fractional precision during decay or division.

``` 
---
---
---

## Zevo Bizu: Zevo Spiking Gnu OS Support Legacy BIOS x86_64-Bits (also called PC/AT or CSM mode) boot components not are removed from these releases.

---

<img width="640" height="476" alt="boot_uefi_bios_mode" src="https://github.com/user-attachments/assets/b3055292-8449-46f3-b1c8-b036bd1de2f5" />

---

<h3> Reference: https://docs.oracle.com/cd/E41033_01/html/E48333/z40008cf1409006.html </h3>

---

<h3> Reference: https://github.com/zevo-community-teams/zevo_csrtos_bootchaim </h3>

---

### Zevo Jab: Legacy BIOS boot support removal from future Windows releases

<h3>

Starting with the next version of Windows 11 and Windows Server, Windows supports only devices and virtual machines (VMs) that start up using UEFI firmware. The Legacy BIOS (also called PC/AT or CSM mode) boot components are removed from these releases. Devices and VMs that start up using Legacy BIOS, including Hyper-V Generation 1 VMs, cannot install or upgrade to these releases.

Reference: https://support.microsoft.com/en-us/servicing/os/windows/docs/2026/12/kb5143468-legacy-bios-boot-support-removal-from-future-windows-releases

</h3>

---

#### D programming language is equivalent ANSI C89/90 Freestanding extended In-line Assembly

---

### My Firsts Electronics Games Development on Evo Neptune in D within 14 Years Old

---

<img width="832" height="448" alt="sega" src="https://github.com/user-attachments/assets/ef2535b7-dfdf-4d56-b265-c5d538382cda" />

---

## Evo Neptune AI 5A in 64 Bits Blue Ray in D Programming Language

<img width="832" height="448" alt="fnZ0bDU0" src="https://github.com/user-attachments/assets/ed23f0f7-83e8-4b9e-99f2-d49b6fff7edb" />

## Evo Neptune 5A in 64 Bits Blue Ray in D Programming Language

<img width="832" height="448" alt="ZVlb980o" src="https://github.com/user-attachments/assets/72397446-6c24-4813-b396-fd085ccc9367" />

## Evo Neptune 5A in 32 Bits in D Programming Language

<img width="832" height="448" alt="nK0cze3x" src="https://github.com/user-attachments/assets/faee89e9-0c4d-420e-a7cf-fa14bbd48e65" />

## Evo Neptune 5A in 16 Bits in D Programming Language

<img width="832" height="448" alt="MyZjbEuY" src="https://github.com/user-attachments/assets/59ee7739-8809-41d8-bfb2-4b250778ad15" />

<!--
**zevo-community-teams/zevo-community-teams** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

---
---

## The Evolution Spiking 5D Cognitive Highest Performance Electrified Automobile (HPEA)™

<img width="832" height="448" alt="eYKoQRKJ" src="https://github.com/user-attachments/assets/ec064560-0279-4616-a11a-b90448c92d3a" />

<img width="832" height="448" alt="3IE8pdBX" src="https://github.com/user-attachments/assets/02a304ae-4c9f-406f-bd9c-55eac8aa9ffe" />

<img width="832" height="448" alt="g6uJtoM5" src="https://github.com/user-attachments/assets/71d3fbad-d3c3-4569-bc33-f16417c7068e" />

<img width="832" height="448" alt="bgNCRinz" src="https://github.com/user-attachments/assets/a478ff67-c996-4418-a8a6-790dcd26b611" />

<img width="832" height="448" alt="TPAxddxN" src="https://github.com/user-attachments/assets/91424323-4dc1-442c-ad5a-decb9cfb6e85" />

## The Evolution Spiking HPEA™ - 5D Fully Polymer Chassis 

<img width="832" height="448" alt="RvLBzCLA" src="https://github.com/user-attachments/assets/2672f775-fbf0-4916-9079-c74c5d5cc37c" />

## The Evolution Spiking HPEA™  - Engaged Engine

<img width="832" height="448" alt="IjsNCw4G" src="https://github.com/user-attachments/assets/3d13370b-881f-4693-9919-b3f5a833b482" />

## The Evolution Spiking HPEA™ - Power Bank Anti-Tamper 

<img width="832" height="448" alt="OY2MPVAX" src="https://github.com/user-attachments/assets/392a064e-d750-492f-9563-bbd1c559bb16" />

## The Evolution Spiking HPEA™ 

<img width="832" height="448" alt="fkMdWkum" src="https://github.com/user-attachments/assets/17fe9f7b-eed9-4cfb-9c07-72b3a5592ffd" />

<img width="832" height="448" alt="tK103TFc" src="https://github.com/user-attachments/assets/1f8d2712-2cd3-43dd-bf4b-73260b841ac3" />

## The Original Car is Evolution Hyper Car Within Two Engines

<img width="832" height="448" alt="Cxcx2qHv" src="https://github.com/user-attachments/assets/fa6c397b-be1a-46b1-9e00-1c68ded88637" />

<img width="832" height="448" alt="ura" src="https://github.com/user-attachments/assets/b0baf96d-0255-454a-86ca-c86eab8ae49f" />

## Re-manufactured the Toy Racing is Evolution Super Car Within One Engine

<img width="832" height="448" alt="hg-BgmPJ" src="https://github.com/user-attachments/assets/bac4bc04-876a-40c1-9838-3c63bd29c838" />

<img width="832" height="448" alt="rMri7P3h" src="https://github.com/user-attachments/assets/079ecc84-b2b2-4574-aa1f-dfdc8fe86adb" />

<img width="832" height="448" alt="lFB887ZE" src="https://github.com/user-attachments/assets/12c25ea6-e35e-4c8f-ac03-33389d816ea7" />

<img width="832" height="448" alt="uw9k3bdg" src="https://github.com/user-attachments/assets/1104296c-d1a0-4deb-9f19-c059bf017447" />

## Evolution Hero HPEA™ 

<img width="832" height="448" alt="aFoBBkuQ" src="https://github.com/user-attachments/assets/a6cd627c-d69f-40ef-b290-bb5249646e48" />

## Evolution Pietra HPEA™ 

<img width="832" height="448" alt="hEWCzyKj" src="https://github.com/user-attachments/assets/503dce67-dcd5-48fc-97b1-27f72586ff75" />

## Evolution Siberian HPEA™ 

<img width="832" height="448" alt="pik2G96y" src="https://github.com/user-attachments/assets/885a4bd3-4eca-4e1d-8e78-529ceb94c01c" />

## Evolution Cyborg HPEA™ 

<img width="832" height="448" alt="5ZJUPRwQ" src="https://github.com/user-attachments/assets/cb254682-f6ea-4a16-a280-407863ea5009" />

## Evolution Hurricane HPEA™ 

<img width="832" height="448" alt="RqVl2rQr" src="https://github.com/user-attachments/assets/f852426d-8f0f-420d-b97c-ab593c531a2d" />

## Evolution Horse HPEA™ 

<img width="832" height="448" alt="GUBKcZlD" src="https://github.com/user-attachments/assets/b689bc83-3ebd-4c74-a722-27e147f01f06" />

## Evolution Bus HPEA™ 

<img width="832" height="448" alt="a2yurMPW" src="https://github.com/user-attachments/assets/d4cf77eb-93de-495b-8709-b9a43d387d0e" />

## Evolution Towner HPEA™ 

<img width="832" height="448" alt="JxJQZPIp" src="https://github.com/user-attachments/assets/cc87a5e2-a7e1-40b8-b893-a5f2cf6616c4" />

## Evolution Savanna HPEA™ 

<img width="832" height="448" alt="rZ9J2koA" src="https://github.com/user-attachments/assets/aeac63ec-a774-4762-9a37-f0e7def111a9" />

## Evolution Korsa HPEA™ 

<img width="832" height="448" alt="create-an-8k-photorealistic-3d-render-with-bgra-outpu" src="https://github.com/user-attachments/assets/f331dc44-ffd0-443e-86d1-b19b7d88513f" />

## Evolution Mountain HPEA™ 

<img width="832" height="448" alt="pcUn86iA" src="https://github.com/user-attachments/assets/746e93c5-85ac-41e8-8f9e-cc1f1d63f06c" />

## Evolution Spiking HPEA™ 

<img width="832" height="448" alt="wwo7TkeN" src="https://github.com/user-attachments/assets/93ee363e-71ee-463e-a8fa-2c965fed6b3f" />

## Evolution Puma HPEA™ 

<img width="832" height="448" alt="ViDgD2Uy" src="https://github.com/user-attachments/assets/ac0cb57c-41b9-4c30-9e95-1cf643f1ed28" />
