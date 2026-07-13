# Networking Day 1 – Understanding the OSI Model

## What I Learned

Today, I learned about the **OSI Model**, which explains how data travels between devices over a network.

The OSI Model divides network communication into **seven layers**.
Each layer has a different role, which makes it easier to understand and troubleshoot network problems.

---

## What Is the OSI Model?

OSI stands for:

> Open Systems Interconnection

The OSI Model is a conceptual framework used to describe how network communication works.

It does not represent one specific network protocol. Instead, it provides a common structure that IT professionals can use to discuss network operations and troubleshoot problems.

---

## The Seven Layers of the OSI Model

### Layer 7 – Application

The Application layer provides network services directly to user applications.

Examples:

* Web browsers
* Email applications
* File transfer applications

Common protocols:

* HTTP / HTTPS
* DNS
* SMTP
* FTP

This is the layer closest to the user.

---

### Layer 6 – Presentation

The Presentation layer prepares data so that applications can understand it.

Main functions:

* Data formatting
* Encryption and decryption
* Compression and decompression
* Character encoding

For example, this layer may encrypt data before it is transmitted across the network.

---

### Layer 5 – Session

The Session layer creates, manages, and terminates communication sessions between devices.

Main functions:

* Starting a session
* Maintaining a session
* Ending a session
* Recovering interrupted sessions

A session represents an ongoing conversation between two devices or applications.

---

### Layer 4 – Transport

The Transport layer manages end-to-end communication between devices.

Main functions:

* Breaking data into smaller segments
* Reassembling segments
* Error recovery
* Flow control
* Using port numbers

Common protocols:

* TCP
* UDP

TCP provides reliable communication, while UDP sends data faster without guaranteeing delivery.

---

### Layer 3 – Network

The Network layer is responsible for moving packets between different networks.

Main functions:

* Logical addressing
* Routing
* Selecting the best path
* Forwarding packets

Important protocol:

* IP

Common device:

* Router

IP addresses operate at this layer.

---

### Layer 2 – Data Link

The Data Link layer manages communication between devices on the same local network.

Main functions:

* Physical addressing
* Frame creation
* Error detection
* Local network communication

Important address:

* MAC address

Common devices:

* Switch
* Bridge
* Network Interface Card

Data at this layer is called a **frame**.

---

### Layer 1 – Physical

The Physical layer transmits raw data through physical or wireless network media.

Examples:

* Ethernet cables
* Fiber-optic cables
* Radio signals
* Network connectors
* Electrical signals

Common devices:

* Cables
* Hubs
* Repeaters
* Network interfaces

Data at this layer is represented as **bits**.

---

## OSI Model Summary

| Layer | Name         | Main Function                              | Example                 |
| ----- | ------------ | ------------------------------------------ | ----------------------- |
| 7     | Application  | Provides network services to applications  | HTTP, DNS, SMTP         |
| 6     | Presentation | Formats, encrypts, and compresses data     | Encryption, JPEG        |
| 5     | Session      | Creates and manages communication sessions | Session management      |
| 4     | Transport    | Provides end-to-end communication          | TCP, UDP, ports         |
| 3     | Network      | Routes packets between networks            | IP, routers             |
| 2     | Data Link    | Communicates within a local network        | MAC addresses, switches |
| 1     | Physical     | Transmits bits through network media       | Cables, radio signals   |

---

## Data Names at Each Layer

Data has different names depending on the OSI layer.

| OSI Layer                          | Data Unit           |
| ---------------------------------- | ------------------- |
| Application, Presentation, Session | Data                |
| Transport                          | Segment or Datagram |
| Network                            | Packet              |
| Data Link                          | Frame               |
| Physical                           | Bits                |

---

## Encapsulation

When data is sent through a network, it moves from the upper layers to the lower layers.

```text
Application Data
      ↓
Transport Segment
      ↓
Network Packet
      ↓
Data Link Frame
      ↓
Physical Bits
```

Each layer adds its own information to the data. This process is called **encapsulation**.

When the receiving device receives the data, it removes this information layer by layer. This process is called **de-encapsulation**.

---

## Why the OSI Model Is Important

The OSI Model helps network engineers:

* Understand how network communication works
* Identify where a network problem occurs
* Communicate using common networking terminology
* Separate complex network operations into smaller parts

For example:

* A damaged cable may be a Layer 1 problem.
* A MAC address or switch problem may be a Layer 2 problem.
* An IP address or routing problem may be a Layer 3 problem.
* A TCP port problem may be a Layer 4 problem.
* A web application problem may be a Layer 7 problem.

---

## Memory Aid

A common way to remember the OSI layers from Layer 7 to Layer 1 is:

> All People Seem To Need Data Processing

```text
Application
Presentation
Session
Transport
Network
Data Link
Physical
```

---

## Key Takeaways

* The OSI Model divides network communication into seven layers.
* Each layer performs a specific role.
* Routers mainly operate at Layer 3.
* Switches mainly operate at Layer 2.
* TCP and UDP operate at Layer 4.
* IP addresses operate at Layer 3.
* MAC addresses operate at Layer 2.
* Cables and network signals belong to Layer 1.
* The OSI Model is especially useful for network troubleshooting.

---

## Study Resource

* Professor Messer – Understanding the OSI Model
* CompTIA Network+ N10-009
* Section 1.1: Networking Concepts
