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

## Components Identified

| No. | Component | Function | Make / Model | Key Specification |
|-----|-----------|----------|--------------|-------------------|
| 1 | Motherboard | Main circuit board that connects the major hardware components and allows them to communicate. | To be identified | To be identified |
| 2 | CPU | Executes instructions, performs calculations, and processes system operations. | To be identified | To be identified |
| 3 | RAM | Provides temporary high-speed memory for data and instructions currently being used by the system. | To be identified | To be identified |
| 4 | GPU | Processes and renders graphical information for display and graphics-intensive applications. | To be identified | To be identified |
| 5 | Storage Device | Provides permanent storage for the operating system, applications, and user data. | To be identified | To be identified |
| 6 | Cooling System | Removes heat generated by components and helps maintain safe operating temperatures. | To be identified | To be identified |

---

## 1. Motherboard

### Function

The motherboard is the main circuit board of the computer. It provides
connections between the CPU, RAM, storage, GPU, power supply, and other
hardware components.

### Identification

- **Make:** To be identified
- **Model:** To be identified
- **CPU Socket:** To be identified
- **Chipset:** To be identified

### Evidence

![Motherboard](/motherboard.jpg)

---

## 2. CPU

### Function

The CPU (Central Processing Unit) executes instructions and performs the
calculations required by the operating system and applications.

### Identification

- **Make:** To be identified
- **Model:** To be identified
- **Cores:** To be identified
- **Threads:** To be identified
- **Clock Speed:** To be identified

### Evidence

![CPU](/cpu.jpg)

---

## 3. RAM

### Function

RAM provides temporary high-speed memory that stores data and instructions
currently required by running programs.

### Identification

- **Make:** To be identified
- **Capacity:** To be identified
- **Type:** To be identified
- **Speed:** To be identified

### Evidence

![RAM](/ram.jpg)

---

## 4. GPU

### Function

The GPU processes and renders graphical data, images, video, and graphics
workloads.

### Identification

- **Make:** To be identified
- **Model:** To be identified
- **VRAM:** To be identified

### Evidence

![GPU](/gpu.jpg)

---

## 5. Storage Device

### Function

The storage device provides permanent storage for the operating system,
applications, documents, and other user data.

### Identification

- **Type:** To be identified
- **Make:** To be identified
- **Model:** To be identified
- **Capacity:** To be identified
- **Interface:** To be identified

### Evidence

![Storage](/storage.jpg)

---

## 6. Cooling System

### Function

The cooling system removes heat produced by components such as the CPU and
GPU. It helps maintain safe temperatures and system stability during operation.

### Identification

- **Type:** To be identified
- **Make:** To be identified
- **Model:** To be identified
- **Cooling Method:** To be identified

### Evidence

![Cooling System](/cooling.jpg)

---

## Conclusion

The core hardware components of the desktop system were identified and
documented. Their functions and visible specifications were recorded, and
photographic evidence was included for verification.
