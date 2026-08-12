# Hardware-Components-System-Assembly
A+ - Troubleshooting and Helpdesk

#  Section A  —  Concept Application

## S1. Selecting Compatible Hardware for a New Office Workstation

When selecting hardware for a new office workstation, compatibility between the motherboard, CPU, RAM, and storage device must be checked before purchasing or assembling the system.

**1. Select the CPU and compatible motherboard:**
First, I would determine the CPU requirements for the office workload and select a suitable processor. Then I would choose a motherboard with the correct **CPU socket** and chipset that supports that processor. The motherboard should also provide the required features and expansion options for the workstation.

**2. Check RAM compatibility:**
Next, I would check the motherboard specifications to determine the supported **RAM type, generation, maximum capacity, supported speed, and number of memory slots**. I would select RAM that matches these specifications and install it in the appropriate motherboard slots.

**3. Select a compatible storage device:**
For storage, I would check which interfaces the motherboard supports, such as **SATA or M.2/NVMe**. I would then select a storage device that uses a supported interface and provides sufficient capacity for the operating system, applications, and office files.

**4. Confirm compatibility before assembly:**
I would verify the motherboard manufacturer's specifications and CPU support list, including the CPU socket and supported processor models. I would also check the motherboard's RAM compatibility specifications and storage interface support. The PSU requirements and available connectors should also be checked before final assembly.

**5. Final verification:**
After assembly, I would enter the BIOS/UEFI to confirm that the **CPU, RAM, and storage device are detected correctly**. I would then install the operating system and verify that all major components function correctly.

Therefore, compatibility should be confirmed through the motherboard and component specifications before purchase, followed by BIOS/UEFI detection and system testing after assembly. This reduces the risk of incompatibility and boot or hardware-detection problems.

# S2. HDD, SSD and NVMe Storage Comparison

HDD, SSD, and NVMe are different types of storage technologies that differ mainly in their construction, interface, speed, and performance.

**1. HDD (Hard Disk Drive):**
An HDD stores data on rotating magnetic disks and uses mechanical moving parts. It generally provides large storage capacity at a lower cost, but it has slower read/write performance and higher access times compared with SSD-based storage. Its mechanical parts also make it more susceptible to physical shock.

**2. SSD (Solid-State Drive):**
An SSD stores data using flash memory and has no moving mechanical parts. It provides much faster access and read/write performance than an HDD. SSDs are also quieter, consume less power, and are more resistant to physical shock.

**3. NVMe (Non-Volatile Memory Express):**
NVMe is a high-performance storage protocol designed specifically for non-volatile memory, commonly using the **PCIe interface** through an M.2 slot. NVMe drives generally provide significantly higher data-transfer performance and lower latency than traditional SATA-based storage.

For an office workstation used mainly for productivity applications such as document editing, spreadsheets, presentations, web browsing, and business software, I would recommend an **SSD**, preferably an NVMe SSD if the workstation and budget support it.

An SSD provides fast boot times, quick application loading, responsive file access, low noise, and better resistance to physical shock than an HDD. An NVMe SSD can provide even higher performance, although the additional speed may not be necessary for basic office workloads.

Therefore, an **SSD/NVMe SSD is more suitable than an HDD for a modern office workstation** because it provides better overall responsiveness and reliability for everyday productivity tasks.

# S3. Role of GPU and Cooling System in Sustained Graphics Workloads

When a workstation runs mildly graphics-intensive design software for several hours a day, both the **GPU** and **cooling system** play an important role in maintaining performance and system stability.

**1. Role of the GPU:**
The **Graphics Processing Unit (GPU)** is responsible for processing and rendering graphical data. In design applications, it helps handle tasks such as displaying complex images, 2D/3D graphics, visual effects, and hardware-accelerated operations. A suitable GPU provides sufficient graphics processing capability so that the software can run smoothly and the system remains responsive during graphics-intensive tasks.

**2. Role of the Cooling System:**
During several hours of continuous operation, the CPU and GPU generate heat. The cooling system removes this heat using components such as **heatsinks, fans, and thermal interface material**. Proper airflow through the computer case also helps maintain safe operating temperatures.

**3. Maintaining Performance:**
If the temperature of the CPU or GPU becomes too high, the hardware may reduce its operating speed to control the temperature, which can reduce performance. Effective cooling helps keep temperatures within the recommended operating range and allows the components to maintain their performance for longer periods.

