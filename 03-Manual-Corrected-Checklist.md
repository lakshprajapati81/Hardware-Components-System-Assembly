# Manually Corrected Troubleshooting Checklist

## Review Method

The original AI-generated checklist was reviewed manually without using AI.

The main correction was to make the electrical isolation and ESD safety
procedure an explicit first step before any physical component is
handled or reseated.

---

# Corrected Desktop PC No-Boot Troubleshooting Flow

## Step 1 — Safety, Power Isolation and ESD

- [ ] Stop troubleshooting before touching internal components.
- [ ] Shut down the system if it is running.
- [ ] Switch off the PSU.
- [ ] Disconnect the AC power cable.
- [ ] Follow appropriate ESD precautions before handling components.
- [ ] Keep the work area clear of loose screws and conductive objects.

**Do not reseat RAM, GPU, storage, or other internal components while
the system is energized.**

---

## Step 2 — Check External Power

- [ ] Confirm the AC power source and cable are connected correctly.
- [ ] Confirm the PSU switch is in the ON position when testing.
- [ ] Check for obvious cable damage.
- [ ] Press the power button and observe the system response.

---

## Step 3 — Check Internal Power Connections

With the system powered off and AC power disconnected:

- [ ] Check the 24-pin motherboard power connector.
- [ ] Check the CPU power connector.
- [ ] Check GPU power connectors if required.
- [ ] Check SATA power connections where applicable.
- [ ] Confirm that no connector is loose.

---

## Step 4 — Check RAM

- [ ] Confirm the RAM module is correctly aligned.
- [ ] Confirm the retaining clips are locked.
- [ ] Verify that the RAM type is supported.
- [ ] Check the recommended motherboard slot.
- [ ] Reseat the RAM only after power has been isolated.
- [ ] If required, test one known-good module or an appropriate slot.

---

## Step 5 — Check CPU and Motherboard

- [ ] Confirm the CPU is correctly installed.
- [ ] Check the CPU socket for installation issues.
- [ ] Confirm the CPU power connector is attached.
- [ ] Confirm the CPU cooler is correctly installed.
- [ ] Verify motherboard–CPU compatibility.
- [ ] Check CPU support/BIOS requirements where applicable.
- [ ] Check motherboard diagnostic LEDs or beep codes.

---

## Step 6 — Check GPU and Display

- [ ] Confirm the GPU is correctly seated.
- [ ] Check required GPU power connectors.
- [ ] Confirm the monitor is powered on.
- [ ] Check the display cable.
- [ ] Confirm the cable is connected to the correct video output.

---

## Step 7 — Check Storage

- [ ] For SATA storage, verify SATA data and power connections.
- [ ] For NVMe storage, verify correct M.2 installation.
- [ ] Confirm the storage device is properly secured.
- [ ] Enter BIOS/UEFI and verify storage detection.

---

## Step 8 — Perform POST/BIOS Verification

- [ ] Power on the system.
- [ ] Confirm that the system reaches POST.
- [ ] Check motherboard diagnostic indicators.
- [ ] Enter BIOS/UEFI.
- [ ] Verify CPU detection.
- [ ] Verify RAM capacity/detection.
- [ ] Verify storage detection.
- [ ] Verify GPU detection where applicable.

---

## Step 9 — Operating-System Troubleshooting

Only after hardware successfully completes POST:

- [ ] Verify the correct boot device.
- [ ] Check boot order.
- [ ] Check whether the operating system loads.
- [ ] Investigate OS/software issues if hardware initialization is normal.

---

# ABC Solutions Application

The checklist is applied to the ABC Solutions workstation from Section C.

The technician should stop at the first stage that identifies the actual
failure.

Examples:

| Reported Issue | Checklist Stage |
|---|---|
| System receives no power | Step 2–3 |
| RAM not detected / memory POST error | Step 4 |
| CPU unsupported by motherboard | Step 5 |
| No display from dedicated GPU | Step 6 |
| Storage not detected | Step 7 |
| Hardware detected but OS does not boot | Step 9 |

For the actual workstation, the observed failure should be recorded
using the corresponding evidence and diagnostic result.
