Here's a recap from before:

1. `rax` contains the syscall number. Every syscall has its own unique number.
2. `rdi` stores the first argument you pass into a function, if it accepts arguments.
3. `rsi` is the register which stores the second argument.
4. `rdx` is the register which stores the third argument.
5. There are more out there. It's as easy as farting to search and know more registers for your use whenever needed, but let's keep it simple for this module.

> **Note:** If the syscall doesn't accept any of these 3 arguments, any garbage value in them is fine, as the kernel wouldn't bother looking at them at all.

Your first task is to create the simplest possible program—one that immediately terminates when run.
You have already built this.
In this challenge, you will use the [exit](https://man7.org/linux/man-pages/man2/_exit.2.html) syscall, which is responsible for ending a process and returning an exit status to the operating system.
This syscall takes a single argument: the exit status (with `0` typically indicating success).
Understanding how to cleanly exit a program is crucial because it ensures your process communicates its completion state properly.

Your habit should be to go to the website [https://syscall.sh/x64/](https://syscall.sh/x64/) and find the syscall number for whatever syscall you want to make.
You might already know the syscall number for `exit`, but it's very important that you know how to find it.

![The syscall.sh x64 table, with the NR column highlighted](https://raw.githubusercontent.com/politejackal/building-a-web-server/main/building-a-web-server/exit/images/syscall-table.png)

So you search for the syscall you want, here, `exit`, and you look under the **NR** column.
It stands for number, and you can ignore the HEX value, as the number is enough for us for now.
However, do make sure to notice the `int error_code`, which stands for the exit code, just written the programmer's way.
It also indicates the register it goes into.

![Searching syscall.sh for exit: NR is 60, and int error_code goes in ARG0 (rdi)](https://raw.githubusercontent.com/politejackal/building-a-web-server/main/building-a-web-server/exit/images/exit-lookup.png)
