# PC Hardware Testing & Assembly

## Overview

This project demonstrates comprehensive hardware testing procedures, system disassembly/assembly, and component validation using industry-standard diagnostic tools and safety protocols.

## Objective

Perform complete hardware diagnosis to validate all components are functioning correctly before system deployment. This includes PSU voltage testing, RAM diagnostics, CPU stress testing, and storage validation.

## Safety & ESD Protection

### Equipment Used
- **Anti-static mat** - Protects components from ESD damage
- **Anti-static wrist strap** - Grounds technician to prevent static discharge
- **Proper work surface** - Clean, organized workspace

### ESD Safety Protocol
1. Ground yourself before touching components
2. Place components on anti-static mat immediately after removal
3. Avoid touching circuit board traces and connector pins
4. Store components in anti-static bags when not in use

![Disassembly Setup](images/image1.jpeg)
![Component Removal](images/image2.jpeg)

**Why ESD Protection Matters:**
- Static electricity can reach 25,000+ volts
- Components can be damaged by as little as 30 volts
- ESD damage may not be immediately apparent
- Damaged components fail prematurely

## Disassembly Process

### Step-by-Step Procedure

#### 1. Pre-Disassembly
- Powered down system completely
- Unplugged all cables (power, peripherals, network)
- Documented original cable connections with photos

#### 2. Component Removal Order
**Optimal sequence for safety and efficiency:**

1. **Disconnect all cables** from motherboard
   - Power connectors (24-pin ATX, 8-pin CPU)
   - SATA data cables
   - Front panel connectors
   - Fan headers

2. **Remove expansion cards** (if present)
   - Graphics card
   - Network card
   - Sound card

3. **Remove RAM modules**
   - Push release clips on both sides
   - Lift straight up (no rocking)
   - Place immediately on anti-static mat

4. **Remove motherboard**
   - Unscrew standoff screws (typically 6-9 screws)
   - Lift carefully to avoid bending
   - Check for forgotten cables underneath

5. **Remove PSU**
   - Unscrew from case (4 screws typically)
   - Extract carefully due to weight

6. **Remove storage drives**
   - HDDs from drive bays
   - SSDs from mounting points

**All components placed on anti-static mat immediately after removal**

## Component Testing Procedures

### Test 1: Power Supply Unit (PSU)

**Priority:** Tested first - without power, nothing else can be tested

#### Testing Method: Paperclip Test + Multimeter
**Equipment:**
- Digital multimeter
- Paperclip or jumper wire
- PSU with 24-pin ATX connector

#### Procedure
1. **Simulate motherboard connection**
   - PSU will not power on without motherboard signal
   - Bridge Green wire (PS_ON) to any Black wire (Ground)
   - This tricks PSU into thinking motherboard requested power-on

2. **Power on PSU**
   - Flip PSU power switch to ON
   - Fan should spin up
   - If no fan spin, PSU may be faulty

3. **Voltage testing with multimeter**

![PSU Testing Setup](images/image3.jpeg)

**Voltage Rails Tested:**

| Wire Color | Expected Voltage | Measured Voltage | Tolerance | Status |
|------------|-----------------|------------------|-----------|--------|
| Orange | +3.3V | 3.3V | ±5% (3.14V - 3.47V) | ✅ Pass |
| Red | +5V | 4.94V | ±5% (4.75V - 5.25V) | ✅ Pass |
| Blue | +12V | 11.48V | ±5% (11.4V - 12.6V) | ✅ Pass |

**Testing Points:**
- Black wire = Ground (negative probe)
- Colored wire = Positive rail (positive probe)

#### Results Analysis
All voltage readings within acceptable tolerance:
- **3.3V rail:** Exact spec - powers RAM, chipset
- **5V rail:** 1.2% below spec - acceptable, powers SATA, USB
- **12V rail:** 4.3% below spec - acceptable, powers CPU, GPU

#### BIOS Cross-Reference
Verified voltages in BIOS matched multimeter readings:
- Confirms PSU accuracy
- Validates motherboard voltage regulation
- Eliminates measurement errors

**Conclusion:** PSU in good working condition, safe for continued use

### Test 2: RAM (Random Access Memory)

