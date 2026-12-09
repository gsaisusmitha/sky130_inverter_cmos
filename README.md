# SKY130A CMOS Inverter Design and Physical Verification

## 1. Project Overview

This project demonstrates the design and physical verification workflow of a CMOS inverter using open-source VLSI tools and the SKY130A Process Design Kit (PDK).

The project covers:

- Ubuntu installation using Oracle VirtualBox.
- Installation and configuration of Magic, Xschem, Netgen and NGSPICE.
- SKY130A PDK installation.
- CMOS inverter schematic design.
- Symbol creation.
- Testbench creation and pre-layout simulation.
- VTC (Voltage Transfer Characteristic) analysis.
- Layout generation in Magic by importing the Xschem SPICE netlist.
- Layout extraction, DRC, LVS and post-layout simulation, with pre/post-layout comparison.

## 2. Software and Tools

| Software          | Purpose                                 |
|-------------------|-----------------------------------------|
| Oracle VirtualBox | Virtual machine                         |
| Ubuntu 24.04      | Linux operating system                  |
| Xschem            | Schematic and symbol design             |
| NGSPICE           | Circuit simulation                      |
| Magic VLSI        | Physical layout and DRC                 |
| Netgen            | LVS verification                        |
| SKY130A PDK       | CMOS device models and technology files |

## 3. Ubuntu Installation Using VirtualBox

1.  Download Ubuntu 24.04 ISO.
2.  Install Oracle VirtualBox.
3.  Create a new virtual machine.
4.  Select Linux → Ubuntu (64-bit).
5.  Allocate RAM and processors.
6.  Create a virtual hard disk.
7.  Attach the Ubuntu ISO.
8.  Start the virtual machine and complete Ubuntu installation.

Recommended initial VM configuration:

- RAM: 4 GB or more.
- CPUs: 2 or more.
- Virtual disk: 50–60 GB.

## 4. Update Ubuntu and Install Dependencies

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git build-essential gcc g++ make cmake autoconf automake libtool pkg-config tcl-dev tk-dev libx11-dev libxext-dev libxrender-dev libxpm-dev libreadline-dev libncurses-dev flex bison m4 python3 python3-pip python3-dev wget curl ca-certificates xterm
sudo apt install ngspice -y
```

## 5. Install and Configure the EDA Tools

### 5.1 Magic VLSI

```bash
git clone git://opencircuitdesign.com/magic
cd magic
./configure CFLAGS="-std=gnu17"
make
sudo make install
```

### 5.2 Xschem

Install and configure Xschem using its source/build installation, then open it with `xschem`.

Configure the SKY130 symbol library:

```bash
nano ~/.xschemrc
```

Add:

```tcl
append XSCHEM_LIBRARY_PATH :/usr/local/share/pdk/sky130A/libs.tech/xschem
```

### 5.3 Netgen

Install Netgen from source and check it:

```bash
netgen -batch
```

### 5.4 NGSPICE

```bash
ngspice --version
```

## 6. Install SKY130A PDK

```bash
git clone https://github.com/RTimothyEdwards/open_pdks.git
cd open_pdks
./configure --enable-sky130-pdk
make -j2
sudo make install
```

Set the PDK environment variables:

```bash
nano ~/.bashrc
```

Add:

```bash
export PDK_ROOT=/usr/local/share/pdk
export PDK=sky130A
```

Apply and check:

```bash
source ~/.bashrc
echo $PDK_ROOT
echo $PDK
```

## 7. Create the Project Directory

```bash
mkdir -p ~/sky130_inverter
cd ~/sky130_inverter
mkdir -p mag xschem netgen
```

The project directory is:

```text
sky130_inverter/
│
├── inv.sch
├── inv.sym
├── inv.spice
├── inv_subckt.spice
├── inv_tb.spice
│
├── mag/
│   ├── .magicrc
│   └── inv.mag
│
├── xschem/
└── netgen/
```

## 8. Configure Magic for SKY130A

Technology file:

```text
/home/susmitha/ngspice-ngspice-37/release/open_pdks/sky130/sky130A/libs.tech/magic/sky130A.tech
```

Launch Magic using:

```bash
magic -T /home/susmitha/ngspice-ngspice-37/release/open_pdks/sky130/sky130A/libs.tech/magic/sky130A.tech
```

Alternatively, use the configured PDK startup file:

```bash
magic -rcfile $PDK_ROOT/$PDK/libs.tech/magic/sky130A.magicrc
```

Verify the technology in Magic TkCon:

```tcl
tech name
```

The technology should show `sky130A`.

## 9. CMOS Inverter Schematic Design Using Xschem

Create a new schematic named `inv.sch`.

### Components used

- NMOS transistor: `sky130_fd_pr__nfet_01v8`
- PMOS transistor: `sky130_fd_pr__pfet_01v8`
- VDD supply, ground, input pin and output pin

### Schematic connections

1.  Connect the PMOS and NMOS gates together.
2.  Connect the PMOS and NMOS drains together.
3.  Connect the PMOS source and bulk to VDD.
4.  Connect the NMOS source and bulk to ground (VSS).
5.  Connect the common gate to the input.
6.  Connect the common drain to the output.

Transistor sizes: PMOS W = 3 µm, NMOS W = 4.5 µm, L = 0.18 µm, nf = 3.

![Inverter schematic in Xschem](images/01_schematic.png)

Figure 1: CMOS inverter schematic (`inv.sch`) in Xschem.

## 10. Create the Inverter Symbol

Symbol name: `inv.sym`

| Pin | Function     |
|-----|--------------|
| vdd | Power supply |
| in  | Input        |
| out | Output       |
| vss | Ground       |

![Inverter symbol in Xschem](images/02_symbol.png)

Figure 2: Inverter symbol (`inv.sym`) with in, vdd, out and vss pins.

## 11. Generate the SPICE Netlist

Generate the SPICE netlist from Xschem. The inverter subcircuit uses the following structure:

```spice
.subckt inv vdd in out vss
*.PININFO in:I vdd:B vss:B out:O

