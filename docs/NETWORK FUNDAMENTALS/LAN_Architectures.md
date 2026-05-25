# 52. LAN ARCHITECTURES

- You have studied various NETWORK technologies: ROUTING, SWITCHING, STP, ETHERCHANNEL, OSPF, FHRPs, SWITCH SECURITY FEATURES, etc.
    - Now, let’s look at some BASIC NETWORK DESIGN / ARCHITECTURE
- There are standard “BEST PRACTICES” for NETWORK DESIGN
    - However there are a few UNIVERSAL “CORRECT ANSWERS”
    - The answer to MOST general questions about NETWORK DESIGN is “IT DEPENDS”
- In the early stages of your NETWORKING career, you probably won’t be asked to DESIGN NETWORKS yourself
- However, to understand the NETWORKS you will be CONFIGURING and TROUBLESHOOTING, it’s important to know some BASICS of NETWORK DESIGN

---

COMMON TERMINOLOGIES

- STAR
    - When several DEVICES all connect to ONE CENTRAL DEVICE, we can draw them in a “STAR” shape like below, so this is often called a “STAR TOPOLOGY”

![image](https://github.com/psaumur/CCNA/assets/106411237/8aeb545d-3cc0-44bf-a01e-b7e5d47deaf2)

- FULL MESH
    - When each DEVICE is connected to each OTHER DEVICE

![image](https://github.com/psaumur/CCNA/assets/106411237/cb2d12af-cf17-4ffe-a637-148014d20753)

- PARTIAL MESH
    - When SOME DEVICES are connected to each other but not ALL

![image](https://github.com/psaumur/CCNA/assets/106411237/01ed7fe5-317b-45c7-8baa-0cc74e502433)

---

2-TIER AND 3-TIER LAN ARCHITECTURE

- The TWO-TIER LAN DESIGN consists of TWO Hierarchical Layers:
    - ACCESS LAYER
    - DISTRIBUTION LAYER
- Also called a “COLLAPSED CORE” DESIGN because it omits a layer that is found in the THREE TIER DESIGN : THE CORE LAYER
- ACCESS LAYER
    - The LAYER that END HOSTS connect to (PCs, Printers, Cameras, etc)
    - Typically, ACCESS LAYER SWITCHES have lots of PORTS for END HOSTS to connect to
    - QoS MARKING is typically done here
    - Security Services like PORT SECURITY, DAI, etc are typically performed here
    - SWITCHPORTS might be PoE-Enabled for Wireless APs, IP Phones, etc.
- DISTRIBUTION LAYER
    - Aggregates connections from the ACCESS LAYER SWITCHES
    - Typically is the border between LAYER 2 and LAYER 3
    - Connects to services such as Internet, WAN, etc
    - Sometimes called AGGREGATION LAYER

![image](https://github.com/psaumur/CCNA/assets/106411237/4592f4d8-5550-4428-923c-c805d2ca476f)

![image](https://github.com/psaumur/CCNA/assets/106411237/4fa26aec-536a-4ad8-8f39-e94dacc4cb3c)

![image](https://github.com/psaumur/CCNA/assets/106411237/72018e4f-113e-4921-8dc4-05079c590ee1)

![image](https://github.com/psaumur/CCNA/assets/106411237/c8326214-80e0-4702-a1c3-6dd2fbafb6e9)

---

THREE-TIER CAMPUS LAN DESIGN

- In large NETWORKS with many DISTRIBUTION LAYER SWITCHES (for example in separate buildings), the number of connections required between DISTRIBUTION LAYER SWITCHES grows rapidly

![image](https://github.com/psaumur/CCNA/assets/106411237/8b94c8e9-813b-40e0-bcd1-b27d73da31e8)

- To help SCALE large LAN NETWORKS, you can add a CORE LAYER.

** Cisco recommends adding a CORE LAYER if there are more than THREE DISTRIBUTION LAYERS in a single location

![image](https://github.com/psaumur/CCNA/assets/106411237/d5c1a677-38ff-425f-b91a-65a8fa37c377)

- The THREE-TIER LAN DESIGN consists of THREE HIERARCHICAL LAYERS:
    - ACCESS LAYER
    - DISTRIBUTION LAYER
    - CORE LAYER

- CORE LAYER:
    - Connects DISTRIBUTION LAYERS together in large LAN NETWORKS
    - The focus is SPEED (”FAST TRANSPORT”)
    - CPU-INTENSIVE OPERATIONS, such as SECURITY, QoS Markings / Classification, etc. should be avoided at this LAYER
    - Connections are all LAYER 3. NO SPANNING-TREE!
    - Should maintain connectivity throughout the LAN even if DEVICES FAIL
    
![image](https://github.com/psaumur/CCNA/assets/106411237/633cee0a-8952-4b27-91a3-8653bb8e353c)
    

---

SPINE-LEAF ARCHITECTURE (DATA CENTER)

- CISCO ACI ARCHITECTURE (Application Centric Infrastructure) uses this architecture
- DATA CENTERS are dedicated spaces / buildings used to STORE COMPUTER SYSTEMS such as SERVERS and NETWORK DEVICES
- Traditional DATA CENTER designs used a THREE-TIER ARCHITECTURE (ACCESS-DISTRIBUTION-CORE) like we just covered
- This worked well when most TRAFFIC in the DATA CENTER was NORTH-SOUTH

![image](https://github.com/psaumur/CCNA/assets/106411237/7e2ff784-d16f-4606-a186-c73223bf5582)

- With the precedence of VIRTUAL SERVERS, applications are often deployed in a DISTRIBUTED manner (across multiple physical SERVERS) which increases the amount of EAST-WEST TRAFFIC in the DATA CENTER
- The traditional THREE-TIER ARCHITECTURE led to bottlenecks in the BANDWIDTH as well as VARIABILITY in the SERVER-TO-SERVER latency depending on the PATH the TRAFFIC takes
- To SOLVE this, SPINE-LEAF ARCHITECTURE (also called CLOS ARCHITECTURE) has become prominent in DATA CENTERS

RULES FOR SPINE-LEAF ARCHITECTURE

- Every LEAF SWITCH is connected to every SPINE SWITCH
- Every SPINE SWITCH is connected to every LEAF SWITCH
- LEAF SWITCHES do NOT connect to other LEAF SWITCHES
- SPINE SWITCHES do NOT connect to other SPINE SWITCHES
- END HOSTS (Servers, etc) ONLY connect to LEAF SWITCHES

![image](https://github.com/psaumur/CCNA/assets/106411237/73cbe190-f589-4307-8ce4-e3de8af2f1d5)

- The PATH taken by TRAFFIC is randomly chosen to balance the TRAFFIC LOAD among the SPINE SWITCHES
- Each SERVER is separated by the same number of “HOPS” (except those connected to the same LEAF) providing CONSISTENT LATENCY for EAST-WEST TRAFFIC

---

SOHO (SMALL OFFICE / HOME OFFICE)

- SMALL OFFICE / HOME OFFICE (SOHO) refers to the office of a small company, or a small home office with few DEVICES
    - Doesn’t have to be an actual home “office”; if your home has a NETWORK connected to the INTERNET it is considered a SOHO NETWORK

- SOHO NETWORKS don’t have complex needs, so all NETWORKING functions are typically provided by a SINGLE DEVICE, often called a “HOME ROUTER” or “WIRELESS ROUTER”
- The one DEVICE can serve as a:
    - ROUTER
    - SWITCH
    - FIREWALL
    - WIRELESS ACCESS POINT
    - MODEM

![image](https://github.com/psaumur/CCNA/assets/106411237/c9edf179-f333-4fec-9e95-ee291b5eb84c)

![image](https://github.com/psaumur/CCNA/assets/106411237/7d606552-8939-41c1-ad85-13face1d27f5)

---

## Campus LAN Topologies

### Two-Tier (Collapsed Core) Architecture
The Two-Tier LAN architecture is designed for small-to-medium-sized networks. It consolidates the network structure into two hierarchical layers:
- **Access Layer:** Where end-user devices (PCs, laptops, printers, IP phones, access points) connect to the network. Switches in this layer generally perform Layer 2 switching, QoS classification/marking, and security policies (Port Security, DHCP Snooping, Dynamic ARP Inspection).
- **Distribution (Collapsed Core) Layer:** Combines the functions of the Distribution Layer and the Core Layer into one. It aggregates connections from the Access Layer, serves as the routing boundary (Layer 3 switching, routing protocols, inter-VLAN routing, and ACLs), and connects to WAN/Internet services.

### Three-Tier Architecture
The Three-Tier LAN architecture is designed for larger networks (e.g., enterprise campus networks with multiple buildings). It introduces a dedicated third layer to ensure high-performance scaling:
- **Access Layer:** End-user connectivity, Layer 2 boundary, security and QoS features.
- **Distribution Layer:** Aggregates Access Layer switches. Performs Layer 3 routing, security access control, and policy-based traffic flow control. It prevents Access Layer issues from impacting the Core Layer.
- **Core Layer:** Connects multiple Distribution Layer modules together. The primary objective is **high-speed packet transport (switching/routing)**. CPU-intensive operations (such as deep packet inspection, security filtering, and complex QoS markings) are avoided here to optimize forwarding speed. It uses Layer 3 links exclusively (no STP).

### Spine-Leaf Architecture (Data Center CLOS)
The Spine-Leaf architecture is the modern standard for data centers, replacing traditional three-tier designs to optimize performance for high-volume **East-West traffic** (server-to-server traffic inside the data center):
- **Leaf Switches:** Connect to endpoints (servers, storage arrays, firewalls). Every Leaf switch is connected to every Spine switch. Leaf switches do not connect to other Leaf switches.
- **Spine Switches:** Form the high-speed backbone. Spine switches only connect to Leaf switches and do not connect to each other.
- **Traffic Patterns:** All endpoints are separated by exactly two hops (Leaf-to-Spine-to-Leaf), which provides consistent, predictable latency. Dynamic routing (ECMP - Equal Cost Multi-Pathing) balances traffic across all available paths.

### Comparison Table

| Architecture | Key Layers | Primary Traffic Flow | Latency Characteristics | Target Environment |
| --- | --- | --- | --- | --- |
| **Two-Tier** | Access, Distribution (Collapsed Core) | North-South (Client-to-Server) | Low-to-Medium (simple path) | Small-to-Medium offices, SOHO |
| **Three-Tier** | Access, Distribution, Core | North-South (Client-to-Server) | Variable (depends on path/hops) | Large Campus, Enterprise offices |
| **Spine-Leaf** | Leaf, Spine | East-West (Server-to-Server) | Extremely low, predictable & consistent | Modern Data Centers, Cloud environments |

### When to Use Each
- **Use Two-Tier (Collapsed Core)** when the network is relatively small (typically fewer than 3-4 distribution blocks/buildings) and budget/complexity must be kept low while maintaining redundancy.
- **Use Three-Tier (Core-Distribution-Access)** when the campus spans multiple buildings or large floors where aggregating traffic onto a dedicated, high-speed core backbone is necessary to scale and avoid full-mesh connectivity between distribution switches.
- **Use Spine-Leaf** in virtualization-heavy or cloud data center environments where servers constantly communicate with each other (East-West traffic) and require predictable, ultra-low latency.

