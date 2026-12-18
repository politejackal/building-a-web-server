It's time to buy a SIM card for our phone!
`bind` is what gives your [socket](https://man7.org/linux/man-pages/man2/socket.2.html) a phone number—no calling or answering yet, just setting up a network identity.
In this challenge, you will use the `bind` syscall to assign your [socket](https://man7.org/linux/man-pages/man2/socket.2.html) to a specific IP address and port number.

The `bind` syscall requires three things, in order:

- **The file descriptor:** the number your `socket` syscall returned in `rax`.
- **A pointer to a `struct sockaddr`:** the memory address holding your address and port info.
- **The size of that structure:** for IPv4, this is `16` bytes.

Back in Endian Escapades, you saw that x86 CPUs store multi-byte values in little-endian order in memory, while network protocols read them in big-endian order (most-significant byte first, also called network byte order).
Because your CPU stores bytes in reversed order and the network reads those stored bytes as-is, you flip the value when writing it so the bytes land in the exact order the network expects.
For example, on 64-bit x86, writing the word `0x5000` stores the bytes `00 50` in memory—which the network reads as port 80 (`0x0050`).
However, this is not the case for the address family (`AF_INET`, which is `2`).
The kernel reads that field in normal host byte order (little-endian), so it does not get reversed.

For IPv4, the structure is a `struct sockaddr_in`, and `bind` reads the 16 bytes at your pointer as these fields:

```
bytes 0..1    address family, AF_INET
bytes 2..3    port, in network byte order (00 50 for port 80)
bytes 4..7    IP address (0.0.0.0 is four zero bytes—meaning any interface on this machine)
bytes 8..15   padding (eight zero bytes)
```

Back in Opening the Flag, with RIP, you stored bytes in memory and passed their address to a syscall.
Here, build the `sockaddr_in` bytes on the stack, pass the stack address as the pointer, and pass `16` as the size.
Binding is essential because it locks your server onto a known address and port, making it reachable by clients.

### What is `struct sockaddr`?

In C, a struct is just a group of values stored back-to-back in memory in a fixed order.
In assembly, structs don't really exist.
The CPU only sees the raw bytes starting at a memory address: exactly 16 bytes, for `bind`.

Because `bind` works with many kinds of networks, like IPv4, IPv6, Bluetooth, and local sockets, Linux uses the generic name `sockaddr` (**sock**et **addr**ess) for those raw bytes.
Since we will be using IPv4, we use the IPv4 version, `sockaddr_in` (**in** for internet), which is simply 16 bytes in memory holding your address family, port, and IP address, respectively.
