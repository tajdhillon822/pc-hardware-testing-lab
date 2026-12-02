# PC Hardware Testing & Diagnostics Lab

A hands-on lab in which a desktop PC was disassembled and each major component was tested using ESD-safe handling, a multimeter, BIOS health checks, the Windows Memory Diagnostic, BurnInTest and CHKDSK.

## System Under Test

| Component | Detail |
|---|---|
| Motherboard | Gigabyte H97M-D3H (BIOS F6) |
| CPU | Intel Core i5-4590, 3.3 GHz base clock, turbo ratio 37 |
| RAM | 4 x 8 GB DDR3 (32 GB), CL11, about 1600 MHz, dual channel |
| Storage | 2 x WDC WD1003FZEX (1 TB each) |
| OS | Windows 10 (build 19043) |

## Safety & ESD Protection

**Equipment:** anti-static mat, anti-static wrist strap, clean and organized work surface.

1. Ground yourself before touching components.
2. Place components on the anti-static mat as soon as they are removed.
3. Avoid touching circuit board traces and connector pins.
4. Store spare components in anti-static bags.

Static discharge too small to feel can still damage components, and the damage may not show up right away.

![Components laid out on the anti-static mat](images/image1.jpeg)
![Disassembled system](images/image2.jpeg)

## Disassembly

**Before starting:** shut the system down fully, unplugged every cable (power, peripherals, network) and photographed the original cable connections.

**Removal order:**
1. Disconnect all cables from the motherboard (24-pin ATX, 8-pin CPU, SATA data, front panel, fan headers)
2. Remove expansion cards
3. Remove RAM modules (release both clips, lift straight up)
4. Remove the motherboard (check for forgotten cables underneath)
5. Remove the PSU
6. Remove the storage drives

## Testing Order

1. **PSU first:** nothing else can be tested without stable power, and a faulty PSU can damage other parts.
2. **RAM second:** needed for the BIOS and OS to run, and memory errors can look like CPU faults.
3. **CPU third:** needs good power and RAM, and the stress test also validates cooling.
4. **Storage last:** booting the OS validates the whole system.

## Test 1: Power Supply (PSU)

**Method:** paperclip test plus digital multimeter.

1. Bridge the green wire (PS_ON) to a black wire (ground) on the 24-pin ATX connector so the PSU starts without a motherboard.
2. Switch the PSU on and confirm the fan spins.
3. Measure each rail with the multimeter (black probe on ground, red probe on the rail).

**Multimeter readings:**

| Wire | Expected | Measured | Tolerance (±5%) | Result |
|---|---|---|---|---|
| Orange | +3.3 V | 3.3 V | 3.14 V - 3.47 V | Pass |
| Red | +5 V | 4.94 V | 4.75 V - 5.25 V | Pass |
| Blue | +12 V | 11.48 V | 11.4 V - 12.6 V | Pass |

**BIOS readings:** the PC Health Status page was also checked with the system running.

| Rail | BIOS reading | Tolerance (±5%) | Result |
|---|---|---|---|
| +3.3 V | 3.344 V | 3.14 V - 3.47 V | Pass |
| +5 V | 5.040 V | 4.75 V - 5.25 V | Pass |
| +12 V | 12.168 V | 11.4 V - 12.6 V | Pass |

![BIOS PC Health Status: voltages, temperatures and fan speeds](images/image3.jpeg)

**Conclusion:** every rail was within ±5% in both sets of readings.

## Test 2: RAM

**BIOS checks:** all four DIMMs (4 x 8 GB, CL11) are detected, 32768 MB in total, running at about 1600 MHz in dual channel, and the system boots to the BIOS.

![BIOS CPU and memory details](images/image5.jpeg)

**Windows Memory Diagnostic:** ran the standard test (2 passes) from Administrative Tools, restarting into the diagnostic environment.

![Windows Memory Diagnostic running](images/image6.jpeg)

**Result:** Event Viewer (Windows Logs > System, source MemoryDiagnostics-Results, event 1201) reports that the diagnostic tested the memory and detected no errors.

![Event Viewer showing no memory errors](images/image4.jpeg)

## Test 3: CPU

**BIOS checks:** the BIOS identifies the CPU as an Intel Core i5-4590 (3.3 GHz base, turbo ratio 37) running at about 3.67 GHz. CPU temperature read 36 to 38 °C at idle, and the CPU fan was spinning at 1062 RPM.

![BIOS M.I.T. current status](images/image8.jpeg)

**Stress test:** PassMark BurnInTest 10.1 (evaluation version), using a 3-minute test configuration. Tests run: CPU, 2D graphics, 3D graphics, memory, video playback, sound, disk (C:) and temperature.

**Result:** all tests passed with no errors.

![BurnInTest dashboard, all tests passed](images/image7.jpeg)

## Test 4: Storage

- **Detection:** Device Manager lists two WDC WD1003FZEX drives.
- **Capacity:** C: is 921 GB with 37.2 GB used; a second volume (E:) is 931 GB.
- **File system check:** `chkdsk` in read-only mode scanned the C: volume (NTFS) and reported no problems and 0 KB in bad sectors.
- **Burn-in:** the BurnInTest disk test on C: passed.
- **Boot test:** the system boots into Windows.

![Drives in Device Manager](images/image11.jpeg)
![Storage usage](images/image9.jpeg)
![CHKDSK result](images/image10.jpeg)

## Results Summary

| Component | Method | Result |
|---|---|---|
| PSU | Multimeter and BIOS voltage readings | All rails within ±5% |
| RAM | BIOS detection and Windows Memory Diagnostic | 32 GB detected, no errors |
| CPU | BIOS checks and 3-minute BurnInTest | No errors |
| Storage | Device Manager, CHKDSK, BurnInTest disk test, OS boot | No problems found |

## Lessons Learned

1. **ESD protection matters:** damage can be invisible and show up later.
2. **Test in order:** PSU, then RAM, CPU and storage avoids chasing false faults.
3. **Document everything:** photos and measurements make troubleshooting much easier.
4. **Cross-check with more than one tool:** BIOS, multimeter and software readings each catch different things.
5. **Test the whole system, not just parts:** a combined burn-in exercises CPU, memory, disk and graphics together.

## Future Improvements

- Capture SMART data for both drives (for example with CrystalDiskInfo)
- Run a longer burn-in and a full MemTest86 pass
- Document reassembly and first boot

## References

- [ESD Association](https://www.esda.org/)
- [MemTest86](https://www.memtest86.com/)