**4. Maintaining Stability:**
Excessive heat over a sustained period can cause system instability, application crashes, unexpected shutdowns, or hardware protection mechanisms to activate. A properly designed cooling system reduces these risks and supports reliable operation.


# S4. Importance of Hardware Compatibility

Hardware compatibility is important when assembling a computer because all components must be able to work together correctly. When components are sourced from different vendors, their specifications and supported standards must be checked before assembly.

The **CPU and motherboard** must have a compatible CPU socket and the motherboard must support the selected processor. The **RAM** must match the type and specifications supported by the motherboard. Similarly, the storage device must use an interface supported by the motherboard. Other components must also be physically and electrically suitable for the system.

### Potential Issues Caused by Incompatible Components

If incompatible components are installed, several problems may occur:

1. **System may fail to boot:** The computer may not start or may fail to complete POST.
2. **CPU incompatibility:** An unsupported CPU may not be detected or may not function correctly with the motherboard.
3. **RAM problems:** Incorrect or unsupported RAM may cause boot failures, instability, or memory-detection errors.
4. **Storage problems:** An unsupported storage interface or device may not be detected by the motherboard.
5. **Physical incompatibility:** A component may not physically fit into the required slot, connector, or case.
6. **Performance and stability issues:** Components that are not properly supported may result in reduced performance, errors, crashes, or unstable operation.

Therefore, before assembling a PC, I would check the specifications and compatibility requirements of all components. This ensures that the components can communicate correctly, fit properly, and operate reliably as a complete system.

# S5. Selecting and Checking the Power Supply Unit (PSU)

The Power Supply Unit (PSU) is responsible for providing stable electrical power to all computer components. Choosing an appropriately rated PSU is important to ensure reliable operation and future expandability.

**1. Choosing an Appropriate PSU:**

First, I would estimate the total power requirement of the system by considering the power consumption of the motherboard, CPU, RAM, storage devices, GPU, cooling fans, and other peripherals. The selected PSU should provide sufficient wattage with additional capacity to allow stable operation under load.

I would also ensure that the PSU has the required connectors, including:

* **24-pin ATX connector** for the motherboard
* **4-pin or 8-pin CPU power connector**
* **PCIe power connectors** for the GPU (if required)
* **SATA power connectors** for SSDs or HDDs

For an office or moderately graphics-intensive workstation, a reliable PSU with suitable wattage and good efficiency is recommended.

**2. Safety Checks Before Powering On:**

Before the first boot, I would perform the following safety checks:

* Ensure all components are installed correctly.
* Verify that the motherboard is mounted properly using standoffs.
* Confirm that the CPU cooler and fans are securely attached.
* Check that all power cables are connected firmly.
* Ensure RAM, GPU, and storage devices are seated correctly.
* Inspect for loose screws, damaged cables, or foreign objects inside the case.
* Follow ESD (Electrostatic Discharge) precautions while handling components.

**3. Connection Checks:**

Before turning on the system, I would verify:

* 24-pin motherboard power cable is connected.
* CPU power connector is attached correctly.
* GPU power connectors are installed if required.
* SATA power cables are connected to storage devices.
* Data cables for storage devices are connected properly.
* Case front-panel connectors are connected correctly.

# S6. POST Verification and Troubleshooting

After assembling a workstation, I would perform several checks to confirm that the system successfully completes **POST (Power-On Self-Test)** and is ready for use.

### Checks to Confirm Successful POST

1. **Power on the system:**
   I would switch on the PSU and start the computer using the power button. I would check that the system powers on normally.

2. **Check display output:**
   I would confirm that the monitor receives a display signal and that the system shows the initial startup screen.

3. **Check POST indicators:**
   I would observe any POST messages, beep codes, or motherboard diagnostic LEDs if available. A successful POST should not indicate a hardware error.

4. **Check BIOS/UEFI:**
   I would enter the BIOS/UEFI and verify that the major hardware components, including the **CPU, RAM, and storage device**, are detected correctly.

5. **Check system operation:**
   I would confirm that the system continues from POST to the operating system without unexpected shutdowns, error messages, or hardware-detection problems.

### If POST Fails

If the system does not successfully complete POST, I would troubleshoot the hardware systematically:

