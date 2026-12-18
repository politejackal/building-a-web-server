Setting up a [socket](https://man7.org/linux/man-pages/man2/socket.2.html) is like getting a mobile phone with no SIM card.
You can't make or receive calls yet—in the next challenges, you'll use other syscalls to give it a number and start taking calls—but first, you need the phone itself.
In networking terms, that phone is a [socket](https://man7.org/linux/man-pages/man2/socket.2.html): an endpoint for sending and receiving data over a network.

When you make that first `socket` syscall, the kernel only needs to know what kind of communication line you want:

- **Domain (Address Family):** What style of addresses you'll use. Here, we want `AF_INET` for IPv4.
- **Type:** How the data should travel—either as a reliable, ordered stream or as individual, fire-and-forget packets. We want the reliable, ordered stream, known as `SOCK_STREAM`, which uses TCP (the protocol that guarantees your data arrives intact and in the exact order it was sent).
- **Protocol:** The specific protocol to use. This is usually left as the default, represented by `0`, so the kernel automatically picks the standard protocol for your chosen type.

When the syscall succeeds, the kernel hands you back a single number—always in `rax`—called a file descriptor.
Think of it like a sticky-note label on the device itself (such as "Phone #3"), not a SIM card or a dialable phone number.
It's simply the internal ID your program uses to refer to this specific [socket](https://man7.org/linux/man-pages/man2/socket.2.html) in future syscalls.

> **NOTE:** Looking through the documentation, you'll notice the arguments of the system calls are listed as names in all capitals.
> For instance, we may wish to call `socket(AF_INET, SOCK_STREAM, 0)`, but we cannot simply perform `mov rdi, AF_INET`: `AF_INET` is simply not a concept at the assembly level.
> We need to find the integer which corresponds to `AF_INET`.
> These numbers are not even found in the man pages, but these numbers do exist on your machine.
> Check out the `/usr/include` directory.
> All the system's general-use include files for C programming are placed here.
> (For those who have written C, think of any header files you've included in your code, like `#include <stdio.h>`. All those functions and constants are defined somewhere here.)
> Since C is compiled to assembly, these numbers are present somewhere in this directory.
> Rather than manually searching, you can [grep](https://pwn.college/linux-luminarium/commands/) for them.
