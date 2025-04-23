### 🧾 What is **ext4**?

**ext4** stands for **"Fourth Extended Filesystem"** — it's one of the most widely used file systems in **Linux**.

- It’s the **default** file system in many Linux distributions (like Ubuntu, Debian).
- It’s the successor to ext3, offering better performance, scalability, and reliability.

---

🧱 Key Features of ext4

1. 🔧 **Journaling**
- Keeps a **"journal"** (a log) of changes before they're written to disk.
- Helps prevent data corruption during crashes or power loss.
  - Optional **journal checksumming**: detects corruption in the journal itself.
  - Faster recovery after crashes thanks to more efficient journaling.

2. ⚡ **Faster Performance**
- Uses **extents** (contiguous blocks of storage) instead of block mapping — this reduces fragmentation and speeds up reads/writes. While Windows uses fragmentation and blocks making it slow over time

3. 🧮 **Larger Volume & File Size Support**
- Maximum individual file size: **16 TiB**
- Maximum volume size: **1 Exabyte (EB)** (though Linux kernel limits this to 50 TiB typically)
> Why it matters: As storage grew, ext3 couldn’t keep up with modern hard drives and massive datasets.

4. 🗂️ **Backward Compatibility**
- You can mount **ext3** (and ext2) volumes using an ext4 system.
> This made migration easier and more appealing to system admins.

5. 📅 **Timestamps with Nanosecond Precision**
- Useful for applications needing high-resolution timestamps (e.g., log tracking, forensics).
- **Persistent preallocation**: reserve space ahead of time for large files (like videos).
- **Online defragmentation**: reduce fragmentation without unmounting.

6. 🔁 **Delayed Allocation**
- Data is not immediately written to disk, allowing Linux to optimize how/where it writes, improving performance.

---

📁 ext4 File System Structure (Simplified)

Here's a basic visual idea:

```
+---------------------------+
| Boot Block                |
+---------------------------+
| Superblock               | --> Metadata about the file system (size, state, UUID)
+---------------------------+
| Group Descriptors        |
+---------------------------+
| Block Bitmap             | --> Tracks used/free blocks
+---------------------------+
| Inode Table              | --> Stores metadata about files (size, timestamps, permissions)
+---------------------------+
| Data Blocks              | --> Where actual file content lives
+---------------------------+
```

---

✅ Pros of ext4

- Stable and proven
- Great performance for desktop and server use
- Easy to set up and manage
- Built-in journaling
- Supported natively in all Linux distros

---

🚫 Cons

- Not as advanced as newer file systems like **Btrfs** or **ZFS** <span title="Go to Resources to know more">ℹ️</sapn>
- No native snapshotting, compression, or checksumming
- Not ideal for large-scale distributed or high-redundancy systems

---

🎯 **Why ext4 Was Introduced**

ext3 was reliable but had **serious performance and scalability bottlenecks**:
- Max file size: **2 TiB**
- Max volume size: **16 TiB**
- Slow file creation and deletion on large file systems
- High fragmentation under heavy use
- No checksumming for journal

ext4 addressed all of these and more.

---

🕒 When Was ext4 Introduced?

- ext4 was officially **released in 2008** as a **stable** file system in **Linux kernel 2.6.28**.
- It quickly became the **default in most Linux distros**, including Ubuntu, Debian, Fedora, and more.