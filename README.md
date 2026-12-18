# Reliable Transport Protocol

A small reliable transport protocol written in C on top of UDP, using stop-and-wait (Idle-RQ) retransmission.

## 📚 About

CS3102 (Communications and Networks), practical P2, University of St Andrews, 2022. Solo project.

## 🎯 What it does

* A client establishes a connection with a server, sends one message (`"hello"`) and terminates the connection, all over UDP.
* Every packet is a fixed-size probe that the other side must acknowledge before the sender continues.

## 🧠 How it works

* **Probe**: a 24-byte struct holding a sequence number, three one-byte flags (`syn`, `ack`, `fin`), a padding byte, a timestamp and an 8-byte message field. It is converted with `hton_probe` / `ntoh_probe` so it travels in network byte order (`byteorder64` is used for the 64-bit timestamp).
* **Idle-RQ**: `sendData` sends a probe and waits for the reply; if nothing arrives within the timeout (200 ms, `SET_TIMEOUT_MS` in `ReliableConnection.h`) it sends again. The same function is used to open and close the connection.
* **API**: `ReliableConnection` is shared by both sides. The client calls `establishConnection`, `sendData` and `terminateConnection`; the server calls `serverListen`, which loops and answers according to the connection state.
* **Port**: both programs use the user's UID as the UDP port instead of a hard-coded value.

## 🏗️ Run it

```bash
cd code
make            # builds ./server and ./client
./server        # on the machine that will listen
./client <host> # on another machine, giving the server's host name
make clean      # removes object files and executables
```

Run the server first. Because both programs bind the same port (your UID), client and server must run on different machines; running both on one host fails with `bind(): Address already in use`. `make` builds cleanly with gcc (one unused-parameter warning in `ReliableServer.c`); the two-host exchange itself was not re-run.

## ⚠️ Status

This submission is incomplete: checksums are not implemented, which limits some features, and none of the Part 2 extensions were done. The report notes that the connection state machine still needed analysis and correction.

## 📄 Report

[report/report.pdf](./report/report.pdf) (LaTeX and Org sources are alongside it).
