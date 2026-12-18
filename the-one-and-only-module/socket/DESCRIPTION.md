Setting up a socket is like getting a mobile phone with no SIM card.
You can't make or receive calls yet—in the next challenges, you'll use other syscalls to give it a number and start taking calls—but first, you need the phone itself.
In networking terms, that phone is a socket: an endpoint for sending and receiving data over a network.

When you make that first `socket` syscall, the kernel only needs to know what kind of communication line you want:

- **Domain (Address Family):** What style of addresses you'll use. Here, we want `AF_INET` for IPv4.
- **Type:** How the data should travel—either as a reliable, ordered stream or as individual, fire-and-forget packets. We want the reliable, ordered stream, known as `SOCK_STREAM`, which uses TCP (the protocol that guarantees your data arrives intact and in the exact order it was sent).
- **Protocol:** The specific protocol to use. This is usually left as the default, represented by `0`, so the kernel automatically picks the standard protocol for your chosen type.

When the syscall succeeds, the kernel hands you back a single number—always in `rax`—called a file descriptor.
Think of it like a sticky-note label on the device itself (such as "Phone #3"), not a SIM card or a dialable phone number.
It's simply the internal ID your program uses to refer to this specific socket in future syscalls.
