*This project has been created as part of the 42 curriculum by elbarry.*

# NetPractice

<div align="center">

![42 Badge](https://github.com/elbarry42/elbarry42/blob/main/42_badges/netpracticee.png?raw=true)

</div>

## Description

**NetPractice** is a practical introduction to computer networking developed as part of the
42 curriculum: TCP/IP addressing, subnet masks, default gateways, routers and switches.
There is no code to write. Instead, I had to fix small broken networks in a simulated web
interface.

The project is made of **10 levels**. Each level shows a small network (hosts, switches,
routers and the Internet) that does not work. Some fields are greyed out (fixed), the others
can be edited: **IP addresses**, **subnet masks** and **routes**.

The goal of each level is written at the top of the page, for example:
*"host A needs to communicate with host B"*. A level is solved when every goal is **OK**,
which means the packet can go **there and back** (forward and reverse way).

Through the 10 levels, I learned how to:

* split an IPv4 address into a **network part** and a **host part** with a subnet mask
* find the usable addresses of a network
* connect several networks with **routers** and **routing tables**
* reach the **Internet** with public addresses only
* read the logs to find where a packet is blocked

## Instructions

### Run the training interface

The interface is provided in the `net_practice/` folder:

```bash
cd net_practice
./run.sh
```

`run.sh` starts a local web server (`python3 -m http.server`) on a free port and opens the
web browser. If the browser does not open, use the URL printed in the terminal
(for example `http://localhost:49242`). Stop the server with `Ctrl-C`.

### Solve a level

1. Enter your **42 login** in the interface. This is mandatory: the levels are generated for it.
2. Fill in the editable fields.
3. Click **Check again** and read the logs on the right to see where the packet is blocked.

### Export the configurations

When all the goals of a level are OK, click **Get my config**.
It downloads the configuration of the level as a file (`level1.json`, `level2.json`, ...).
Do it **before** clicking **Next level**.

### Submission requirements

* The **10 exported configuration files** (one per level) must be placed **at the root of the repository**
* The file names must be checked carefully
* The README.md must be at the root of the repository

```
netpractice/
│── README.md
│── level1.json
│── level2.json
│── ...
│── level10.json
│── net_practice/        # training interface provided by 42 (not modified)
```

During the defense, 3 random levels must be solved in a limited time, without any external
tool (only a simple calculator such as `bc` is tolerated).

## Quick reference

| CIDR | Mask | Addresses | Usable hosts |
|------|------|-----------|--------------|
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |

* Network size = `256 - last mask byte` (or `2^(number of host bits)`)
* A network always starts at a multiple of its size
* The first address (**network address**) and the last one (**broadcast**) cannot be used by a host

## Resources

### References

* [RFC 791 – Internet Protocol (IPv4)](https://www.rfc-editor.org/rfc/rfc791)
* [RFC 1918 – Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
* [RFC 4632 – Classless Inter-Domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
* [Cloudflare Learning – What is a subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
* [Cisco – IP Addressing and Subnetting for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
* [Wikipedia – OSI model](https://en.wikipedia.org/wiki/OSI_model)

### Networking concepts studied

* **TCP/IP addressing**: an IPv4 address is made of 4 numbers from 0 to 255 (4 bytes).
  It belongs to an **interface**, not to a machine.
* **Binary**: each byte is 8 bits with the weights `128 64 32 16 8 4 2 1`.
* **Subnet mask**: bits set to 1 = network part, bits set to 0 = host part.
  Valid mask bytes: `0, 128, 192, 224, 240, 248, 252, 254, 255`.
* **CIDR notation**: `/n` is the number of bits set to 1 (`/24` = `255.255.255.0`).
* **Reserved addresses**: `127.0.0.0/8` (loopback), `0.0.0.0/8`, `224.0.0.0` and above.
* **Private ranges**: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
  They are not routed on the Internet.
* **Switch**: connects devices of the **same network**. It has no IP and needs no configuration.
* **Router**: has one interface per network and forwards packets between them.
  Two interfaces of the same router must not use **overlapping** networks.
* **Default gateway / next hop**: the router interface that is in the **same network** as the sender.
* **Routing table**: `destination => next hop`. The destination is written `network_address/n`.
  `default` means `0.0.0.0/0` (every destination).
* **OSI layers**: IP addressing and routing work on **layer 3** (network).
  Switches work on **layer 2** (data link).

### AI usage

Claude (Anthropic) was used as a **tutor**, not to solve the levels:

* **Learning the concepts**: explanations from scratch of IP addresses, binary, masks,
  CIDR, gateways, routes and private ranges, with examples unrelated to the levels.
* **Debugging the levels**: help to read the logs of the interface. The AI asked questions
  until I found the error myself. It never gave the values to enter.
* **Defense preparation**: questions after each level to check my understanding.
* **This README**: written with the help of Claude, then read and checked by me.

All the values of the 10 configuration files were found and entered by me.
