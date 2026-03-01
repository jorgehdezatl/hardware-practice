# PC Hardware Familiarization Project

![Components Removed](screenshots/components-removed.jpeg)
*All major components removed and identified: CPU, RAM, SSD, motherboard, and CPU cooler*

## Overview
Disassembled and rebuilt desktop computer to develop hands-on hardware experience in preparation for data center technician roles.

## System Specifications
- **CPU:** AMD A10-7860K (quad-core APU with integrated Radeon R7 graphics)
- **RAM:** 16GB DDR3
- **Storage:** 120GB SSD
- **OS:** Ubuntu 24.04.1 LTS

## Components Identified & Worked With

### Central Processing Unit (CPU)
- AMD A10-7860K - the processor/"brain" that executes all calculations
- Sits in socket on motherboard with retention arm mechanism
- Requires thermal paste interface between CPU and cooler for heat transfer

### Random Access Memory (RAM)
- 16GB DDR3 module
- Mounts directly to motherboard DIMM slots (no cables)
- Provides temporary working memory for running applications

### Solid State Drive (SSD)
- 120GB storage capacity
- Permanent storage for OS, files, and programs
- Connected via SATA cable to motherboard

### CPU Cooler
- Heat dissipation tower with fan
- Sits directly on top of CPU
- Uses thermal paste to transfer heat from CPU to cooler base

### Motherboard
- Central hub connecting all components
- Houses CPU socket, RAM slots, storage connections
- Routes all USB, audio, video, and power connections

## Process

1. Removed side panel to access internal components
2. Disconnected and removed CPU cooler (discovered thermal paste interface)
3. Removed RAM module from DIMM slot
4. Disconnected and removed SSD
5. Removed motherboard from case
6. Released retention arm and removed CPU from socket
7. Examined all components and documented learning
8. Reassembled system in reverse order
9. Verified successful boot and monitored operating temperatures

## Key Learnings

**Component Architecture:**
- Motherboard functions as central connection hub for all components
- RAM mounts directly to board while storage requires cabling
- CPU generates significant heat requiring active cooling solution

**Thermal Management:**
- Thermal paste creates heat-conducting interface between CPU and cooler
- Without proper paste application, CPU temperatures rise and fan noise increases
- Monitoring tools (Linux `sensors`) verify safe operating temperatures

**Case Design:**
- Identified difference between removable component screws and permanent structural rivets
- Learned not all fasteners are meant to be removed during standard maintenance

**System Verification:**
- POST (Power-On Self-Test) confirms successful hardware reassembly
- Temperature monitoring provides objective performance metric
- Observed CPU temps of 40-46°C under light load (YouTube playback)

## Skills Demonstrated

- Hardware component identification and function
- Proper handling of sensitive electronics (ESD awareness, component grip points)
- Systematic disassembly and reassembly methodology
- Cable management and connector identification
- Thermal paste application and CPU cooling principles
- Linux system monitoring (`sensors` command for temperature tracking)
- Technical documentation with photographic evidence

## Challenges Encountered

**Case Rivets:**
Initially attempted to remove what appeared to be fasteners but discovered these were permanent structural rivets holding the case frame together. Learned to distinguish between removable component hardware and permanent case architecture.

**Thermal Paste:**
Completed initial rebuild using existing thermal paste (reused from disassembly) for immediate testing. Observed slightly elevated temperatures and increased fan noise under load, confirming the importance of fresh paste application. Plan to apply new thermal paste for optimal thermal performance.

## Outcome

Successfully disassembled and rebuilt complete system with all components functional. System boots to Ubuntu desktop, all hardware detected, temperatures within safe operating range. Project validated understanding of PC architecture and provided hands-on experience with component handling.

**Boot Status:** ✅ Successful  
**Component Detection:** ✅ All hardware recognized  
**Operating Temperature:** ✅ 40-46°C under light load (safe range)  


## Next Steps

- Apply fresh thermal paste for improved cooling efficiency
- Monitor temperature improvement with proper paste application
- Use system for continued Linux administration practice and home lab projects

## Application to Data Center Work

This hands-on experience directly translates to data center technician responsibilities:

- **Server Component Replacement:** Practiced physical handling of CPU, RAM, and storage - same components serviced in production servers
- **Thermal Management:** Understood heat dissipation requirements critical in high-density data center environments
- **Systematic Approach:** Followed logical troubleshooting methodology (identify, remove, verify, reassemble, test)
- **Documentation:** Created detailed record of work performed - essential for change management in production environments
- **Verification Testing:** Used monitoring tools to confirm successful hardware maintenance

---

## Screenshots

1. `01-pc-before-disassembly.jpg`
2. `02-side-panel-removed.jpg`
3. `03-components-removed.jpg`
4. `04-reassembled-panel-off.jpg`
5. `05-successful-boot-ubuntu.jpg`