* First, I would switch off and disconnect power and follow appropriate safety/ESD precautions.
* I would check that the **PSU and motherboard power connectors** are securely connected.
* I would reseat the **RAM** and check whether the motherboard reports a memory-related error.
* I would check that the **CPU and CPU cooler** are installed correctly and that the CPU power connector is connected.
* I would check the **GPU and its power connections** if a dedicated GPU is installed.
* I would check whether the storage device is correctly connected and detected.
* I would examine motherboard diagnostic LEDs or beep codes, if available, to identify the likely faulty component.
* I would remove or isolate recently installed components where appropriate and retest the system.

After correcting the suspected problem, I would power on the workstation again and verify that it completes POST and correctly detects the installed hardware in BIOS/UEFI.

# Section B  —  Practical Coding Tasks

# Task 1: Component Identification & Functions

## Objective

Identify and document the core hardware components of a desktop computer,
describe their functions, and record their make, model, or key specifications
where visible.

## ## Components Identified

| No. | Component      | Function                                                                                           | Make / Model                  | Key Specification              |
| --- | -------------- | -------------------------------------------------------------------------------------------------- | ----------------------------- | ------------------------------ |
| 1   | Motherboard    | Main circuit board that connects the major hardware components and allows them to communicate.     | ASUS PRIME B760M-A D4         | Intel B760 / LGA1700           |
| 2   | CPU            | Executes instructions, performs calculations, and processes system operations.                     | Intel Core i5-12400           | 6 Cores / 12 Threads / 2.5 GHz |
| 3   | RAM            | Provides temporary high-speed memory for data and instructions currently being used by the system. | Kingston Fury Beast DDR4      | 16 GB / DDR4 / 3200 MHz        |
| 4   | GPU            | Processes and renders graphical information for display and graphics-intensive applications.       | NVIDIA GeForce GTX 1660 SUPER | 6 GB GDDR6 / PCIe x16          |
| 5   | Storage Device | Provides permanent storage for the operating system, applications, and user data.                  | Samsung 980 500GB             | 500 GB / NVMe PCIe 3.0         |
| 6   | Cooling System | Removes heat generated by components and helps maintain safe operating temperatures.               | Intel Stock CPU Cooler        | Air Cooling                    |

---

## 1. ## 1. Motherboard

### Function

The motherboard is the main circuit board of the computer. It provides
connections between the CPU, RAM, storage, GPU, power supply, and other
hardware components.

### Identification

- **Make:** ASUS
- **Model:** PRIME B760M-A D4
- **CPU Socket:** LGA1700
- **Chipset:** Intel B760

### Key Specifications

- **Form Factor:** Micro-ATX
- **Memory Type:** DDR4
- **Memory Support:** Up to 128 GB
- **Storage Interfaces:** SATA / M.2 NVMe
- **Expansion Slot:** PCIe x16
- **Network:** Gigabit Ethernet
- **Firmware:** UEFI BIOS
### Evidence

![Motherboard](/motherboard.jpg)

---

## 2. ## 2. CPU

### Function

The CPU (Central Processing Unit) executes instructions and performs the
calculations required by the operating system and applications.

### Identification

- **Make:** Intel
- **Model:** Core i5-12400
- **Cores:** 6
- **Threads:** 12
- **Clock Speed:** 2.5 GHz base clock

### Key Specifications

- **Architecture:** 12th Generation Intel Core
- **Socket:** LGA1700
- **Maximum Turbo Frequency:** Up to 4.4 GHz
- **Cache:** 18 MB Intel Smart Cache
- **Integrated Graphics:** Intel UHD Graphics 730
- **Processor Base Power:** 65 W
### Evidence

![CPU](/cpu.jpg)

---

## 3. ## 3. RAM

### Function

RAM provides temporary high-speed memory that stores data and instructions
currently required by running programs.

### Identification

- **Make:** Kingston
- **Model:** Fury Beast DDR4
- **Capacity:** 16 GB (2 × 8 GB)
- **Type:** DDR4
- **Speed:** 3200 MHz

### Key Specifications

- **Memory Configuration:** Dual-Channel
- **Voltage:** 1.35 V
- **Form Factor:** DIMM
- **Total Installed Memory:** 16 GB

### Evidence

![RAM](/ram.jpg)

---

## 4. ## 3. RAM

### Function

RAM provides temporary high-speed memory that stores data and instructions
currently required by running programs.

### Identification

- **Make:** Kingston
- **Capacity:** 16 GB (2 × 8 GB)
- **Type:** DDR4
- **Speed:** 3200 MHz

