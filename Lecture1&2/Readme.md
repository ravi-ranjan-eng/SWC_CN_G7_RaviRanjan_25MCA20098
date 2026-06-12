## Learning Summary 🚀

I have successfully completed and understood the core concepts of Computer Networks. Through these topics, I learned how devices communicate with each other, how data travels across networks, and how different networking technologies work together.

Topics I covered:
- Computer Networks Basics
- Networking Devices
- OSI Model
- IPv4 Addressing
- TCP and UDP Protocols
- DNS (Domain Name System)
- Subnetting
- IP Address Classes

This learning helped me build a strong foundation in networking concepts and understand the working of real-world computer networks.

# Computer Networks

## Introduction
A Computer Network is a group of computers and other devices connected together to share data, resources, and information. It allows devices to communicate with each other using wired or wireless connections.

## Why Computer Networks are Used?
Computer networks make communication and resource sharing easier. They help users to share files, access the internet, use common hardware devices like printers, and exchange information quickly.

## Examples of Computer Networks
- Internet
- Wi-Fi network at home
- Office networks
- Mobile networks

## Types of Computer Networks

### 1. LAN (Local Area Network)
LAN connects devices within a small area like a home, school, or office. It provides high-speed communication between connected devices.

### 2. MAN (Metropolitan Area Network)
MAN connects multiple networks within a city or large area. It is larger than LAN but smaller than WAN.

### 3. WAN (Wide Area Network)
WAN connects computers over large geographical areas such as countries or continents. The Internet is the biggest example of WAN.

## Components of Computer Networks
- **Router:** Connects different networks and transfers data between them.
- **Switch:** Connects multiple devices within the same network.
- **Server:** Provides services and resources to other computers.
- **Client:** A device that requests services from a server.
- **Network Cable:** Used for wired communication.

## Advantages of Computer Networks
- Easy sharing of data and files
- Fast communication
- Sharing of hardware and software resources
- Better data management
- Access to online services

## Disadvantages of Computer Networks
- Security risks
- Network failure can affect users
- Requires maintenance
- Viruses can spread easily

## Conclusion
Computer Networks play an important role in modern technology. They connect people and devices across the world and make communication, information sharing, and online services possible.

# Networking Devices

Networking devices are hardware devices used to connect computers and other devices in a network. They help in communication and data transfer between devices.

## Common Networking Devices

### 1. Router
A router connects different networks together and forwards data between them. It is commonly used to connect devices to the internet.

### 2. Switch
A switch connects multiple devices in the same network and helps them communicate with each other.

### 3. Hub
A hub connects multiple network devices and sends data to all connected devices.

### 4. Modem
A modem converts signals and connects a computer network to the internet.

### 5. Repeater
A repeater increases the strength of network signals to cover longer distances.

## Conclusion
Networking devices help create reliable networks and make communication between devices faster and easier.

# OSI Model (Open Systems Interconnection)

## Introduction
The OSI Model is a networking framework that explains how computers communicate with each other over a network. It divides the communication process into 7 different layers, where each layer has its own specific responsibility.

The main purpose of the OSI Model is to make network communication easier to understand and manage.

## Diagram of OSI Model

```
+---------------------------+
| 7. Application Layer      |
+---------------------------+
| 6. Presentation Layer     |
+---------------------------+
| 5. Session Layer          |
+---------------------------+
| 4. Transport Layer        |
+---------------------------+
| 3. Network Layer          |
+---------------------------+
| 2. Data Link Layer        |
+---------------------------+
| 1. Physical Layer         |
+---------------------------+
```

## Layers of OSI Model

### 1. Physical Layer
The Physical Layer is responsible for transferring raw data in the form of bits through cables, signals, or wireless communication.

**Example:** Cables, Hubs, Repeaters


### 2. Data Link Layer
This layer transfers data between devices connected in the same network. It also detects and corrects basic transmission errors.

**Example:** Switches, MAC Address


### 3. Network Layer
The Network Layer decides the best path for data transfer from source to destination using logical addresses.

**Example:** IP Address, Router


### 4. Transport Layer
This layer provides reliable data delivery and manages complete communication between two devices.

**Example:** TCP, UDP


### 5. Session Layer
The Session Layer creates, manages, and closes communication sessions between applications.

**Example:** Login sessions, online meetings


### 6. Presentation Layer
This layer converts data into a proper format. It handles encryption, compression, and translation of data.

