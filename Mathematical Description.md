

Going to draw a diagram or something, might be a much better way to explain this.


Suppose there are a group of servers. [S]

Given a multitude of clients, allocate clients in the same 'group' to the same server. [C], [G]
[Sx: (Ca0, Ca1, Ca2, Ca3)] [Sy: (Cb0, Cb1, Cb2)]

Ideally, avoid dividing groups between different servers.
Avoid: [Sx: (Ca1, Ca2, Ca3, Cb1)]  [Sy: (Cb2, Cb3, Cb4)]

If Sx can only hold 8 clients, a group with 9+ clients should ideally be moved somewhere else. 

Server-to-server communication is expensive, but tricky to avoid entirely. 


Re-balancing when a new server is introduced. 

Handling Net splits.