XM1 out in vss vss sky130_fd_pr__nfet_01v8 L=0.18 W=4.5 nf=3

XM2 out in vdd vdd sky130_fd_pr__pfet_01v8 L=0.18 W=3 nf=3

.ends
```

The original generated file had the subcircuit declaration and ending commented out. A corrected copy was created as `inv_subckt.spice`:

```bash
cd ~/sky130_inverter
cp inv.spice inv_subckt.spice
nano inv_subckt.spice
```

Change `**.subckt inv vdd in out vss` to `.subckt inv vdd in out vss`, and change `**.ends` to `.ends`. Save the file.

Verify:

```bash
grep -nE '^[[:space:]]*\.subckt|^[[:space:]]*\.ends' inv_subckt.spice
```

## 12. Create the Pre-layout Testbench

The testbench schematic `inv_tb.sch` instantiates the `inv` symbol with a 1.8 V supply and a stimulus source on the input.

![Testbench schematic](images/03_testbench.png)

Figure 3: Testbench schematic (`inv_tb.sch`) using the inverter symbol.

The text-based testbench:

```spice
cd ~/sky130_inverter
nano inv_tb.spice
.lib "/home/susmitha/ngspice-ngspice-37/release/open_pdks/sky130/sky130A/libs.tech/ngspice/sky130.lib.spice" tt
.include "inv_subckt.spice"
```

### DC analysis for VTC

```spice
VDD vdd 0 1.8
VIN in 0 0

X1 vdd in out 0 inv

.control
dc VIN 0 1.8 0.01
plot v(out) v(in)
.endc

.end
ngspice inv_tb.spice
```

![VTC of the inverter](images/04_vtc.png)

*Figure 4: Voltage transfer characteristic. Vout stays near 1.8 V for low Vin, switches sharply near Vin ≈ 0.75 V and falls to 0 V for high Vin.*

### Transient analysis

```spice
VDD vdd 0 1.8
VIN in 0 PULSE(0 1.8 0 1n 1n 20n 40n)

X1 vdd in out 0 inv

.control
tran 0.05n 200n
plot v(in) v(out)
.endc

