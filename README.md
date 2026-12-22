# Deep Packet Inspection (DPI) Engine

A high-performance **Deep Packet Inspection (DPI) Engine** built using C++17 to analyze network traffic, identify applications, track connections, and filter packets based on configurable IP, application, and domain-level blocking rules.

The project implements both single-threaded and multi-threaded packet processing architectures, demonstrating network protocol parsing, TLS inspection, flow tracking, and concurrent programming.

## Key Features

- **PCAP File Processing:** Reads and processes network traffic captured in PCAP format.
- **Protocol Parsing:** Parses Ethernet, IPv4, TCP, and UDP headers to extract relevant packet information.
- **Application Identification:** Identifies applications such as YouTube, Facebook, Google, and others using traffic signatures.
- **TLS SNI Extraction:** Extracts Server Name Indication (SNI) from TLS Client Hello messages to identify domains in HTTPS traffic.
- **HTTP Host Extraction:** Identifies destination domains from HTTP request headers.
- **Flow Tracking:** Maintains connection-level state using a Five-Tuple consisting of source IP, destination IP, source port, destination port, and protocol.
- **Rule-Based Filtering:** Supports blocking traffic based on source IP addresses, application types, and domain names.
- **Multi-threaded Processing:** Uses load balancers and multiple Fast Path workers to process packets concurrently.
- **Thread-Safe Queues:** Implements producer-consumer communication using mutexes and condition variables.
- **Traffic Reporting:** Generates packet statistics, application breakdowns, detected domains, and thread-level processing statistics.
- **Filtered PCAP Output:** Writes allowed packets into a separate PCAP file while dropping packets matching blocking rules.

## Architecture

The engine provides two processing modes:

### 1. Single-Threaded Architecture

A straightforward packet processing pipeline:

```text
       Input PCAP
           |
           v
      PCAP Reader
           |
           v
     Packet Parser
           |
           v
     Flow Tracking
           |
           v
    Application Detection
       (SNI / HTTP)
           |
           v
      Rule Manager
           |
       +---+---+
       |       |
     Block   Forward
       |       |
      Drop  Output PCAP
           |
           v
      Traffic Report
```

### 2. Multi-Threaded Architecture

The multi-threaded implementation distributes packet processing across multiple worker threads.

```text
              Input PCAP
                   |
                   v
              Reader Thread
                   |
                   v
             Load Balancers
              /         \
             v           v
          LB 0          LB 1
          /  \          /  \
         v    v        v    v
       FP 0  FP 1    FP 2  FP 3
         \    \       /    /
          \    \     /    /
           Output Queue
                 |
                 v
          Writer Thread
                 |
                 v
            Output PCAP
```

**Design highlights:**

- Load balancers distribute incoming packets among Fast Path workers.
- Hash-based packet distribution ensures that packets belonging to the same network flow are consistently assigned to the same worker.
- Each Fast Path worker maintains its own flow-tracking table.
- Thread-safe queues coordinate communication between processing stages.
- A dedicated writer thread handles output packet generation.

## Technologies & Concepts

| Category | Technologies / Concepts |
|---|---|
| Language | C++17 |
| Networking | Ethernet, IPv4, TCP, UDP |
| Packet Processing | PCAP format, Packet Parsing |
| Deep Packet Inspection | TLS SNI, HTTP Host Extraction |
| Data Structures | Hash Maps, Queues, Five-Tuple |
| Concurrency | Multithreading, Mutexes, Condition Variables |
| Architecture | Producer-Consumer, Load Balancing |
| Build Tools | GCC / G++, Make (optional) |
| Testing | Python, Generated PCAP Traffic |

## Project Structure

```text
Packet_analyzer/
│
├── include/
│   ├── pcap_reader.h
│   ├── packet_parser.h
│   ├── sni_extractor.h
│   ├── types.h
│   ├── rule_manager.h
│   ├── connection_tracker.h
│   ├── load_balancer.h
│   ├── fast_path.h
│   ├── thread_safe_queue.h
│   └── dpi_engine.h
│
├── src/
│   ├── pcap_reader.cpp
│   ├── packet_parser.cpp
│   ├── sni_extractor.cpp
│   ├── types.cpp
│   ├── main_working.cpp
│   └── dpi_mt.cpp
│
├── generate_test_pcap.py
├── test_dpi.pcap
└── README.md
```

