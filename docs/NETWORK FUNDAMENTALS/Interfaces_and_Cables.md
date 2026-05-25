# 2. INTERFACES AND CABLES

SWITCHES provide many PORTS for connectivity (usually 24)

These PORTS tend to be RJ-45 (Registered Jack) ports.

---

WHAT IS ETHERNET?

- Ethernet is a collection of network protocols/standards.

Why do we need network protocols and standards?

- provide common communication standards over networks.
- provide common hardware standards to allow connectivity between devices.



Connections between devices operates at a set speed.

These speeds are measured in "bits per second" (bps)

A bit is a value of "0" or "1".
A byte is 8 bits (0s and 1s)

| Size | # of Bits |
| --- | --- |
| 1 kilobit (Kb) |  1,000 |
| 1 megabit (Mb) | 1,000,000 |
| 1 gigabit (Gb) | 1,000,000,000 |
| 1 terabit (Tb) | 1,000,000,000,000  |

Ethernet standards are:

- Defined in the IEEE 802.3 standard in 1983
- IEEE = Institute of Electrical and Electronics Engineers

ETHERNET STANDARDS (COPPER)

| Speed | Common Name | Standard | Cable Type | Max Transmission Distance |
| --- | --- | --- | --- | --- |
| 10 Mbps | Ethernet | 802.3i | 10BASE-T | 100m Max |
| 100 Mbps | Fast Ethernet | 802.3u | 100BASE-T | 100m Max |
| 1 Gbps | Gigabit Ethernet | 802.3ab | 1000BASE-T | 100m Max |
| 10 Gbps | 10 Gigabit Ethernet | 802.3an | 10GBASE-T | 100m Max |

BASE = refers to Baseband Signaling

T = Twisted Pair 

Most Ethernet uses copper cables.

UTP or Unshielded Twisted Pair
(no metallic shield)
Twist protects against EMI (Electromagnetic Interference)

Most use 8 wires (4 pairs) however ...

10/100BASE-T = 2 pairs (4 wires)

