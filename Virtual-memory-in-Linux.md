### 🧠 Virtual Memory & Linux

**💡 What is Virtual Memory?**

> **Virtual memory** is a memory management technique where the **disk** acts as an extension of **RAM**.
-   It **increases the effective size of usable memory**.
-   Allows programs to use more memory than what is physically available in RAM.
- 	This allows multitasking, isolation, and efficient memory use.

----------

**🛠️ How Does It Work?**

1.  🔄 **Swapping**:
    -   When RAM is full, the **kernel** moves **unused memory blocks** to the **hard disk** (this is called **paging** or **swapping**).
    -   When the data is needed again, it's moved **back into RAM**.
    > 📖Read and 📝write from/on harddisk is much **slower** than RAM. 🎯**Result**: programs run slow📉. 
     -   Process entirely **transparent** to users but not for programs.
     -   Programs think they’re running in one big memory pool, unaware that some parts are temporarily on disk.

**📝 Swap Space in Linux**
- 🖥️ **Swap Space Options**:  Linux supports two types of swap space:
	- **Swap File** (normal file in the filesystem) 
		 -   Easier to **resize** without repartitioning
	    -   Ideal for **testing or temporary** use when unsure of how much swap is needed
	- **Swap Partition** (dedicated disk partition)
		-  Generally **faster** than a swap file
	    -   Requires **repartitioning** to change size, which can be complex

- **🧠 Swap Flexibility in Linux**
	-   Linux can use **multiple** swap partitions and/or swap files **simultaneously**.
    -   You can **add extra swap files temporarily** when more swap space is needed.
    -   This avoids permanently allocating large amounts of swap you rarely use.
        
-   **🧠 Best Practice**:
	-    If you're unsure about swap size, **start with a swap file**
    -   Monitor system performance, then switch to a **swap partition** once you're confident about the size required


🧊 **Terminology**:
- **Swap Space**: A dedicated area on the hard disk used for virtual memory.

---   

### 🔍 **How Linux Makes Virtual Memory Transparent to Users**

Linux exposes a TON of virtual memory details through **pseudo-files**, **commands**, and **utilities**. Here's how:

1. **📁 The `/proc` Filesystem**
	This is where most of the magic happens. `/proc` is a virtual filesystem that exposes internal kernel and process info **as files**.

	✅ `/proc/meminfo`
	Shows **system-wide memory usage** (including virtual memory components).
	```bash
	cat /proc/meminfo
	```
	Sample:
	```
	MemTotal:       16384000 kB
	MemFree:         2340000 kB
	Buffers:          320000 kB
	Cached:          5400000 kB
	SwapTotal:       8192000 kB
	SwapFree:        8192000 kB
	```
	🔍 This tells you:
	- Total/free memory
	- How much swap is used
	- Cached and buffered memory

	✅ `/proc/[PID]/maps`
	Displays the **memory map of a process**, including code, libraries, heap, stack, etc.
	```bash
	cat /proc/1234/maps
	```
	Sample:
	```
	00400000-00452000 r-xp /bin/bash
	00652000-00653000 r--p /bin/bash
	...
	```
	🔍 Shows:
	- Address ranges
	- Access permissions (read/write/execute)
	- Associated files or anonymous memory

	✅ `/proc/[PID]/smaps`
	Provides **detailed memory statistics** for each mapped region of a process.
	```bash
	cat /proc/1234/smaps
	```
	Includes:
	- Proportional Set Size (PSS)
	- Resident Set Size (RSS)
	- Shared and private memory usage

2.  **🧰 Command-Line Tools for Users**
	These make it super easy to get insights without diving into `/proc` manually:
	
	✅ `top` or `htop`
	Shows live memory and swap usage for the system and individual processes.
	```bash
	top
	```
	✅ `free -h`
	Quick summary of RAM and swap usage:
	```bash
	free -h
	```
	Sample output:
	```
	              total        used        free      shared  buff/cache   available
	Mem:           15Gi        8Gi        2Gi         1Gi        5Gi         6Gi
	Swap:           8Gi         0Gi        8Gi
	```
	✅ `vmstat`
	Reports **virtual memory statistics**.
	```bash
	vmstat 1
	```
	Shows:
	- Swap in/out
	- Memory paging
	- CPU usage
	- Block I/O
	
	✅ `ps aux --sort=-%mem`
	Lists processes sorted by memory usage.

---