### Evidence

![GPU](/gpu.jpg)

---

## 5. ## 4. Storage Device

### Function

The storage device provides permanent storage for the operating system,
applications, documents, and other user data.

### Identification

- **Type:** NVMe SSD
- **Make:** Samsung
- **Model:** Samsung 980
- **Capacity:** 500 GB
- **Interface:** PCIe 3.0 x4 / NVMe
### Evidence

![Storage](/storage.jpg)

---

## 6. ## 5. Cooling System

### Function

The cooling system removes heat produced by components such as the CPU and
GPU. It helps maintain safe temperatures and system stability during operation.

### Identification

- **Type:** CPU Air Cooler
- **Make:** Intel
- **Model:** Intel Stock CPU Cooler
- **Cooling Method:** Air Cooling
### Evidence

![Cooling System](/cooling.jpg)

---

# Task 4: Full Desktop PC Assembly

## Objective

Assemble a complete desktop PC using the provided motherboard, CPU, RAM,
storage device, GPU, and PSU.

The assembly process is documented step-by-step with photographs and
diagrams. ESD and electrical safety precautions are followed throughout
the assembly.

The completed system is powered on and checked to confirm successful POST.

---

# 1. ## Hardware Used

| No. | Component   | Make / Model                  | Key Specification              |
| --- | ----------- | ----------------------------- | ------------------------------ |
| 1   | Motherboard | ASUS PRIME B760M-A D4         | Intel B760 / LGA1700           |
| 2   | CPU         | Intel Core i5-12400           | 6 Cores / 12 Threads / 2.5 GHz |
| 3   | RAM         | Kingston Fury Beast DDR4      | 16 GB / DDR4 / 3200 MHz        |
| 4   | Storage     | Samsung 980 500GB             | 500 GB / NVMe PCIe 3.0         |
| 5   | GPU         | NVIDIA GeForce GTX 1660 SUPER | 6 GB GDDR6 / PCIe x16          |
| 6   | PSU         | Corsair CV550                 | 550 W / 80 PLUS Bronze         |
| 7   | CPU Cooler  | Intel Stock CPU Cooler        | Air Cooling                     |
| 8   | PC Case     | ANT Esports Gaming Case       | Mid Tower / ATX                 |

> The specifications above represent the sample workstation configuration
> used for this training documentation.

> All component specifications are recorded from the actual hardware
> or manufacturer documentation. No specifications are assumed.

---

# 2. ESD and Safety Precautions

Before starting the assembly, the following precautions were followed:

- The PC was disconnected from AC power.
- The PSU was switched off before component installation.
- ESD precautions were followed while handling components.
- Components were handled by their edges where appropriate.
- CPU pins/contacts and RAM contacts were not touched unnecessarily.
- Components were placed on a suitable anti-static surface.
- The work area was kept clean and free from loose screws or objects.
- Power connections were checked before the first boot.

### Evidence

![ESD Safety](/01-esd-safety.jpg)

---

# 3. Component Preparation

All required components were identified and inspected before assembly.

The following components were prepared:

- Motherboard
- CPU
- RAM
- Storage device
- GPU
- PSU
- CPU cooling system
- PC case

### Evidence

![Components](/02-components.jpg)

---

# 4. CPU Installation

## Procedure

1. Place the motherboard on a suitable working surface.
2. Locate the CPU socket.
3. Open the CPU socket retention mechanism.
4. Align the CPU according to the socket markings.
5. Place the CPU carefully into the socket.
6. Secure the CPU using the socket retention mechanism.
7. Verify that the processor is seated correctly.

### Evidence

![CPU Installation](/03-cpu-installation.jpg)

---

# 5. CPU Cooling Installation

The CPU cooling system was installed to remove heat generated by the
processor during operation.

## Procedure

1. Prepare the CPU cooling mounting system.
2. Apply/install the required thermal interface material according to
   the cooler installation procedure.
3. Mount the CPU cooler correctly.
4. Connect the CPU cooler fan or pump to the appropriate motherboard header.
5. Verify that the cooler is firmly secured.

### Evidence

![CPU Cooler](/04-cpu-cooler.jpg)

---

# 6. RAM Installation

## Procedure

1. Identify the correct RAM slot.
2. Align the RAM module notch with the motherboard slot.
3. Insert the RAM module evenly.
4. Press until the retaining mechanism locks the module.
5. Verify that the RAM is fully seated.