**Example:** Encryption, JPEG, MPEG


### 7. Application Layer
The Application Layer directly interacts with users and provides network services.

**Example:** Email, Web Browsers, File Transfer


## Data Flow in OSI Model

```
Sender Side

Application
     ↓
Presentation
     ↓
Session
     ↓
Transport
     ↓
Network
     ↓
Data Link
     ↓
Physical

====================

Receiver Side

Physical
     ↓
Data Link
     ↓
Network
     ↓
Transport
     ↓
Session
     ↓
Presentation
     ↓
Application
```

## Advantages of OSI Model
- Makes networking concepts easier to understand
- Helps identify network problems
- Supports different hardware and software systems
- Divides complex communication into simple layers

## Conclusion
The OSI Model is an important concept in computer networking. It explains the complete journey of data from one device to another using seven organized layers.

# IPv4 (Internet Protocol Version 4)

## Introduction
IPv4 stands for Internet Protocol Version 4. It is a network protocol used to identify devices and transfer data over the internet or a computer network.

Every device connected to a network has a unique IPv4 address, which helps in sending and receiving information between devices.

## IPv4 Address Format

IPv4 uses a **32-bit address** which is divided into four parts called octets. Each octet contains 8 bits.

### Example:

```
192.168.1.10
```

IPv4 Structure:

```
+---------+---------+---------+---------+
| Octet 1 | Octet 2 | Octet 3 | Octet 4 |
+---------+---------+---------+---------+
|   192   |   168   |    1    |   10    |
+---------+---------+---------+---------+

8 bits    8 bits    8 bits    8 bits

Total = 32 bits
```

## How IPv4 Works?

When one device sends data to another device, IPv4 uses the IP address to find the correct destination.

Example:

```
Computer A
192.168.1.5
      |
      |
      ↓
   Network
      |
      |
      ↓
Computer B
192.168.1.10
```

Computer A uses Computer B's IPv4 address to send data successfully.

## Classes of IPv4 Address

IPv4 addresses are divided into different classes:

```
+-------+-------------------+----------------+
| Class |      Range        |      Use       |
+-------+-------------------+----------------+
|   A   |   1 - 126         | Large Network  |
|   B   |   128 - 191       | Medium Network |
|   C   |   192 - 223       | Small Network  |
|   D   |   224 - 239       | Multicasting   |
|   E   |   240 - 255       | Research Use   |
+-------+-------------------+----------------+
```

## Types of IPv4 Address

### 1. Public IP Address
A public IP address is used to identify devices on the internet.

Example:
```
8.8.8.8
```

### 2. Private IP Address
A private IP address is used inside local networks like homes or offices.

Example:
```
192.168.1.1
```

## Advantages of IPv4
- Simple and easy to use
- Supported by almost all devices
- Reliable communication
- Easy network configuration

## Limitations of IPv4
- Limited number of addresses
- Less security compared to newer versions
- Address shortage problem due to internet growth

## Conclusion
IPv4 is one of the most important protocols in computer networking. It provides unique addresses to devices and allows communication over networks and the internet.

# TCP and UDP

## Introduction
TCP and UDP are two important communication protocols used in computer networks. Both are part of the Transport Layer of the OSI Model and are used to transfer data between devices.

TCP focuses on reliable communication, while UDP focuses on fast communication.

---

# TCP (Transmission Control Protocol)

## What is TCP?
TCP is a connection-based protocol that creates a connection between sender and receiver before transferring data.

It ensures that data reaches the destination correctly and in the proper order.

## Working of TCP

```
Sender
  |
  |  Establish Connection
  ↓
 TCP Connection
  |
  |  Transfer Data Safely
  ↓
Receiver
```

## Features of TCP
- Connection-oriented protocol
- Reliable data transfer
- Provides error checking
- Sends data in proper sequence
- Resends lost data packets

## Examples of TCP Usage
- Web browsing (HTTP/HTTPS)
- Email services
- File transfer (FTP)
- Online banking

---

# UDP (User Datagram Protocol)

## What is UDP?
UDP is a connectionless protocol that sends data without creating a connection between sender and receiver.

It does not guarantee delivery but provides faster communication.

## Working of UDP

```
Sender
  |
  |  Send Data Directly
  ↓
 Network
  |
  ↓
Receiver
```