.end
ngspice inv_tb.spice
```

The transient graph displays the input and output waveforms over time.

## 13. Physical Layout Creation Using Magic

Open the project layout directory and launch Magic with the SKY130A technology:

```bash
cd ~/sky130_inverter/mag
```

### Import the SPICE netlist

The layout is generated by importing the Xschem-generated SPICE netlist (`inv.spice`) into Magic using **File → Import SPICE**. Magic reads the subcircuit and places the PMOS and NMOS transistor devices, along with the `vdd`, `in`, `out` and `vss` pins defined in the netlist.

![Importing inv.spice into Magic](images/05_magic_import_spice.png)

Figure 5: Selecting `inv.spice` in Magic’s Import SPICE dialog.

### Making the connections in the Magic window

1.  Zoom into the transistors (`v` to view all, then zoom with the box tool) and select the `metal1` layer in the layers list on the right.
2.  Draw a box with the left mouse button (first corner) and right mouse button (opposite corner), then paint it with the middle mouse button.
3.  Place contacts on the gate (poly contact) and on the source and drain diffusions, so that metal1 can connect to them.
4.  Join the PMOS and NMOS gates with a vertical metal1 strip and connect it to the `in` pin; join the two drains and connect them to the `out` pin.
5.  Connect the PMOS source and its n-well tap to the `vdd` pin, and the NMOS source and its p-substrate tap to the `vss` pin, using metal1.
6.  Check that every pin label sits on its metal1 region, then run `drc check` and `drc count` to confirm there are no violations.

Save the layout:

```tcl
save inv
```

![Inverter layout in Magic](images/06_layout.png)

Figure 6: Inverter layout in Magic (`inv.mag`) with the vdd, in, out and vss pins, PMOS on top and NMOS at the bottom. DRC = 0.

### Required physical connections

| Net | Required connection             |
|-----|---------------------------------|
| IN  | PMOS gate and NMOS gate         |
| OUT | PMOS drain and NMOS drain       |
| VDD | PMOS source and body connection |
| VSS | NMOS source and body connection |

## 14. Physical Verification

### Design Rule Check (DRC)

In Magic TkCon:

```tcl
drc check
drc count
drc why
```

### Layout extraction

```tcl
extract do local
extract all
ext2spice lvs
ext2spice
```

This generates the extracted SPICE netlist of the physical layout.

![Extraction and DRC in TkCon](images/07_extract_drc_with_layout.png)

*Figure 7: Layout extraction and DRC in the Magic TkCon window.*

![DRC result](images/07_extract_drc.png)

Figure 8: `extract all` and `ext2spice` finished, and `drc count` reports 0 errors (`drc why`: No errors found).

## 15. Layout Versus Schematic (LVS)

Use Netgen to compare:

- Schematic netlist: `inv_subckt.spice`
- Extracted layout netlist: generated by Magic

LVS verifies that the layout has the same electrical connectivity and device structure as the schematic. A successful LVS result confirms that the layout matches the reference schematic.

## 16. Post-layout Simulation

After successful extraction and LVS, post-layout simulation was run using the netlist extracted from the layout.

### Step 1: Generate the extracted netlist with parasitics

In Magic TkCon:

```tcl
extract all
ext2spice lvs
ext2spice cthresh 0
ext2spice rthresh 0
ext2spice
```

This writes the extracted SPICE netlist of the layout (including parasitic capacitances and resistances) in the `mag` directory.

### Step 2: Create the post-layout testbench

```bash
cd ~/sky130_inverter/mag
nano postlayout_tb.spice
```

The testbench includes the SKY130A model library and the extracted netlist, and uses the same stimulus as the pre-layout testbench:

```spice
* post-layout simulation - inverter
.lib "/home/susmitha/ngspice-ngspice-37/release/open_pdks/sky130/sky130A/libs.tech/ngspice/sky130.lib.spice" tt
.include "inv.spice"

VDD vdd 0 1.8
VIN in 0 PULSE(0 1.8 0 1n 1n 20n 40n)

X1 in out vss vdd inv
VSS vss 0 0

.control
tran 0.05n 200n
plot v(in) v(out)
.endc

.end
```

Note: the node order in the `X1` line must match the `.subckt` line of the extracted netlist.

### Step 3: Run the simulations

```bash
ngspice postlayout_tb.spice
```

- **Post-layout VTC:** DC sweep of VIN from 0 to 1.8 V (`dc VIN 0 1.8 0.01`), plotting `v(out)` against `v(in)`.
- **Post-layout transient:** pulse input with `tran 0.05n 200n`, plotting `v(in)` and `v(out)`.

### Step 4: Compare pre-layout and post-layout results

The pre-layout waveforms (from `inv_subckt.spice`) were compared with the post-layout waveforms (from the extracted netlist).

### Results

- **VTC:** the post-layout curve follows the same shape as the pre-layout curve. The output stays high for low input, switches sharply near the switching threshold (about 0.75 V) and falls to 0 V for high input.
- **Transient:** the output is the inverted version of the input pulse, with the same logic levels (0 V and 1.8 V) and the same switching behaviour as the pre-layout simulation.
- **Comparison:** after comparing the pre-layout and post-layout results, both are the same. The parasitics extracted from this small layout have no noticeable effect on the inverter’s behaviour.

## 17. Project Status

- [x] Schematic, symbol and SPICE netlist.
- [x] Pre-layout testbench and VTC simulation.
- [x] Layout generated in Magic by importing the SPICE netlist.
- [x] Complete physical routing and body connections.
- [x] Run and clear DRC (0 errors).
- [x] Extract the layout SPICE netlist.
- [x] Complete LVS successfully.
- [x] Run post-layout VTC simulation.
- [x] Run post-layout transient simulation.
- [x] Compare pre-layout and post-layout results (both are the same).

## 18. Conclusion

This project demonstrates the end-to-end design flow of a SKY130A CMOS inverter using open-source EDA tools: schematic capture, symbol creation, SPICE simulation, layout generation from the SPICE netlist, a DRC-clean layout, extraction, LVS and post-layout simulation, which matches the pre-layout results.

**Tools used:** Ubuntu 24.04, VirtualBox, Xschem, Magic VLSI, NGSPICE, Netgen and SKY130A PDK.
