# Minitalk

![Grade: 125 out of 100](https://github.com/user-attachments/assets/506aae4c-13e9-4eb7-aa1d-ab51867324ef)

A client and a server in C that exchange text using only two UNIX signals, `SIGUSR1` and `SIGUSR2`.

## Build and run

You need `make` and a C compiler.

```bash
git clone https://github.com/Alibababs/minitalk.git
cd minitalk
make
```

Start the server. It prints its process ID (PID):

```bash
./server
```

In another terminal, send a message with that PID:

```bash
./client <PID> "Hello 42 🎵"
```

The server prints the message, and the client confirms with `Message sent`. Stop the server with `Ctrl+C`.

## How it works

1. The client splits each byte into 8 bits, starting with the lowest one.
2. It sends `SIGUSR1` for a 1 and `SIGUSR2` for a 0.
3. The server puts the bits back together and prints the byte after the eighth one.
4. After each bit, the server answers with `SIGUSR1`. The client waits for this answer before it sends the next bit, so no signal is lost.

The protocol works on bytes, so accents and emojis arrive intact. If the server does not answer, or if the PID is wrong, the client stops with an error.

A message of 5,000 characters took 0.74 seconds on a Linux machine with 2 vCPUs.
