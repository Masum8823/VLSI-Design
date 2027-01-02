# VLSI Lecture 2: MOS Technology

> **Course:** VLSI Design
> **Chapter:** Lecture 2 (MOS Technology)
> **Covers:** Microelectronics → MOS & MOSFET → NMOS/PMOS/CMOS → P-type & N-type → Construction → Sealing → Electrical Properties → CMOS Inverter

---

<a id="toc"></a>
## Table of Contents

1. [Microelectronics](#sec-1)
2. [MOS Technology and MOSFET](#sec-2)
3. [Types of MOSFETs: NMOS, PMOS, CMOS](#sec-3)
4. [Why MOS is Popular](#sec-4)
5. [Semiconductor Basics: P-Type vs N-Type](#sec-5)
   - [5.1 Formation of P-Type and N-Type](#sec-5-1)
   - [5.2 Comparison Table](#sec-5-2)
6. [Construction of MOS](#sec-6)
7. [Sealing of MOS Circuits](#sec-7)
   - [7.1 What is Sealing and Why It Matters](#sec-7-1)
   - [7.2 Types of Sealing / Packaging](#sec-7-2)
8. [Basic MOS Electrical Properties](#sec-8)
   - [8.1 Terminal Voltages and Current](#sec-8-1)
   - [8.2 Modes of Operation](#sec-8-2)
   - [8.3 MOS as a Switch](#sec-8-3)
9. [CMOS Inverter Circuit](#sec-9)
10. [Revision Sheet](#revision)
11. [Important Questions](#questions)

---

<a id="sec-1"></a>
## 1. Microelectronics

**Easy Definition:** Microelectronics is the field of electronics that works with **very tiny (miniaturized) components**.

**Explanation:** Instead of big separate parts, microelectronics puts extremely small components on a chip. The final goal is simple: circuits that are **faster, smaller and more efficient**.

**Key Points:**
- **Components:** Transistors, capacitors, resistors, diodes
- **Found in:** Phones, laptops, cars, smart devices
- **Goal:** Faster + smaller + efficient circuits

**Example:** The processor chip in your phone is a microelectronics product. Billions of tiny components work together inside it.

**Exam Tip:** Remember the 4 components: **T-C-R-D** (Transistor, Capacitor, Resistor, Diode).

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-2"></a>
## 2. MOS Technology and MOSFET

**Easy Definition:** **MOS = Metal-Oxide-Semiconductor.** It is the technology used to build **MOSFETs** (Metal-Oxide-Semiconductor Field Effect Transistors).

**Explanation:** A MOSFET has **3 terminals**. The **Gate** controls how much current flows between **Source** and **Drain**. The control is done by an **electric field**, and no direct contact is needed between the gate and the channel.

**Key Points:**
- **MOS** = **M**etal + **O**xide + **S**emiconductor (the 3 layers)
- Used to build **MOSFETs**
- **3 terminals:**

| Terminal | Short | Role |
|---|---|---|
| **Gate** | G | Control terminal; decides ON/OFF |
| **Source** | S | Current enters / carriers start from here |
| **Drain** | D | Current leaves / carriers collect here |

- **Gate controls the Source-Drain current** through an **electric field**

**Example:** Think of a **water tap**. The tap handle = Gate, water coming in = Source, water going out = Drain. A small turn of the handle controls the big water flow.

**Exam Tip:** Do not write "gate injects current". Correct line: **"Gate controls current using an electric field."**

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-3"></a>
## 3. Types of MOSFETs: NMOS, PMOS, CMOS

**Easy Definition:** MOSFETs are mainly of 3 types based on which charge carriers are used: **NMOS, PMOS and CMOS**.

**Key Points:**
- **NMOS:** uses **electrons**, **faster** switching
- **PMOS:** uses **holes**, **slower**
- **CMOS:** **combines NMOS and PMOS** for efficiency

**Difference Table:**

| Feature | NMOS | PMOS | CMOS |
|---|---|---|---|
| **Charge carrier** | Electrons | Holes | Both (NMOS + PMOS together) |
| **Speed** | Faster switching | Slower | Efficient combination |
| **Channel name** | N-Channel | P-Channel | N + P channels together |
| **Main idea** | Single type | Single type | Uses both types in one circuit |

**Example:** NMOS is like a fast runner, PMOS is like a slower runner. CMOS is a team where both work together so the overall result is efficient.

**Exam Tip:**
- **NMOS = electrons = faster**, **PMOS = holes = slower**. Examiners love this.
- Very common confusion: **N-type/P-type** (semiconductor material) vs **NMOS/PMOS** (transistor type). They are related but not the same thing.

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-4"></a>
## 4. Why MOS is Popular

**Easy Definition:** MOS technology is popular because it is **simple to make, uses less power, and packs many transistors in a small area.**

**Key Points:**
- **Simple fabrication** (easy to manufacture)
- **Low power consumption**
- **High density and integration** (many transistors in small space)
- **Widely used** in **CPUs and memory chips**

**Example:** A phone battery lasts longer when its chip is made with low-power MOS technology.

**Exam Tip:** For "Why MOS is popular", write **3 reasons: simple fabrication, low power, high density.** Add "used in CPUs and memory" as an application.

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-5"></a>
## 5. Semiconductor Basics: P-Type vs N-Type

<a id="sec-5-1"></a>
### 5.1 Formation of P-Type and N-Type

**Easy Definition:**
- **Intrinsic semiconductor:** pure semiconductor (example: **Silicon, Si**)
- **Extrinsic semiconductor:** semiconductor made by adding impurity (doping)

**Explanation:**
- **P-type formation:** Silicon is doped with a **trivalent** atom (example: **Aluminium, Al**). One covalent bond stays **incomplete**, creating a **hole**.
- **N-type formation:** Silicon is doped with a **pentavalent** atom (example: **Phosphorus, P**). Four bonds are complete, and one extra **free electron** is left.

**Key Points:**
- **Doping** = adding impurity to pure semiconductor
- P-type → **hole** created (incomplete covalent bond)
- N-type → **free electron** created

**Example:** Think of a seat arrangement. In P-type, there is an **empty seat** (hole). In N-type, there is **one extra person** (free electron) without a seat.

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-5-2"></a>
### 5.2 Comparison Table: P-Type vs N-Type

| Parameter | P-Type | N-Type |
|---|---|---|
| **Impurity doped** | Trivalent impurity | Pentavalent impurity |
| **Also known as** | **Acceptor** atom (because of an additional hole) | **Donor** atom (because of an additional electron) |
| **Doped group** | **Group III** elements: boron, gallium, indium, aluminium | **Group V** elements: arsenic, antimony, bismuth, phosphorus |
| **Majority carriers** | **Holes** | **Electrons** |
| **Minority carriers** | Electrons | Holes |
| **Conductivity due to** | Presence of holes | Presence of electrons |
| **Electron concentration** | Low | Very high compared to P-type |
| **Hole concentration** | High | Comparatively less than P-type |

**Key Points:**
- **P = Positive carriers (holes)**, **N = Negative carriers (electrons)**
- P-type atom = **Acceptor**, N-type atom = **Donor**
- Trivalent = **3** valence electrons (Group III), Pentavalent = **5** valence electrons (Group V)

**Exam Tip:**
- **Acceptor → P-type**, **Donor → N-type**. This is the most common mix-up.
- Memory trick: **"3 → P, 5 → N"** (Trivalent → P-type, Pentavalent → N-type).

[⬆ Back to Table of Contents](#toc)

---


<a id="sec-6"></a>
## 6. Construction of MOS

**Easy Definition:** A MOS transistor is built on a **bulk (substrate)** with **two doped regions (Source and Drain)**, and a **metal gate** separated from the silicon by a thin **gate oxide**.

**Explanation:** The structure has these parts:
- **Bulk / Substrate** (base silicon)
- **Source** and **Drain** regions (heavily doped, opposite type to the bulk)
- **Gate Oxide** (thin insulating layer)
- **Metal Gate** (on top of the oxide)
- **Metal contacts** (for Source and Drain connections)

**Difference Table: PMOS vs NMOS Construction**

| Part | **PMOS** | **NMOS** |
|---|---|---|
| **Bulk (substrate)** | **n-type** | **p-type** |
| **Source & Drain regions** | **p-type** | **n-type** |
| **Gate** | Metal gate over gate oxide | Metal gate over gate oxide |
| **Charge carriers** | Holes | Electrons |

**Key Points:**
- Source and Drain are made of the **opposite type** of the bulk
- **Gate oxide** electrically **insulates** the gate from the bulk
- **Metal contacts** connect Source, Gate and Drain to outside
- NMOS: **p-type bulk + n-type S/D**
- PMOS: **n-type bulk + p-type S/D**

**Example:** Think of a **sandwich**: Metal (top) → Oxide (middle) → Semiconductor (bottom). That is exactly **M-O-S**.

**Exam Tip:** In diagram questions, always label: **Source, Gate, Drain, Metal Contact, Metal Gate, Gate Oxide, Bulk**, and write the **n-type / p-type** regions clearly. Do not swap NMOS and PMOS bulk types.

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-7"></a>
## 7. Sealing of MOS Circuits

<a id="sec-7-1"></a>
### 7.1 What is Sealing and Why It Matters

**Easy Definition:** In microelectronics, **sealing** means **protecting the delicate silicon chip**. It is not only "closing" something like a bottle.

**Sealing protects the chip from:**
- **Moisture**
- **Dust**
- **Physical damage**
- **Contamination** (can change electrical properties)

**Why Sealing Matters:**
- **Prevent leakage currents**
- **Avoid corrosion** of metal interconnects
- **Ensure reliability** over time

**Example:** Like putting your phone in a protective case, but for a chip. The chip is only **micrometers wide**, so even **a speck of dust can destroy it**.

**Exam Tip:** Write the 4 enemies of the chip: **Moisture, Dust, Damage, Contamination**, and the 3 benefits: **no leakage, no corrosion, long reliability.**

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-7-2"></a>
### 7.2 Types of Sealing / Packaging

| Type | Features | Used In |
|---|---|---|
| **Plastic Packaging** | **Most common, cheap** | General electronics |
| **Ceramic Packaging** | **High-end**, **better heat resistance** | High-performance applications |
| **Hermetic Sealing** | **Completely airtight** | **Military or space** applications |

**Key Points:**
- Plastic = **cheapest + most common**
- Ceramic = **better heat resistance**
- Hermetic = **fully airtight**, for the toughest environments

**Exam Tip:** Match properly: **Plastic → cheap**, **Ceramic → heat resistant**, **Hermetic → airtight (military/space).**

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-8"></a>
## 8. Basic MOS Electrical Properties

<a id="sec-8-1"></a>
### 8.1 Terminal Voltages and Current

| Symbol | Meaning |
|---|---|
| **V<sub>GS</sub>** | Gate-Source Voltage |
| **V<sub>DS</sub>** | Drain-Source Voltage |
| **I<sub>D</sub>** | Drain Current |
| **V<sub>T</sub>** | Threshold Voltage (minimum V<sub>GS</sub> needed to turn the transistor ON) |

**Key Points:**
- **V<sub>GS</sub>** (gate voltage) controls the transistor
- **I<sub>D</sub>** depends on **V<sub>GS</sub>** and **V<sub>DS</sub>**
- On the output characteristic graph, **I<sub>D</sub> is plotted against V<sub>DS</sub>** for different V<sub>GS</sub> values
- As **V<sub>GS</sub> increases**, **I<sub>D</sub> increases**

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-8-2"></a>
### 8.2 Modes of Operation

**Easy Definition:** A MOSFET works in 3 modes: **Cutoff, Linear, Saturation.**

| Mode | Condition | What happens |
|---|---|---|
| **Cutoff** | V<sub>GS</sub> < V<sub>T</sub> | Transistor is **OFF**, no (almost zero) drain current |
| **Linear** | V<sub>GS</sub> > V<sub>T</sub> and V<sub>DS</sub> < V<sub>GS</sub> − V<sub>T</sub> | I<sub>D</sub> **increases** with V<sub>DS</sub> (acts like a resistor) |
| **Saturation** | V<sub>GS</sub> > V<sub>T</sub> and V<sub>DS</sub> ≥ V<sub>GS</sub> − V<sub>T</sub> | I<sub>D</sub> becomes **almost constant** (flat curve) |

**Key Points:**
- **Boundary line** between Linear and Saturation: **V<sub>DSsat</sub> = V<sub>GS</sub> − V<sub>T</sub>** (the dotted curve in the graph)
- **Linear region** = curve part (rising)
- **Saturation region** = flat part
- **Cutoff** = the bottom line (I<sub>D</sub> = 0)

**Example:** Think of a **water tap**:
- Cutoff = tap closed
- Linear = tap opened slightly, flow increases as pressure increases
- Saturation = pipe is full, more pressure does not increase flow

**Exam Tip:**
- Remember the key formula: **V<sub>DSsat</sub> = V<sub>GS</sub> − V<sub>T</sub>**
- Graph question: label **axes (I<sub>D</sub> vs V<sub>DS</sub>), the 3 regions, the dotted boundary and increasing V<sub>GS</sub> curves.**
- Condition ranges (V<sub>GS</sub> vs V<sub>T</sub>) are standard textbook rules. Match them with your teacher's notation.

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-8-3"></a>
### 8.3 MOS as a Switch

**Easy Definition:** In digital circuits, a MOS transistor works like an **ON/OFF switch** controlled by the **Gate** (G = 0 or G = 1).

| Transistor | G = 0 | G = 1 |
|---|---|---|
| **NMOS** | **OFF** | **ON** |
| **PMOS** | **ON** | **OFF** |

**Key Points:**
- **NMOS** turns ON with **logic 1** (high) at the gate
- **PMOS** turns ON with **logic 0** (low) at the gate
- They work **opposite** to each other, and this is the secret of CMOS

**Example:** NMOS is like a switch that turns on when you **press** it (1). PMOS is like a switch that turns on when you **release** it (0).

**Exam Tip:** **NMOS: 1 → ON. PMOS: 0 → ON.** Learn this table by heart. It is the base of CMOS logic.

[⬆ Back to Table of Contents](#toc)

---

<a id="sec-9"></a>
## 9. CMOS Inverter Circuit

**Easy Definition:** A **CMOS inverter** is a NOT gate made with **one PMOS and one NMOS** connected together. It gives the **opposite** of the input.

**Circuit Connections:**
- **PMOS** is connected to **V<sub>DD</sub>** (top, power supply)
- **NMOS** is connected to **GND / V<sub>SS</sub>** (bottom, ground)
- **Both gates** are connected together = **V<sub>IN</sub>** (input)
- **Drains** are connected together = **V<sub>OUT</sub>** (output)

**Working (Truth Table):**

| V<sub>IN</sub> | PMOS | NMOS | V<sub>OUT</sub> | Why |
|---|---|---|---|---|
| **0** (Low) | **ON** | OFF | **1** (High, V<sub>DD</sub>) | PMOS connects output to V<sub>DD</sub> |
| **1** (High) | OFF | **ON** | **0** (Low, GND) | NMOS connects output to GND |

**Key Points:**
- Output is **always the opposite** of the input (**NOT gate**)
- **Only one transistor is ON at a time**, so there is almost **no direct current from V<sub>DD</sub> to GND** in steady state
- This gives **low power consumption**
- This is why **CMOS = efficient** (combines the speed of NMOS with the low-power nature of the pair)

**Example:** Like a **see-saw**. When one side goes up (ON), the other goes down (OFF).

**Exam Tip:**
- Always draw the circuit with **PMOS at top (to V<sub>DD</sub>)** and **NMOS at bottom (to GND)**.
- Write the **truth table** with both input cases. It gives easy full marks.
- Key answer for "Why CMOS is low power": **one transistor is always OFF, so no direct path from V<sub>DD</sub> to GND (in steady state).**

[⬆ Back to Table of Contents](#toc)

---

<a id="revision"></a>
## 10. Revision Sheet

### Quick Summary

| Topic | Remember This |
|---|---|
| **MOS** | Metal-Oxide-Semiconductor |
| **MOSFET terminals** | Gate (G), Source (S), Drain (D) |
| **Gate role** | Controls S-D current by electric field |
| **NMOS** | Electrons, faster |
| **PMOS** | Holes, slower |
| **CMOS** | NMOS + PMOS together, efficient |
| **Why MOS popular** | Simple fabrication, low power, high density |
| **P-type** | Trivalent (Group III), acceptor, holes are majority |
| **N-type** | Pentavalent (Group V), donor, electrons are majority |
| **NMOS construction** | p-type bulk, n-type S/D |
| **PMOS construction** | n-type bulk, p-type S/D |
| **Sealing protects from** | Moisture, dust, damage, contamination |
| **Packaging types** | Plastic (cheap), Ceramic (heat resistant), Hermetic (airtight) |
| **Modes** | Cutoff, Linear, Saturation |
| **Saturation boundary** | V<sub>DSsat</sub> = V<sub>GS</sub> − V<sub>T</sub> |
| **NMOS switch** | G=1 ON, G=0 OFF |
| **PMOS switch** | G=0 ON, G=1 OFF |
| **CMOS inverter** | V<sub>IN</sub>=0 → V<sub>OUT</sub>=1; V<sub>IN</sub>=1 → V<sub>OUT</sub>=0 |

### Must-Remember Keywords

- **Microelectronics:** transistors, capacitors, resistors, diodes
- **MOSFET:** Gate, Source, Drain, electric field
- **Doping:** trivalent → P-type, pentavalent → N-type
- **Acceptor** (P-type) vs **Donor** (N-type)
- **Gate oxide**, **bulk**, **metal contact**
- **Leakage current, corrosion, reliability**
- **Threshold voltage (V<sub>T</sub>)**
- **V<sub>DD</sub>, GND/V<sub>SS</sub>, V<sub>IN</sub>, V<sub>OUT</sub>**

### Commonly Confused Concepts

| Confusion | Clear Answer |
|---|---|
| NMOS vs N-type | NMOS = transistor type; N-type = semiconductor doping type |
| Acceptor vs Donor | Acceptor → P-type; Donor → N-type |
| NMOS vs PMOS bulk | NMOS bulk = p-type; PMOS bulk = n-type |
| NMOS vs PMOS ON condition | NMOS ON at 1; PMOS ON at 0 |
| Plastic vs Ceramic vs Hermetic | Cheap / heat resistant / airtight |
| Linear vs Saturation | Linear: I<sub>D</sub> rises with V<sub>DS</sub>; Saturation: I<sub>D</sub> flat |

[⬆ Back to Table of Contents](#toc)

---


<a id="questions"></a>
## 11. Important Questions

### Short Questions

1. What is **microelectronics**? Name its main components.
2. What does **MOS** stand for?
3. Name the **3 terminals** of a MOSFET.
4. What is the role of the **Gate** in a MOSFET?
5. Write the difference between **NMOS and PMOS** in one line each.
6. What is **CMOS**?
7. What is **doping**? What are **acceptor and donor** atoms?
8. Name **3 reasons** why MOS technology is popular.
9. What is **sealing**? Why is it needed?
10. What are the **3 modes** of MOSFET operation?
11. Write the formula for **V<sub>DSsat</sub>**.

### Broad / Long Questions

1. Explain **MOS technology and the MOSFET**, including its terminals and working principle.
2. Compare **P-type and N-type semiconductors** in a table (at least 6 points).
3. Draw and explain the **construction of NMOS and PMOS**.
4. Explain the **types of sealing / packaging** with applications.
5. Explain the **I<sub>D</sub>–V<sub>DS</sub> characteristics** with Cutoff, Linear and Saturation regions.
6. Explain how NMOS and PMOS work as **switches** (G = 0 and G = 1).
7. Draw a **CMOS inverter** and explain its working with a truth table.
8. Why is **CMOS** considered **power efficient**?

### Short Comparison Practice

| Topic | Compare |
|---|---|
| NMOS vs PMOS | Carriers, speed, bulk type, ON condition |
| P-type vs N-type | Impurity, carriers, conductivity |
| Plastic vs Ceramic vs Hermetic | Cost, heat resistance, airtightness |
| Linear vs Saturation | Current behaviour, V<sub>DS</sub> condition |

[⬆ Back to Table of Contents](#toc)

---

<p align="center"><b>End of VLSI Lecture 2 (MOS Technology) Notes</b></p>