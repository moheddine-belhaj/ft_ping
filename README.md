# ft_ping
42 Heilbronn Mastery project where I recreate the `ping` command, which allows you to test the accessibility of another machine through the IP network.

The subject is in [docs/en.subject_fr_ping.pdf](docs/en.subject_fr_ping.pdf) and the work plan is in [docs/PLAN.md](docs/PLAN.md).

## Status

Work in progress. The mandatory part is implemented but **not yet fully tested or compared** against the reference (inetutils-2.0).

### Done
- **Project skeleton**: Makefile (`all clean fclean re`, `-Wall -Wextra -Werror`, header dependency tracking, relinks only when needed), one source file per module.
- **Arguments**: `-v`, `-?`, one IPv4 address or hostname, and `--ttl N` (bonus, used to force errors).
- **Resolution**: IPv4 address/hostname/FQDN through `getaddrinfo`, with no reverse DNS on replies.
- **Raw ICMP socket**: TTL (`IP_TTL`) and receive timeout set.
- **Echo request**: type 8, id = pid, incrementing sequence, timestamp payload, 56 data bytes, Internet checksum.
- **Reply handling**: IP and ICMP header validation, checksum check, id matching, RTT computation and the per-packet line.
- **Main loop**: one packet per second, using `poll` between sends.
- **SIGINT**: stops the loop and prints the statistics (sent, received, loss, min/avg/max/stddev).
- **ICMP errors**: Time Exceeded, Destination Unreachable and similar are printed without stopping the program. With `-v` the original IP header is dumped as well.
- **Code style**: every function is prefixed `ft_` and is at most 25 lines (42 Norm).

### To do
- Run and verify everything with a raw socket (`sudo` or `cap_net_raw`).
- Compare the output format with inetutils-2.0 (spacing, error lines, `-v` dump).
- Robustness pass: valgrind, bad input, malformed packets.
- Bonus flags: `-n -w -W -s -p -f -l -r -T --ip-timestamp`.

## Build

```bash
make        # builds ./ft_ping
make re     # clean rebuild
```

## Usage

Raw sockets need privileges:

```bash
sudo ./ft_ping 127.0.0.1
# or, once:
sudo setcap cap_net_raw+ep ./ft_ping && ./ft_ping 127.0.0.1
```

```
./ft_ping [-v] [--ttl N] HOST
  -v         verbose output (dump the packet that triggered an ICMP error)
  --ttl N    set the time-to-live (1-255)
  -?         show help
```

Examples:

```bash
./ft_ping 8.8.8.8
./ft_ping --ttl 1 8.8.8.8      # forces "Time to live exceeded"
./ft_ping -v --ttl 1 8.8.8.8   # same, with the header dump
```

Press Ctrl-C to stop and print the statistics.

## Flags

Think of `ping` as knocking on a door to see if someone is home. Each flag changes how you knock.

| Flag | In simple words | Example |
|---|---|---|
| `-v`, `--verbose` | **Show more details.** When something goes wrong, it also prints the header of the packet that caused the error. | `ft_ping -v 8.8.8.8` |
| `-?`, `--help` | **Show the manual.** Lists all flags and exits. | `ft_ping -?` |
| `--usage` | **Show a short summary** of the flags and exit. | `ft_ping --usage` |
| `--ttl=N` | **How many routers the packet may cross** before it dies (1-255). With `1` it dies at the first router and you get "Time to live exceeded". | `ft_ping --ttl=1 8.8.8.8` |
| `-n`, `--numeric` | **Don't turn IPs into names.** Already the default here, so it changes nothing. | `ft_ping -n 8.8.8.8` |
| `-w N`, `--timeout=N` | **Stop after N seconds** without pressing Ctrl-C. One last packet is sent at the end. | `ft_ping -w 5 8.8.8.8` |
| `-W N`, `--linger=N` | **How long to wait for an answer.** Accepted but has no effect (it only matters with a packet count). | `ft_ping -W 2 8.8.8.8` |
| `-s N`, `--size=N` | **Size of the message** in data bytes (default 56, max 65399). Below 16 bytes there is no timestamp, so no `time=`. | `ft_ping -s 200 8.8.8.8` |
| `-T N`, `--tos=N` | **Priority label** on the packet (Type of Service, 0-255). Routers may treat it as more or less urgent. | `ft_ping -T 16 8.8.8.8` |
| `-p HEX`, `--pattern=HEX` | **Fill the message with a pattern** (up to 16 hex bytes). `-p ff` gives `ff ff ff...`. | `ft_ping -p ff 8.8.8.8` |
| `-r`, `--ignore-routing` | **Only talk to machines on your own network.** Anything farther fails with "Network is unreachable". | `ft_ping -r 192.168.1.1` |
| `-l N`, `--preload=N` | **Send N packets right away,** back to back, before going back to one per second. | `ft_ping -l 3 8.8.8.8` |

Flags can be combined, for example `ft_ping -vn -w 3 8.8.8.8`. Accepted value forms: `-s 56`, `-s56`, `--size=56`, `--size 56`.

By purpose:
- **Information:** `-?`, `--usage`, `-v`
- **How long it runs:** `-w`, `-W`
- **Change the packet:** `-s`, `-p`, `--ttl`, `-T`
- **Change how it is sent:** `-r`, `-l`
- **No effect in this implementation:** `-n`, `-W`

## Project layout

```
includes/ft_ping.h   shared structures and prototypes
srcs/main.c          entry point
srcs/args.c          option parsing
srcs/resolve.c       host resolution
srcs/socket.c        raw socket setup
srcs/packet.c        echo request builder, reply parser
srcs/icmp_error.c    ICMP error messages and -v header dump
srcs/checksum.c      Internet checksum
srcs/loop.c          send/receive loop
srcs/stats.c         statistics
srcs/utils.c         signals and time helpers
```

## Subject summary

- Written in **C**, with a **Makefile**. The executable is named `ft_ping`.
- Reference behaviour: the `ping` from **inetutils-2.0** (`ping -V`).
- Mandatory: `-v` and `-?`, a single IPv4 address or hostname, FQDN handling without reverse DNS on replies, and no crash on errors.
- Forbidden: calling the system `ping` or using the source of a standard ping.
- Bonus (only assessed if the mandatory part is perfect): extra flags such as `-f -l -n -w -W -p -r -s -T --ttl --ip-timestamp`.
- Output must match inetutils-2.0, except the RTT and reverse DNS. A ±30 ms tolerance is allowed.