**System Configuration:**
- **Total RAM:** 32GB (4 × 8GB DDR3)
- **Speed:** 1600MHz
- **Configuration:** Dual-channel (2 DIMMs per channel)

#### BIOS Verification Tests

![BIOS RAM Detection](images/image4.jpeg)
![RAM Configuration](images/image5.jpeg)

**Checks Performed:**
1. ✅ **Total capacity detected:** 32GB (all 4 sticks recognized)
2. ✅ **All DIMM slots populated:** 4 slots occupied
3. ✅ **Correct speed:** 1600MHz (DDR3-1600)
4. ✅ **System boots to BIOS:** Confirms RAM initialization successful

**Why These Checks Matter:**
- Undetected RAM = faulty module or slot
- Incorrect speed = performance degradation
- Boot failure = critical RAM failure
- Slot detection confirms physical installation

#### Windows Memory Diagnostic

**Tool:** Built-in Windows Memory Diagnostic  
**Test Duration:** ~20 minutes  
**Coverage:** Comprehensive memory patterns and algorithms

**Test Procedure:**
1. Ran Windows Memory Diagnostic from Administrative Tools
2. Selected "Restart now and check for problems"
3. System rebooted into diagnostic environment
4. Tests ran automatically (2 passes standard)

![Memory Diagnostic](images/image6.jpeg)

**Post-Test Verification:**
5. Opened Event Viewer
6. Navigated to Windows Logs → System
7. Filtered for MemoryDiagnostics-Results

**Result:** No errors detected - all memory tests passed

**What This Tests:**
- Bit retention (can each cell hold 0 and 1)
- Read/write operations
- Address decoding
- Memory timing
- Multi-bit patterns (catches subtle errors)

### Test 3: CPU (Central Processing Unit)

**CPU Specifications:**
- **Model:** (Specific model not visible in screenshots)
- **Base Clock:** 3600MHz (3.6GHz)
- **Operating Temperature:** 35°C (idle)

#### BIOS Checks

![CPU Frequency](images/image7.jpeg)
![CPU Temperature & Fan](images/image8.jpeg)

**Verified Parameters:**
1. ✅ **Clock Speed:** 3600MHz (correct base frequency)
2. ✅ **Temperature:** 35°C (excellent idle temp)
3. ✅ **CPU Fan:** Spinning, correct RPM displayed
4. ✅ **Voltage:** Within spec (verified in BIOS)

**Temperature Guidelines:**
- **Idle:** 30-40°C (optimal)
- **Load:** 60-80°C (acceptable)
- **Critical:** 90°C+ (thermal throttling occurs)

**Why Fan Speed Matters:**
- Insufficient cooling = thermal throttling
- Thermal throttling = reduced performance
- Sustained high temps = reduced CPU lifespan
- Fan failure = potential CPU damage

#### CPU Stress Test

**Tool:** CPU stress testing utility  
**Duration:** 3 minutes intensive load  
**Purpose:** Verify CPU stability under maximum load

**Test Parameters:**
- 100% CPU utilization across all cores
- Temperature monitoring
- Clock speed stability
- System stability (no crashes/freezes)

**Results:**
- No thermal throttling observed
- Temperature remained within safe limits
- No system instability
- CPU performed as expected

**What This Validates:**
- Thermal paste application quality
- Cooler mounting pressure
- CPU not defective
- Power delivery adequate
- No overheating issues

### Test 4: Storage (Hard Drive)

#### Boot Test
**Primary Validation:** System boots to Windows

**What This Proves:**
- Hard drive is readable
- Boot sector intact
- Operating system files accessible
- SATA connection functional
- Controller working properly

#### SMART Data Analysis (Recommended)
**Note:** While not shown in documentation, best practice includes:
- Checking SMART (Self-Monitoring, Analysis, and Reporting Technology) data
- Verifying reallocated sector count
- Checking power-on hours
- Reviewing read error rate

**Tools for SMART Analysis:**
- CrystalDiskInfo (Windows)
- smartctl (Linux)
- Vendor-specific utilities

## Testing Order Rationale

### Why This Sequence?

**1. PSU First**
- Without power, cannot test anything else
- Faulty PSU can damage other components
- Quick test (5 minutes)
- Eliminates most basic failure mode

