Good job on getting that flag.
Now it's important to be able to understand what `strace` is saying.
Now what is strace?
`strace` is really straightforward: it just says the syscalls we made, the arguments passed to them, in C style, and what each one returned (the part after the `=`).

Yes, half of the output of the previous challenge was just strace.
The part under `===== Trace: Parent Process =====` is everything of the strace (the `[✓]` and `[?]` marks in front of each line are added by the checker).
Everything else is the checker's output: the welcome text at the top, the `===== Expected: Parent Process =====` list, and the part under `===== Result =====`.

Let's look at your program's strace from before:

```
===== Expected: Parent Process =====
[ ] execve(<execve_args>) = 0
[ ] exit(0) = ?

===== Trace: Parent Process =====
[✓] execve("/proc/self/fd/3", ["/proc/self/fd/3"], 0x7faeaa433a60 /* 0 vars */) = 0
[✓] exit(0)                                 = ?
[?] +++ exited with 0 +++
```

You can safely ignore the first chunk for now. It's just the list of syscalls the checker expects your program to make, in order, and anything in `<angle brackets>` can be whatever.

The important part is the `Trace: Parent Process`.
However, here you might notice this cryptic thing:

```
execve("/proc/self/fd/3", ["/proc/self/fd/3"], 0x7faeaa433a60 /* 0 vars */) = 0
```

This just means your program got started.
`execve` is the syscall that runs a program: first the path of the program (it looks weird because the checker runs a copy of your program, not the file itself), then the list of arguments it was given, then its environment variables (here there are `0` of them).
The `= 0` means it worked.
You didn't write this one; it's how your program got launched in the first place.

Let's get to business.
The `exit(0)` is the thing which you wrote!
You used syscall `60`, which is for `exit`, and passed in the first argument in `rdi`, `0`, and it doesn't have any other arguments, so you did `syscall`.
Boom. Easy, short n sweet.

Now it's your turn to go the other way.
Run `/challenge/run` to see the strace of a program, then write the assembly that makes the exact same strace, and run `/challenge/run` with your program to check it.