## Features of UDP
- Connectionless protocol
- Faster than TCP
- Low delay communication
- No data retransmission
- Lightweight protocol

## Examples of UDP Usage
- Online gaming
- Video streaming
- Voice calls
- Live broadcasts

---

# Difference Between TCP and UDP

```
+----------------+----------------+----------------+
| Feature        | TCP            | UDP            |
+----------------+----------------+----------------+
| Connection     | Required       | Not Required   |
| Speed          | Slower         | Faster         |
| Reliability    | High           | Low            |
| Error Checking | Yes            | Basic          |
| Data Order     | Maintained     | Not Guaranteed |
| Usage          | Safe Transfer  | Fast Transfer  |
+----------------+----------------+----------------+
```

## TCP vs UDP Example

```
TCP:
Sending an important document 📄
→ Delivery confirmation needed

UDP:
Watching a live video 📺
→ Speed is more important
```

## Conclusion
TCP and UDP both are important network protocols. TCP is used when accuracy and reliability are needed, while UDP is used when speed and real-time communication are more important.

# DNS (Domain Name System)

## Introduction
DNS stands for Domain Name System. It is a system used to convert human-readable domain names into IP addresses that computers can understand.

It works like a phonebook of the internet. Instead of remembering complex IP addresses, users can access websites using simple names.

Example:

```
Domain Name:
www.google.com

Converted into:

IP Address:
142.250.195.100
```

---

# Why DNS is Needed?

Computers communicate using IP addresses, but remembering numbers for every website is difficult for humans.

DNS solves this problem by translating website names into their correct IP addresses automatically.

---

# How DNS Works?

When a user enters a website name in a browser, DNS finds the IP address of that website and connects the user to the correct server.

## DNS Working Diagram

```
User Browser
     |
     | Enter website name
     ↓
DNS Resolver
     |
     | Search IP Address
     ↓
DNS Server
     |
     | Return IP Address
     ↓
Website Server
     |
     ↓
Website Opens
```

Example:

```
User types:
google.com

        ↓

DNS finds:
142.250.195.100

        ↓

Browser connects to Google Server
```

---

# Types of DNS Servers

## 1. DNS Resolver
It receives the user's request and searches for the correct IP address.

## 2. Root DNS Server
It directs the request to the correct domain server.

## 3. TLD Server
It manages domain extensions like .com, .org, .net.

## 4. Authoritative DNS Server
It stores the actual IP address information of websites.

---

# Common DNS Records

```
+----------+-----------------------------+
| Record   | Purpose                     |
+----------+-----------------------------+
| A        | Maps domain to IPv4 address |
| AAAA     | Maps domain to IPv6 address |
| CNAME    | Creates domain alias        |
| MX       | Used for email servers      |
| TXT      | Stores text information     |
+----------+-----------------------------+
```

---

# Advantages of DNS
- Easy access to websites
- No need to remember IP addresses
- Faster internet navigation
- Helps manage large networks
- Supports email and web services

---

# Real Life Example

```
Without DNS:

User needs to remember:
142.250.195.100


With DNS:

User only remembers:
google.com
```

DNS automatically handles the conversion process.

---

# Conclusion
DNS is an important part of the internet that connects users with websites by converting domain names into IP addresses. It makes internet usage simple, fast, and user-friendly.

# Subnetting

## Introduction
Subnetting is the process of dividing a large network into smaller networks called subnets.

It helps in better management of IP addresses, improves network performance, and increases security.

---

# Why Subnetting is Needed?

Without subnetting, managing a large network becomes difficult.

Subnetting helps to:
- Reduce network traffic
- Save IP addresses
- Improve security
- Make network management easier

---

# Basic Concept of Subnetting

An IP address has two parts:

1. Network Part  
2. Host Part

```
IP Address: 192.168.1.10

+----------------+--------------+
| Network Part   |  Host Part   |
+----------------+--------------+
| 192.168.1      |      10      |
+----------------+--------------+
```

The network part identifies the network, and the host part identifies a specific device.

---

# How Subnetting Works?

A large network is divided into multiple smaller subnetworks.

Example:

```
Before Subnetting:

          Network
       192.168.1.0
             |
    -------------------
    |        |        |
 Device   Device   Device


After Subnetting:

        Main Network
        192.168.1.0
              |
    ---------------------
    |                   |
 Subnet A            Subnet B
192.168.1.0       192.168.1.128

    |                   |
 Devices            Devices
```