![image](https://github.com/psaumur/CCNA/assets/106411237/00b27997-a78a-4e81-a878-7f8ab7e3279e)


---

How do devices communicate via their connections?

Each ethernet cable has a RJ-45 plug with 8 pins on the ends.

![image](https://github.com/psaumur/CCNA/assets/106411237/323930c9-3387-4bf9-aae1-f61db0fd9c04)


- PCs Transmit(TX) data on Pins #1-2
- Switches Receive(RX) data on Pins #1-2
- PCs Receive(RC) data on Pins #3,6
- Switches Transmit(TX) data on Pins #3,6

This allows Full-Duplex transmission of data.

---

What if a Router / Switch connect?

![image](https://github.com/psaumur/CCNA/assets/106411237/907259d9-1837-4d53-8f45-a42934fb66f2)


- Routers Transmit(TX) data on Pins #1-2
- Routers Receive(RX) data on Pins #3,6
- Switches Transmit(TX) data on Pins #3,6
- Switches Receive(RX) data on Pins #1-2

Routers and PCs connect the same way with Switches.

The cable used to connect is called a "Straight-Through" cable.

---

What if we want to connect similar devices to each other?

We CANNOT use a "Straight-Through" cable.
We MUST use a "Crossover" cable.

This cable swaps the pins on one end to allow connection to work.

![image](https://github.com/psaumur/CCNA/assets/106411237/d98646ad-366f-4e96-8c6f-f6b5f32f9bdc)


PIN#1 -----> PIN#3
PIN#2 -----> PIN#6

PIN#3 -----> PIN#1
PIN#6 -----> PIN#2

---

| DEVICE TYPE | TRANSMIT (TX) PINS | RECEIVE (RX) PINS |
| --- | --- | --- |
| ROUTER | 1 and 2 | 3 and 6 |
| FIREWALL | 1 and 2 | 3 and 6 |
| PC | 1 and 2 | 3 and 6 |
| SWITCH | 3 and 6 | 1 and 2 |

---

Most modern equipment now has AUTO MDI-X which **automatically detects** which pins their neighbour is transmitting on and adjust the pins they receive data on.

1000BASE-T/10GBASE-T = 4 pairs (8 wires)

Each wire pair is **bidirectional** so can transmit/receive much faster than 10/100BASE-T.

![image](https://github.com/psaumur/CCNA/assets/106411237/763c841a-d7b5-4e87-8500-b54d623af620)


---

Fiber-Optic Connections:

- Defined in the IEEE 802.3ae standard

SFP Transceiver (Small Form-Factor Pluggable) allows fiber-optic cables to connect to switches/routers.

- Have separate cables to transmit / receive.

4 parts to a fiber-optic cable.

![image](https://github.com/psaumur/CCNA/assets/106411237/70b81cde-265f-413b-815b-3e7184ea0586)


There are TWO types of fiberoptic cable.

Single-Mode:

![image](https://github.com/psaumur/CCNA/assets/106411237/d9a4b633-44c2-491d-92e4-329dd3b9074b)


- Narrower than multimode
- Lighter enters at a single angle (mode) from a laser-based transmitter.
- Allows longer cables than both UTP and multimode fiber.
- More expensive than multimode fiber (due to more expensive laser-based SFP transmitters)

Multimode:

![image](https://github.com/psaumur/CCNA/assets/106411237/e73ec4d0-9aa1-4a75-848c-3af70e770dce)


- Core is wider than Single-mode
- Allows multiple angles (modes) of light waves to enter core
- Allows longer cables than UTP but shorter than single-mode
- Cheaper than single-mode fiber (due to cheaper LED-based SFP transmitter)

---

Fiber Optic Standards:

| Speed | Standard | Connection Speed | Mode Support | Max Transmission Distance |
| --- | --- | --- | --- | --- |
| 1000BASE-LX | 802.3z | 1 Gbps | Multimode / Single | 550 meters (Multi)  / 5km (Single) |
| 10GBASE-SR | 802.3ae | 10 Gbps | Multimode | 400 meters |
| 10GBASE-LR | 802.3ae | 10 Gbps | Single | 10 kilometers |
| 10GBASE-ER | 802.3ae | 10 Gbps | Single | 30 kilometers |

---

UTP vs Fiber-Optic Cabling:

UTP are:

- Lower cost than fiber-optic.
- Shorter maximum distance than fiber-optic (~100m).
- Can be vulnerable to EMI (Electromagnetic Interference).
- RJ45 ports used with UTP are cheaper than SFP ports.
- Emit (leak) a faint signal outside of cable, which can be copied (security risk).

Fiber-Optic:

- Higher cost than UTP.
- Longer maximum distance than UTP.
- No vulnerability to EMI.
- SFP ports are more expensive than RJ45 ports (single-mode is more expensive than multimode).
- Does not emit any signal outside of the cable (no security risk).

---

## Power over Ethernet (PoE)

### What is PoE?
Power over Ethernet (PoE) is a technology that allows network cables (UTP) to carry electrical power alongside data traffic. This eliminates the need for a separate external power outlet and power adapter for each connected network device.

### IEEE PoE Standards
There are three main IEEE standards for PoE, which dictate maximum power delivered by the switch (PSE) and received by the end device (PD):

| Standard | Common Name | Max Power (at PSE Port) | Max Power (at PD) | Supported Wire Pairs |
| --- | --- | --- | --- | --- |
| **IEEE 802.3af** | PoE (Type 1) | 15.4 W | 12.95 W | 2 pairs (10/100) or 4 pairs (1G) |
| **IEEE 802.3at** | PoE+ (Type 2) | 30.0 W | 25.5 W | 2 pairs or 4 pairs |
| **IEEE 802.3bt** | UPOE / PoE++ (Type 3) | 60.0 W | 51.0 W | 4 pairs |
| **IEEE 802.3bt** | High-Power PoE (Type 4) | 90.0 - 100.0 W | 71.3 - 90.0 W | 4 pairs |

### PoE Classes
PoE devices negotiate their power needs based on power classes (Class 0 through Class 8):
- **Class 0:** Default (up to 15.4W at PSE)
- **Class 1:** Very low power (up to 4.0W at PSE)
- **Class 2:** Low power (up to 7.0W at PSE)
- **Class 3:** Mid power (up to 15.4W at PSE)
- **Class 4:** High power / PoE+ (up to 30W at PSE)
- **Class 5 to 8:** Very high power / PoE++ (up to 45W - 90W at PSE)

### PSE vs PD
- **Power Sourcing Equipment (PSE):** The device that provides power down the Ethernet cable. Typically a PoE-enabled **Switch** (Endspan) or a PoE **Injector** (Midspan).
- **Powered Device (PD):** The device that receives and consumes the power. Examples include **IP Phones**, **Wireless Access Points (APs)**, and **IP Security Cameras**.

### PoE Switch Configuration on Cisco IOS
By default, Cisco switchports automatically detect if a connected device is a PD and supply the appropriate power class. However, you can manage and monitor PoE using the CLI:

#### Monitoring PoE Status
- `show power inline`: Displays the overall PoE budget, consumed power, and per-port PoE status.
- `show power inline gigabitethernet0/1`: Displays detailed PoE information for a specific interface.

#### Cisco IOS CLI Commands
```default
SW1# configure terminal
SW1(config)# interface gigabitethernet0/1

! Disable PoE on the port completely
SW1(config-if)# power inline never

! Restore default auto-detection (recommended)
SW1(config-if)# power inline auto

! Optionally restrict/limit maximum wattage to the port (e.g., limit to 15.4W)
SW1(config-if)# power inline consumption 15400
```

### Common PoE Use Cases
- **IP Phones:** Can be placed anywhere without needing AC power outlets, allowing easy desktop deployment.
- **Wireless Access Points (APs):** Typically mounted on ceilings or high walls where AC power outlets are unavailable or difficult to install.
- **IP Cameras:** Often installed in outdoor or remote locations for surveillance without requiring nearby power sources.
