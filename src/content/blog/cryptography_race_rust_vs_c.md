---
title: "Cryptography Race Rust vs C"
description: "Rust vs C cryptography implementations on ARMv8-A"
pubDate: 2026-11-30
tags: ["rust", "aes-128", "sha-256", "c", "benchmark"]

---

Rust has been gaining traction as a system programming language, ranking #10 in terms of popularity as of Oct 2026 ( https://www.tiobe.com/tiobe-index/rust/ ). One of it's main selling point is memory safety guarantee during compile time. This is significant considering that 60-70% of iOS vulnerabilities are due to memory safety ( https://langui.sh/2019/07/23/apple-memory-safety/ ), similar metrics are reported by Microsoft ( https://www.microsoft.com/en-us/msrc/blog/2019/07/we-need-a-safer-systems-programming-language ) and Google ( https://security.googleblog.com/2019/05/queue-hardening-enhancements.html ). 

Out-of-bounds access bugs ( a type of spatial memory safety bug ) are happily compiled into binary by C/C++ compilers. Ever famous CrowdStrike Global IT Outage from 2024 was due to same when they deployed a piece of software that supplied 21 input fields where the code expected 20 ( https://www.cybersecuritydive.com/news/crowdstrike-mismatch-falcon-sensor-outage/723569/ ). That simple looking out-of-bound read was indeed the reason why GPs could't see their patients, air traffic came to a halt, government services and banks went offline.

Memory bugs are also one of the most commonly exploited ways to hack into a system. Heartbleed, the ever famous OpenSSL cryptographic library bug was a buffer over-read (https://en.wikipedia.org/wiki/Heartbleed).

Importance of the memory safety guarantees are execerbated by the speed in which we started generating code with the help of LLMs. Guardrails are crucial when using LLMs to generate code, and rustc is the one of the best guardrails ( deterministic too ) there can be. Rustc says give me a piece of code and I will make sure it is free of memory safety bugs. It guarantees the binary is free from the type of bug that is so widespread ( 70% of critical bugs ) and causes significant security vulnerabities. 

![](./media/rustc_guarantees.png)


With the above in mind, below is a C vs Rust speed comparison for ubuqutious cryptography algorithsm. 

Finding 1 - Rust beats C in scalar compute for AES-128 ( with 12% higher throughput ), whereas C is marginally (3%) faster on SHA-256 scalar. I reckon with enough sweat ( or AI Credits these days ) one could optimize C code to match Rust for AES-128.

Finding 2 - ARMv8 Crypto Extensions deliver an order-of-magnitude speedup in both algorithms; the scalar vs accelerated gap dwarfs the C vs Rust gap ( 10-34x speed up over scalar).

https://github.com/golarkx/cryptography-standoff

