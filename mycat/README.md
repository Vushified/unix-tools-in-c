# mycat

My own version of the `cat` command, written in C twice: once with the C library, once with raw system calls. Then I measured the difference.

`cat` prints what is inside a file. I'm building it from scratch to understand what my computer does when I ask it to read a file.

## What it does

- Prints one file: `./mycat_raw file.txt`
- Prints many files, one after another: `./mycat_raw a.txt b.txt`
- Reads from the keyboard or a pipe when no file is given: `echo hi | ./mycat_raw`
- If a file can't be opened, it prints an error, skips it and keeps going. The exit code is 1 if anything failed.

## Two versions

### Version 1: C library (`mycat_stdio.c`)

Uses `fopen`, `getc`, `putchar` and `fclose`. It asks for one character at a time and prints it.

```
gcc -O2 -Wall -Wextra mycat_stdio.c -o mycat_stdio
```

### Version 2: raw system calls (`mycat_raw.c`)

Uses `open`, `read`, `write` and `close` directly. I choose the buffer size and handle failures myself:

- `read` or `write` interrupted by a signal (`EINTR`) is retried
- a partial `write` is continued until the whole chunk is out
- a `write` that makes no progress twice in a row is treated as an error

The buffer size is set at compile time (default 4096):

```
gcc -O2 -Wall -Wextra -DBuf_Size=64 mycat_raw.c -o mycat_raw_64
```

## Measurements

I measured two things: how many system calls each version makes, and how long it takes. Output always goes to `/dev/null`, so the terminal doesn't affect the results.

Test files, made with `seq` (not committed to the repo):

| File | Command | Size | Used for |
|------|---------|-----:|----------|
| `mid.txt` | `seq 1 20000` | 108,894 bytes | counting system calls |
| `big.txt` | `seq 1 2000000` | about 14.9 MB | first timing runs |
| `huge.txt` | `seq 1 100000000` | 888,888,898 bytes | timing runs that can tell large buffers apart |

### How many reads to expect

For a file of size `S` and buffer size `B`, the number of `read` calls is:

```
ceil(S / B)   reads that return data
+ 1           final read that returns 0 (end of file)
+ 1           read made by the dynamic loader at startup (reads the ELF header of libc.so)
```

`strace` traces the whole process from startup, so it counts the loader's read too. The number of `write` calls equals the number of data chunks.

### System calls on mid.txt (108,894 bytes)

Counted with `strace -c -e trace=read,write`.

| Version | `read` calls | `write` calls |
|---------|-------------:|--------------:|
| raw, buffer 1 byte | 108,896 | 108,894 |
| raw, buffer 64 bytes | 1,704 | 1,702 |
| raw, buffer 512 bytes | 215 | 213 |
| raw, buffer 4096 bytes | 29 | 27 |
| raw, buffer 65536 bytes | 4 | 2 |
| stdio (`getc`/`putchar`) | 29 | 27 |

### System calls on huge.txt (888,888,898 bytes)

Counted with `strace -c -e trace=read`.

| Version | `read` calls | Predicted |
|---------|-------------:|----------:|
| raw, buffer 4096 bytes | 217,016 | 217,014 + 1 + 1 = 217,016 |
| raw, buffer 65536 bytes | 13,566 | 13,564 + 1 + 1 = 13,566 |
| stdio (`getc`/`putchar`) | 217,016 | same as raw 4096 |

Every count matches the prediction exactly. stdio makes the same number of reads as raw 4096, which shows the C library uses a 4096-byte buffer internally, even though my code asks for one character at a time.

### Time on big.txt (14.9 MB)

Each version run 3 times, `real` time shown as the range.

| Version | real (3 runs) |
|---------|--------------:|
| raw, buffer 1 byte | 4.226 - 4.244 s |
| raw, buffer 64 bytes | 0.068 - 0.074 s |
| raw, buffer 512 bytes | 0.011 - 0.013 s |
| raw, buffer 4096 bytes | 0.003 - 0.005 s |
| raw, buffer 65536 bytes | 0.003 s |
| stdio | 0.039 - 0.040 s |

**The test file was too small to separate 4096 from 65536.** At 3-5 ms, the measurement is dominated by process startup and timer resolution, so the two buffer sizes look identical. That is a limit of this test file, not a property of the code. The 1-byte, 64-byte and 512-byte results are far larger than this noise and can be trusted.