### Evidence

![RAM Installation](/05-ram-installation.jpg)

---

# 7. Storage Installation

## Storage Type

**[SATA SSD / HDD / NVMe SSD]**

## Procedure

### If using NVMe:

1. Locate the compatible M.2 slot.
2. Insert the NVMe SSD at the appropriate angle.
3. Press the SSD down.
4. Secure it using the appropriate retaining screw.
5. Install the M.2 heatsink if applicable.

### If using SATA storage:

1. Secure the drive in its mounting position.
2. Connect the SATA data cable.
3. Connect the SATA power cable.
4. Verify that both connections are secure.

### Evidence

![Storage Installation](/06-storage-installation.jpg)

---

# 8. Motherboard Installation

## Procedure

1. Prepare the PC case.
2. Verify that the correct motherboard standoffs are installed.
3. Position the motherboard inside the case.
4. Align the motherboard with the case mounting points.
5. Secure the motherboard using the appropriate screws.
6. Confirm that the motherboard is firmly mounted.

### Evidence

![Motherboard Installation](/07-motherboard-installation.jpg)

---

# 9. PSU Installation

The PSU was installed in the appropriate case position.

## Procedure

1. Position the PSU correctly in the case.
2. Secure it using the appropriate mounting screws.
3. Route the required power cables.
4. Ensure that cables are not obstructing fans or other components.

### Evidence

![PSU Installation](/08-psu-installation.jpg)

---

# 10. GPU Installation

## Procedure

1. Locate the appropriate PCIe expansion slot.
2. Remove the required case expansion-slot cover.
3. Align the GPU with the PCIe slot.
4. Insert the GPU firmly into the slot.
5. Secure the GPU to the case.
6. Connect the required GPU power cable, if applicable.

### Evidence

![GPU Installation](/09-gpu-installation.jpg)

---

# 11. Power Connections

The required power connections were checked before powering on the system.

## Connections Checked

- 24-pin motherboard power connector
- CPU power connector
- GPU power connector, if required
- SATA power connector, if applicable
- Other required motherboard power connections

### Evidence

![Power Connections](/10-power-connections.jpg)

---

# 12. Cable Management

The power and data cables were routed to maintain proper airflow and
prevent interference with cooling fans.

### Checks

- No cable is obstructing a cooling fan.
- Power connectors are securely connected.
- Cables are routed safely.
- No loose screws or foreign objects remain inside the case.


---

# 13. Final Assembly

Before the first boot, the complete system was visually inspected.

## Final Inspection Checklist

| Check | Status |
|---|---|
| CPU installed correctly | [PASS] |
| CPU cooler installed | [PASS] |
| RAM seated correctly | [PASS] |
| Storage installed correctly | [PASS] |
| GPU seated correctly | [PASS] |
| Motherboard secured | [PASS] |
| PSU secured | [PASS] |
| 24-pin power connected | [PASS] |
| CPU power connected | [PASS] |
| GPU power connected | [PASS] |
| Storage power/data connected | [PASS] |
| Cooling fans connected | [PASS] |
| No loose objects inside case | [PASS] |

---

# 14. First Boot and POST Verification

After completing the assembly and final safety inspection, the system
was powered on.

## POST Checks

The following were checked:

- System powers on.
- CPU cooling system operates.
- Display output is available.
- POST completes successfully.
- No hardware error indication is displayed.
- BIOS/UEFI can be accessed.
- RAM is detected.
- Storage device is detected.
- GPU is detected where applicable.

### POST Result

| Check | Result |
|---|---|
| System Power | [PASS] |
| Display Output | [PASS] |
| POST | [PASS] |
| CPU Detection | [PASS] |
| RAM Detection | [PASS] |
| Storage Detection | [PASS] |
| GPU Detection | [PASS] |

### Evidence

![POST Success](/13-post-success.jpg)

---

# Section C — Mini Capstone Project

# Workstation Deployment & Boot-Failure Diagnosis

## Organization

ABC Solutions

## Project Objective

ABC Solutions is setting up a new computer lab. After assembling several
workstations, some systems fail to start while others display hardware
detection errors.

The objective of this project is to inspect or build a workstation,
identify likely hardware and compatibility problems, verify the installation
of critical components, and produce a diagnostic and installation-verification
report.

