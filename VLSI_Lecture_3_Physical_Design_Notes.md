# VLSI Lecture 3: Physical Design Flow

> **Course:** VLSI Design (CSE 4241)
> **Chapter:** Lecture 3 (Physical Design Flow)
> **Covers:** Physical Design Cycle → Circuit Partitioning → Floorplanning → Slicing Trees & Polish Expression → Floorplan vs Placement → Routing (Global & Detailed) → Routing Models

---

<a id="toc"></a>
## Table of Contents

1. [Physical Design](#sec-1)
   - [1.1 What is Physical Design?](#sec-1-1)
   - [1.2 Physical Design Cycle (Flow)](#sec-1-2)
2. [Circuit Partitioning](#sec-2)
   - [2.1 What is Partitioning?](#sec-2-1)
   - [2.2 Objective and Cut Size](#sec-2-2)
   - [2.3 Output of Partitioning: Hard and Soft Blocks](#sec-2-3)
   - [2.4 Problem Formulation](#sec-2-4)
   - [2.5 Partitioning Algorithms](#sec-2-5)
3. [Floorplanning](#sec-3)
   - [3.1 What is Floorplanning?](#sec-3-1)
   - [3.2 Objectives and Inputs](#sec-3-2)
   - [3.3 Floorplan Specification](#sec-3-3)
   - [3.4 Slicing Structure and Slicing Tree](#sec-3-4)
   - [3.5 Skewed Slicing Tree](#sec-3-5)
   - [3.6 Polish Expression](#sec-3-6)
   - [3.7 Non-Slicing Floorplan (Wheel)](#sec-3-7)
   - [3.8 Hierarchical Floorplan](#sec-3-8)
   - [3.9 Slicing vs Non-Slicing (Table)](#sec-3-9)
4. [Floorplanning vs Placement](#sec-4)
5. [Routing](#sec-5)
   - [5.1 What is Routing?](#sec-5-1)
   - [5.2 Types of Routing](#sec-5-2)
   - [5.3 Global vs Detailed Routing (Table)](#sec-5-3)
6. [Routing Models](#sec-6)
   - [6.1 Grid-Based vs Gridless Model](#sec-6-1)
   - [6.2 Multi-Layer Routing Models](#sec-6-2)
   - [6.3 Routing Layer Models Summary](#sec-6-3)
7. [Revision Sheet](#revision)
8. [Important Questions](#questions)

---

<a id="sec-1"></a>
## 1. Physical Design

<a id="sec-1-1"></a>
### 1.1 What is Physical Design?

**Easy Definition:** Physical design **converts a circuit description into a geometric description** (a layout) that can be used to **manufacture a chip**.

**Explanation:** After circuit design is finished, we only have gates and connections on paper. Physical design decides **where each part sits on the chip and how wires connect them**. The final geometric layout goes to **fabrication**. It also helps in **cost effectiveness**.

**Key Points:**
- Input: **Circuit design**
- Output: **Geometric layout** → goes to **Fabrication**
- The geometric description is used to **manufacture the chip**
- Good physical design = **lower cost**

**Example:** Think of building a house. The circuit design is the *list of rooms and how they connect*. Physical design is the **actual blueprint**: exact room positions, sizes, and where the wires and pipes go.

**Exam Tip:** Write the one-line answer: **"Physical design converts a circuit description into a geometric description for chip manufacturing."**

[⬆ Back to Table of Contents](#toc)

---


<a id="sec-1-2"></a>
### 1.2 Physical Design Cycle (Flow)

**Easy Definition:** The physical design cycle is the **step-by-step process** from circuit design to a manufacturable layout.

**Flow:**

```
Circuit Design
      ↓
1. Logic Partitioning
      ↓
2. Floorplanning, Placement & Pin Assignment
      ↓
3. Routing (Global + Detailed)
      ↓
4. Compaction
      ↓
5. Extraction & Verification
      ↓
Fabrication
```

| Step | What it does |
|---|---|
| **1. Partitioning** | Breaks a big circuit into smaller parts (cuts the circuit) |
| **2. Floorplanning & Placement** | Decides where blocks/cells are placed on the chip |
| **3. Routing** | Draws the metal wires to connect the pins |
| **4. Compaction** | Squeezes the layout to reduce area |
| **5. Extraction & Verification** | Extracts circuit details from the layout and checks it is correct |

**Key Points:**
- **5 steps** in total
- Order is fixed: **Partition → Floorplan/Placement → Route → Compact → Verify**
- Pin assignment is done together with floorplanning and placement

**Exam Tip:** Memorize the 5 steps in order. Short form: **P-F-R-C-E** (Partitioning, Floorplanning, Routing, Compaction, Extraction). This is the **most important question** from this chapter.

[⬆ Back to Table of Contents](#toc)

---


<a id="sec-2"></a>
## 2. Circuit Partitioning

<a id="sec-2-1"></a>
### 2.1 What is Partitioning?

**Easy Definition:** Partitioning means **breaking a complex system into smaller subsystems (modules)**.

**Explanation:** A full chip is too big to design in one go. So we split it into smaller modules. Each module can be designed **independently**. The splitting is repeated **hierarchically** until each part has a **manageable size**.

**Key Points:**
- Decomposition of a complex system into **smaller subsystems**
- Each subsystem is designed **independently**
- The scheme must **minimize interconnections** between subsystems
- Done **hierarchically** until each part is of manageable size
- Output: **Module 1, Module 2, ... Module n + Interface information**

**Example:** Like dividing a big group assignment among team members. Each person works on their own part, but the **number of times they must talk to each other** should be small.

**Exam Tip:** The three main keywords: **independent design, minimum interconnection, hierarchical.**

[⬆ Back to Table of Contents](#toc)

---