---

# Subnet Mask

A subnet mask is used to separate the network part and host part of an IP address.

Example:

```
IP Address:
192.168.1.10

Subnet Mask:
255.255.255.0
```

Here:

```
Network → 192.168.1
Host    → 10
```

---

# CIDR Notation

CIDR (Classless Inter-Domain Routing) represents the number of network bits in an IP address.

Example:

```
192.168.1.0/24
```

Meaning:

```
/24 = First 24 bits are network bits
Remaining 8 bits are host bits
```

---

# Common Subnet Masks

```
+--------------+-----------------+
| CIDR         | Subnet Mask     |
+--------------+-----------------+
| /8           | 255.0.0.0       |
| /16          | 255.255.0.0     |
| /24          | 255.255.255.0   |
| /32          | Single Host     |
+--------------+-----------------+
```

---

# Example

Suppose a company has one big network:

```
192.168.1.0/24
```

It can be divided into smaller networks:

```
Subnet 1:
192.168.1.0/26

Subnet 2:
192.168.1.64/26

Subnet 3:
192.168.1.128/26

Subnet 4:
192.168.1.192/26
```

Each subnet can be used by different departments.

---

# Advantages of Subnetting

- Efficient use of IP addresses
- Better network performance
- Improved security
- Easy troubleshooting
- Better organization of networks

---

# Real Life Example

```
College Network

Main Network
      |
------------------
|        |       |
CSE     ECE     Admin

Different subnets for each department
```

---

# Conclusion

Subnetting is an important networking technique that divides large networks into smaller parts. It makes networks faster, safer, and easier to manage.


# IP Address Classes

## Introduction
IP Address Classes are used to divide IPv4 addresses into different groups based on network size and usage.

IPv4 addresses are divided into five classes: **Class A, Class B, Class C, Class D, and Class E**.

Each class has a different range and purpose.

---

# IPv4 Address Classes Diagram

```
                IPv4 Address Classes

+------------------------------------------------+
|                                                |
|   Class A  → Large Networks                    |
|   Class B  → Medium Networks                   |
|   Class C  → Small Networks                    |
|   Class D  → Multicasting                      |
|   Class E  → Research Purpose                  |
|                                                |
+------------------------------------------------+
```

---

# Types of Address Classes

## 1. Class A

Class A addresses are used for very large networks with a large number of devices.

```
Range:
1.0.0.0 to 126.255.255.255

Default Subnet Mask:
255.0.0.0
```

Example:

```
10.0.0.1
```

Uses:
- Large companies
- Big organizations

---

## 2. Class B

Class B addresses are used for medium-sized networks.

```
Range:
128.0.0.0 to 191.255.255.255

Default Subnet Mask:
255.255.0.0
```

Example:

```
172.16.0.1
```

Uses:
- Universities
- Medium organizations

---

## 3. Class C

Class C addresses are used for small networks.

```
Range:
192.0.0.0 to 223.255.255.255

Default Subnet Mask:
255.255.255.0
```

Example:

```
192.168.1.1
```

Uses:
- Home networks
- Small offices

---

## 4. Class D

Class D addresses are used for multicast communication.

```
Range:
224.0.0.0 to 239.255.255.255
```

Example:

```
224.0.0.1
```

Uses:
- Video streaming
- Group communication

---

## 5. Class E

Class E addresses are reserved for research and experimental purposes.

```
Range:
240.0.0.0 to 255.255.255.255
```

Used for:
- Research
- Testing

---

# Address Classes Table

```
+-------+-------------+----------------+----------------+
| Class | Range       | Subnet Mask    | Usage          |
+-------+-------------+----------------+----------------+
| A     | 1 - 126     | 255.0.0.0      | Large Network  |
| B     | 128 - 191   | 255.255.0.0    | Medium Network |
| C     | 192 - 223   | 255.255.255.0  | Small Network  |
| D     | 224 - 239   | Not Defined    | Multicast      |
| E     | 240 - 255   | Not Defined    | Research       |
+-------+-------------+----------------+----------------+
```

---

# Easy Way to Remember

```
A → All Big Networks
B → Business Networks
C → Common Users
D → Data Multicast
E → Experimental
```

---

# Conclusion
IP Address Classes help organize IPv4 addresses according to network requirements. They make IP management easier by dividing addresses into different categories.