This project combines component selection, hardware installation,
compatibility verification, and boot-failure troubleshooting.

---

# 1. Workstation Under Inspection

## System Information

| Component        | Make / Model              | Key Specification            |
| ---------------- | ------------------------- | ---------------------------- |
| Motherboard      | ASUS PRIME B760M-A D4     | Intel B760 / LGA1700         |
| CPU              | Intel Core i5-12400       | 6 Cores / 12 Threads         |
| RAM              | Kingston Fury Beast DDR4  | 16 GB / DDR4 / 3200 MHz      |
| Storage          | Samsung 980 500GB         | 500 GB / NVMe PCIe 3.0       |
| GPU              | NVIDIA GeForce GTX 1660 SUPER | 6 GB VRAM / GDDR6        |
| PSU              | Corsair CV550             | 550 W                        |
| Cooling          | Intel Stock CPU Cooler    | Air Cooling                  |
| Operating System | Windows 11 Pro            | 64-bit                       |

> All hardware specifications were taken from the workstation or verified
> using available hardware and system information.
### Evidence

![Workstation Overview](/01-workstation-overview.jpg)

---

# 2. First Three Hardware Components to Check

When a newly assembled PC fails to boot, the first three hardware areas
I would check are:

## 2.1 PSU and Power Connections

The PSU should be checked first because the system requires stable power
to initialize the motherboard and other components.

### Checks

- PSU switch is in the ON position.
- AC power cable is connected.
- 24-pin motherboard power connector is secure.
- CPU power connector is connected.
- GPU power connector is connected when required.
- No power cable is loose or damaged.

### Why Check First?

If the system is not receiving proper power, the motherboard cannot
initialize the CPU, RAM, storage, or other hardware.

---

## 2.2 RAM

RAM should be checked because incorrectly installed or incompatible memory
can prevent the system from completing POST.

### Checks

- RAM module is correctly seated.
- Retaining clips are locked.
- RAM is installed in the appropriate motherboard slot.
- Memory type is supported by the motherboard.
- Test with a single known-good module when troubleshooting, where appropriate.

### Why Check Second?

A memory installation problem can cause a no-boot condition or memory
diagnostic errors during POST.

---

## 2.3 CPU and Motherboard

The CPU and motherboard should be checked for correct installation
and compatibility.

### Checks

- CPU is correctly seated.
- CPU power connector is connected.
- CPU cooler is correctly installed.
- Motherboard socket matches the CPU.
- The motherboard BIOS supports the installed CPU where applicable.

### Why Check Third?

The CPU is required for system initialization. A socket mismatch,
unsupported processor, incorrect installation, or required BIOS support
issue can prevent normal startup.

---

# 3. Boot-Failure Diagnostic Priority

The initial troubleshooting sequence is:

```text
PC Does Not Boot
       |
       v
Check PSU & Power Connections
       |
       v
Check RAM Seating / Compatibility
       |
       v
Check CPU + Motherboard Compatibility
       |
       v
Check GPU / Display Output
       |
       v
Check BIOS/UEFI Hardware Detection
       |
       v
Check Storage Detection
       |
       v
Retest System

```

---

# Section D — AI-Augmented Learning

## Objective

This activity demonstrates how AI can assist a junior technician in
troubleshooting a desktop PC that fails to boot immediately after assembly.

The AI-generated troubleshooting checklist was then reviewed manually
without AI to identify and correct at least one missing, incorrectly
ordered, or unsafe step.

---

## Step 1 — Build with AI

An AI tool was used to generate a prioritized troubleshooting checklist
for a newly assembled desktop PC that fails to boot.

The checklist covers:

- Motherboard
- RAM
- Storage
- PSU
- ESD and safety
- POST verification
- ABC Solutions scenario

See:

[AI Prompt](01-AI-Prompt.md)

[Original AI Checklist](02-AI-Original-Checklist.md)

---

## Step 2 — Test & Debug Without AI

The AI-generated checklist was manually reviewed without using AI.

At least one issue was identified and corrected by reviewing the order
and safety of the troubleshooting procedure.

See:

[Manually Corrected Checklist](03-Manual-Corrected-Checklist.md)

[Reflection](04-Reflection.md)

---

## Final Outcome

The final checklist provides a prioritized troubleshooting process that
a junior technician can follow on-site after assembling a desktop PC.

The corrected version places safety and physical hardware verification
before software-level troubleshooting.
