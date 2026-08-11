### Problem Summary
- N philosophers sit around a table.
- Each has a fork between them (total N forks).
- To eat, a philosopher needs both the left and right fork.

The key challenge is to avoid:
- Deadlock: All pick one fork and wait forever for the other.
- Starvation: Some philosopher never gets to eat.
- Concurrency issues: Two philosophers using the same fork.

<img width="1078" height="570" alt="image" src="https://github.com/user-attachments/assets/18f4ed8b-5042-4d67-9cc4-ba51ca391040" />

P.S. They actually quoted this in the anime [Pantheon](https://www.youtube.com/watch?v=ybDhEvwDe90)

### Solution
https://www.youtube.com/watch?v=FYUi-u7UWgw

### Context:
- Mutex: A mutex, short for mutual exclusion, is a synchronization primitive used in concurrent programming to prevent multiple threads or processes from accessing a shared resource simultaneously. It ensures that only one thread can hold the "lock" (mutex) at a time, effectively serializing access to the protected resource. 

- Semaphores: A semaphore is a synchronization primitive used in concurrent programming to control access to shared resources and prevent race conditions. It acts as a counter, indicating the number of available resources, and provides operations to acquire and release these resources. Semaphores are essential for managing access to critical sections of code and ensuring that multiple threads or processes can safely share resources. 

- A binary semaphore is a synchronization primitive used in concurrent programming. It's essentially a flag with two states: 0 (locked or unavailable) and 1 (unlocked or available). It's used to control access to shared resources, allowing only one process or thread at a time to access a critical section. 