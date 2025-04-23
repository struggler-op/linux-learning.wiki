### 🕒 Real-Time Linux
-   **Definition**: A Linux kernel modified to meet **real-time system requirements**.
-   **Key Idea**:
	1. **Deterministic/Predictable Behavior**
	    -   Not just _what_ gets done (correctness),
	    -   But _when_ it gets done (timing is critical).
	    > ✅ _"Real-time" means the system must respond within strict time limits—not just quickly, but predictably._
	    
	2. **<span title="Time to respond to an event" style="text-decoration: underline; color: #0969da; cursor: pointer;">Latency Reduction**</span>
		-	🛠️ System Goal: Minimize Latency
		-	🎯 Purpose: Meet strict Real-Time Deadlines
	
	3. **Preemptibility**
		- 🎯 Kernel must **allow interruptions** so urgent tasks run **on time**, not just in order.

	4. **Priority Scheduling**
		-	🎯 High-Priority Tasks ➜ Get CPU Time **First**
		-	
---

### Types of Real-Time Linux:
**Types of Real-Time Linux – Quick Review**

-   **Hard Real-Time**  
    🔹 Guarantees deadlines are _always_ met  
    🔹 Missing a deadline = system failure  
    🔹 Used in critical systems (e.g., medical, aerospace)
    
-   **Soft Real-Time**  
    🔹 Aims to meet deadlines, but occasional misses are okay  
    🔹 Still strives for low latency  
    🔹 Used in less critical apps (e.g., video streaming, gaming)
    
---

### Real-Time Extensions:
To turn Linux into a real-time system, several extensions and patches are applied:
-   **PREEMPT-RT**  
    🔹 Most common RT patch  
    🔹 Improves kernel preemption = better responsiveness & predictability
    
-   **Xenomai**  
    🔹 Dual-kernel setup: real-time kernel + standard Linux  kernel
    🔹 Real-time tasks run with minimal Linux interference
    
---