## Getting Started

### Prerequisites

- Linux or macOS
- GCC or Clang compiler with C++17 support
- Python 3 (for generating test PCAP files)

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Packet_analyzer.git
cd Packet_analyzer
```

### Build the Project

**Single-Threaded Version**

```bash
g++ -std=c++17 -O2 -I include -o dpi_simple \
    src/main_working.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
```

**Multi-Threaded Version**

```bash
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine \
    src/dpi_mt.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
```

### Generate Test Traffic

```bash
python3 generate_test_pcap.py
```

This generates a sample PCAP file containing test network traffic.

### Run the Engine

Basic execution:

```bash
./dpi_engine test_dpi.pcap output.pcap
```

Run with blocking rules:

```bash
./dpi_engine test_dpi.pcap output.pcap \
    --block-app YouTube \
    --block-app TikTok \
    --block-ip 192.168.1.50 \
    --block-domain facebook
```

Configure load balancers and Fast Path workers:

```bash
./dpi_engine test_dpi.pcap output.pcap --lbs 4 --fps 4
```

The above configuration creates four load balancer threads and four Fast Path workers per load balancer.

## How Deep Packet Inspection Works

The engine follows a flow-based inspection approach.

1. **Packet Capture Reading:** Reads raw network packets from the input PCAP file.
2. **Header Parsing:** Extracts Ethernet, IP, and transport-layer information.
3. **Flow Identification:** Creates a Five-Tuple to identify and track individual network connections.
4. **Application Classification:** Inspects HTTP headers and TLS Client Hello messages to extract destination domains.
5. **Rule Evaluation:** Checks the extracted information against configured IP, application, and domain blocking rules.
6. **Packet Filtering:** Drops packets belonging to blocked flows and forwards allowed packets.
7. **Report Generation:** Summarizes traffic statistics and application classifications.

### TLS SNI-Based Identification

Although HTTPS encrypts application data, the traditional TLS handshake can expose the requested hostname through the Server Name Indication (SNI) extension in the Client Hello message.

For example:

```text
TLS Client Hello
       |
       v
  TLS Extensions
       |
       v
   SNI Extension
       |
       v
 www.youtube.com
       |
       v
 Application Classification
       |
       v
    YouTube
```

This allows the engine to identify certain applications and domains without decrypting the actual HTTPS payload.

## Blocking Mechanism

The engine supports three types of blocking rules:

| Rule | Example | Action |
|---|---|---|
| IP Blocking | 192.168.1.50 | Blocks traffic from the specified source IP |
| Application Blocking | YouTube | Blocks identified application flows |
| Domain Blocking | facebook | Blocks flows matching the specified domain |

Blocking is maintained at the flow level. Once a connection is identified as belonging to a blocked application or domain, subsequent packets belonging to that flow are also dropped.

## Performance and Concurrency

The multi-threaded implementation uses a distributed packet-processing pipeline to improve processing parallelism.

Key concurrency concepts include:

- Multiple independent worker threads.
- Hash-based packet distribution.
- Per-worker flow tables.
- Thread-safe producer-consumer queues.
- Mutex-based synchronization.
- Condition-variable-based thread coordination.
- Dedicated input and output processing stages.

## Future Improvements

Potential extensions to the project include:

- Support for additional application signatures.
- QUIC and HTTP/3 traffic identification.
- Bandwidth throttling and traffic shaping.
- Persistent blocking rules.
- Real-time traffic monitoring dashboard.
- Further optimization of packet-processing throughput.

## Learning Outcomes

This project demonstrates practical implementation of:

- Network protocol internals and packet structures.
- Deep Packet Inspection and application-layer traffic identification.
- TCP connection tracking and flow-based processing.
- Parsing binary network protocols.
- Concurrent programming in C++.
- Thread synchronization and producer-consumer architecture.
- Hash-based load balancing and parallel processing.

---

**Built with C++17 | Networking | Deep Packet Inspection | Multithreading**