# xv6 Kernel Modifications

Coursework for **618344 Introduction to Operating Systems Engineering**, Department of Electrical Engineering, Silpakorn University.

This project modifies [xv6](https://github.com/mit-pdos/xv6-public), a small teaching operating system from MIT, to study how system calls, process management and the shell work. All changes were tested in QEMU.

> This repository is based on `mit-pdos/xv6-public`. The original xv6 license is kept. Only the changes listed below are our own work.

## Team

Group project by three students:

- สุกนต์ธี ใจดีเจริญ
- สุรสิทธิ์ เสถียรบัวงาม
- Thanadet Sawanglok (ธนเดช สว่างโลก)

## What was changed

There are five tasks. Each one touches a different part of the system.

| # | Task | Files changed |
|---|------|---------------|
| 1 | Make `getpid()` return `42` instead of the real process ID | `sysproc.c` |
| 2 | Add a new system call `helloworld` that prints a message from the kernel | `syscall.h`, `syscall.c`, `sysproc.c`, `user.h`, `usys.S` |
| 3 | Print a message when a process is created and when it exits | `proc.c` |
| 4 | Add a built-in `hello` command to the shell | `sh.c` |
| 5 | Add a new system call that lists the files in the current directory | `syscall.h`, `syscall.c`, `sysfile.c`, `user.h`, `usys.S` |

Test programs added: `getpid_test.c`, `hello_test.c`, `ls_test.c`. They are registered in `UPROGS` in the `Makefile`.

## Task details

### 1. Modify `getpid`
`sys_getpid()` in `sysproc.c` now returns `42`. The test program `getpid_test` prints the value to confirm that a user program receives what the kernel returns.

### 2. New system call: `helloworld`
A new system call needs several files to agree with each other:

1. `syscall.h`: assign a number (`SYS_helloworld 22`)
2. `syscall.c`: declare the function and add it to the system call table
3. `sysproc.c`: write `sys_helloworld()`, which prints `Hello world`
4. `user.h`: declare it for user programs
5. `usys.S`: add the stub that enters the kernel

### 3. Process lifecycle messages
In `proc.c`, a message is printed where a process becomes `RUNNABLE` (process creation) and where it becomes `ZOMBIE` inside `exit()`. This shows each process's life from start to finish.

### 4. Shell command `hello`
In `runcmd()` of `sh.c`, the `EXEC` case now compares the typed command with `"hello"` using `strcmp()`. If it matches, the shell prints `hello, xv6` and exits instead of calling `exec()`.

### 5. System call to list files
`sys_ls()` in `sysfile.c` gets the current directory of the running process (`myproc()->cwd`), locks the inode, reads each `struct dirent` with `readi()`, skips unused entries (`inum == 0`) and prints each file name.

The user-side function is named `listfiles()` because xv6 already has an `ls()` function in `ls.c`, and using the same name caused a conflict.

## Build and run

Requires QEMU and a C toolchain (tested on Ubuntu in VirtualBox).

```bash
git clone <this-repo-url>
cd <repo-folder>
make qemu
```

Then, inside xv6:

```
$ getpid_test     # prints: My PID is 42
$ hello_test      # prints: Hello world
$ hello           # prints: hello, xv6
$ ls_test         # lists files in the current directory
```

Process creation and exit messages appear automatically with every command.

## Screenshots

Output from QEMU for each task.

**Task 1: `getpid` returns 42**

![Task 1](screenshots/task1_getpid.png)

**Task 2: `helloworld` system call**

![Task 2](screenshots/task2_helloworld.png)

**Task 3: process creation and exit messages**

![Task 3](screenshots/task3_process.png)

**Task 4: shell command `hello`**

![Task 4](screenshots/task4_hello.png)

**Task 5: listing files in the current directory**

![Task 5](screenshots/task5_ls.png)

## What we learned

- A system call is the bridge between user programs and the kernel, and adding one means connecting several files correctly.
- Every process has a lifecycle (`RUNNABLE` to `ZOMBIE`) managed in `proc.c`.
- The shell checks each command before deciding how to run it, so new commands can be added in `sh.c`.
- Directories in xv6 are stored as lists of entries that can be read with `readi()`.
- Common mistakes we fixed: mismatched declarations, wrong system call numbers and duplicate function names.

## License

Based on xv6 from MIT. See the original license file included in this repository.