### Time on huge.txt (889 MB)

To fix the small-file problem I repeated the test on a file about 60x bigger, comparing only the versions that were indistinguishable. 1-byte reads were skipped, since they would take several minutes. Each version run 3 times.

| Version | real | user | sys |
|---------|-----:|-----:|----:|
| raw, buffer 4096 bytes | 0.153 - 0.155 s | 0.014 - 0.020 s | 0.134 - 0.141 s |
| raw, buffer 65536 bytes | 0.090 - 0.096 s | 0.001 - 0.002 s | 0.089 - 0.095 s |
| stdio | 2.191 - 2.193 s | 2.049 - 2.079 s | 0.113 - 0.141 s |

The three runs agree within a few milliseconds, so these numbers are reliable. The file is read from the page cache (it was just created) and written to `/dev/null`, so there is no disk or pipe cost. Results on a cold file, a real disk or a pipe will differ. The `seconds` column printed by `strace -c` is not used anywhere in this README, because `strace` slows every system call and distorts the timing.

## What I found

- **System calls are expensive.** A 1-byte buffer makes over 100,000 calls on a 108 KB file and takes about 4.2 s on a 14.9 MB file, almost all of it in the kernel (`sys` about 3.3 s). A 4096-byte buffer does the same job in a few milliseconds, hundreds of times faster.
- **Returns diminish, but they don't vanish.** 1 to 512 bytes saves almost everything. On the small file, 4096 and 65536 looked identical. On the 889 MB file, 65536 makes 16x fewer reads (13,566 vs 217,016) but is only about 1.6x faster (about 0.09 s vs 0.153 s). The saving is entirely in `sys` time, and it's much smaller than the call-count reduction because the kernel still has to copy every byte.
- **stdio does the buffering for me.** My `getc` loop asks for one character at a time, yet it makes exactly as many reads as raw 4096 (217,016 on the huge file). The C library reads in 4096-byte blocks behind my back.
- **But stdio is still about 14x slower than raw 4096 and about 23x slower than raw 65536** on the large file. Its `sys` time is about the same as raw 4096, so the kernel work is identical. The extra 2 seconds is `user` time: `getc` and `putchar` each run about 889 million times, and every call has overhead. The `user` time grew in proportion to the file size (0.036 s at 14.9 MB, about 2.07 s at 889 MB), which confirms it's a per-character cost.
- **Benchmark design matters.** My first test file was too small to show a real difference, and I almost concluded that buffer size above 4096 doesn't matter. The test has to be large enough that what I'm measuring is bigger than startup noise.

## How I tested

I compared my output against the real `cat` with `cmp` (no output means identical) on: a normal file, an empty file, a file without a trailing newline, multiple files, a missing file, and input from a pipe.

## What I learned

- The shell splits a command into words and gives them to my program as `argc` and `argv`. My program doesn't split them itself.
- Open files are numbered. 0 is the keyboard, 1 is the screen, 2 is for errors. The first file I open gets 3.
- Messages for the user and the file's contents go to different places (stdout and stderr), so one doesn't mix into the other.
- `strace` shows what my program really asks the operating system to do. It even shows calls I didn't write (the loader's read at startup).
- `read` and `write` can return less than I asked for or be interrupted, so the raw version needs loops for partial writes and `EINTR` that stdio handles silently.

## Files

- `mycat_stdio.c`: version 1, using the C library
- `mycat_raw.c`: version 2, using system calls directly
- `testfile.txt`, `testfile2.txt`: small files used for testing

## Reproducing the measurements

```
seq 1 20000 > mid.txt
seq 1 2000000 > big.txt
seq 1 100000000 > huge.txt

mkdir -p bin
for n in 1 64 512 4096 65536; do
  gcc -O2 -Wall -Wextra -DBuf_Size=$n mycat_raw.c -o bin/mycat_raw_$n
done
gcc -O2 -Wall -Wextra mycat_stdio.c -o bin/mycat_stdio

strace -c -e trace=read,write ./bin/mycat_raw_4096 mid.txt > /dev/null
strace -c -e trace=read ./bin/mycat_raw_4096 huge.txt > /dev/null
time ./bin/mycat_raw_4096 huge.txt > /dev/null
```