**2. RAM Second**  
- Required for boot and BIOS access
- BIOS testing requires functional RAM
- Memory errors cause unpredictable behavior
- Test before CPU stress (RAM errors look like CPU issues)

**3. CPU Third**
- Requires PSU and RAM working
- Stress test validates cooling solution
- Temperature monitoring critical for safety
- Most expensive component - test carefully

**4. Storage Last**
- Requires all other components working
- Boot test validates entire system
- Can test with OS or boot media
- Least critical for basic functionality testing

## Test Results Summary

| Component | Test Method | Result | Notes |
|-----------|-------------|--------|-------|
| **PSU** | Multimeter voltage test | ✅ Pass | All rails within tolerance |
| **RAM** | BIOS detection + Memory Diagnostic | ✅ Pass | 32GB detected, no errors |
| **CPU** | BIOS verification + Stress test | ✅ Pass | Temps good, no throttling |
| **Storage** | Boot test | ✅ Pass | Windows boots successfully |

**Overall System Status:** All components validated and functioning correctly

## Documentation Best Practices

### Why Document Testing?

1. **Accountability:** Proof of due diligence
2. **Troubleshooting:** Baseline for future issues
3. **Warranty:** Evidence of proper handling
4. **Compliance:** Required for some certifications
5. **Knowledge Transfer:** Training reference

### What to Document

**For Each Component:**
- Test method used
- Tools/equipment used  
- Actual measurements
- Expected values
- Pass/fail determination
- Photos of test setup

**For Overall System:**
- Date of testing
- Technician name
- System configuration
- Any anomalies noted
- Final disposition

## Common Issues & Troubleshooting

### PSU Issues
**Symptom:** No fan spin during paperclip test  
**Possible Causes:**
- PSU power switch off
- Faulty PSU
- Improper jumper connection

**Symptom:** Voltage out of tolerance  
**Possible Causes:**
- Aging PSU capacitors
- Overloaded PSU
- Faulty voltage regulation

### RAM Issues  
**Symptom:** Less RAM detected than installed  
**Possible Causes:**
- Faulty RAM stick
- Bad DIMM slot
- Incompatible RAM mixed
- Improper seating

**Symptom:** Memory Diagnostic errors  
**Possible Causes:**
- Defective RAM
- Overclocking instability
- Voltage issues
- Heat issues

### CPU Issues
**Symptom:** High idle temperatures (50°C+)  
**Possible Causes:**
- Improper thermal paste application
- Cooler not properly mounted
- Inadequate cooler for CPU
- High ambient temperature

**Symptom:** System crashes during stress test  
**Possible Causes:**
- Overheating
- Insufficient power delivery
- Defective CPU (rare)
- RAM instability

## Tools & Equipment Reference

### Required Tools
- Anti-static mat
- Anti-static wrist strap
- Screwdriver set (Phillips, flathead)
- Digital multimeter
- Paperclip or jumper wire

### Recommended Software
- **Windows Memory Diagnostic** (built-in)
- **HWMonitor** - Temperature monitoring
- **CPU-Z** - CPU information
- **CrystalDiskInfo** - Hard drive health
- **Prime95** - CPU stress testing
- **MemTest86** - Advanced RAM testing

### Safety Equipment
- ESD-safe tools
- Grounding strap
- Anti-static bags for storage
- Cable organizers
- Compressed air (electronics-safe)

## Lessons Learned

1. **ESD Protection is Critical:** Even brief static discharge can damage components
2. **Test in Order:** PSU → RAM → CPU → Storage sequence prevents wasted effort
3. **Document Everything:** Photos and measurements invaluable for troubleshooting
4. **Cross-Reference Results:** BIOS vs. software tools validates findings
5. **Don't Rush:** Thorough testing prevents future failures

## Resources & References

- [PC Building Guides](https://www.tomshardware.com/reviews/build-your-own-pc,2601.html)
- [ESD Protection Standards](https://www.esda.org/)
- [ATX PSU Specifications](https://www.intel.com/content/www/us/en/design/products-and-solutions/processors-and-chipsets/desktop-processors/power-supply-design-guide.html)
- [RAM Testing Best Practices](https://www.memtest86.com/)
- [CPU Thermal Guidelines](https://www.intel.com/content/www/us/en/support/articles/000005597/processors.html)

---

[← Back to Main Portfolio](../README.md)
