# Workstation System Profile & Binary Representation
> **Student:** Abhishek Mandal | **Roll No:** 2601010105 | **Course:** CSE103 Capstone (Q1 - CO1)

---

## Step 1: Hardware & Operating System Specifications

| Component | Specification |
|---|---|
| **CPU Model Name & Cores** | AMD Athlon Silver 3050U with Radeon Graphics (2 Logical Cores) |
| **Total RAM & Available RAM** | 16 GB DDR4 Total / ~8.4 GB Available |
| **Primary Storage Size & Type** | 512 GB NVMe SSD (Primary Drive C:) |
| **Operating System & Kernel** | MINGW64_NT-10.0-22631 DESKTOP-MDSN9F6 3.6.9-b4195d69.x86_64 2026-06-06 17:49 UTC x86_64 Msys |

---

## Step 2: Binary Number Representation

### 1. Decimal `75` to Binary (Repeated Division by 2)
* 5 \div 2 = 37$ remainder **1** (LSB)
* 7 \div 2 = 18$ remainder **1**
* 8 \div 2 = 9$ remainder **0**
*  \div 2 = 4$ remainder **1**
*  \div 2 = 2$ remainder **0**
*  \div 2 = 1$ remainder **0**
*  \div 2 = 0$ remainder **1** (MSB)

Reading the remainders from bottom to top (MSB to LSB):
980\mathbf{75_{10} = 1001011_2}980

---

### 2. Binary `110101` to Decimal (Positional Weight Method)
980(1 \times 2^5) + (1 \times 2^4) + (0 \times 2^3) + (1 \times 2^2) + (0 \times 2^1) + (1 \times 2^0)980
980= 32 + 16 + 0 + 4 + 0 + 1 = \mathbf{53_{10}}980

---

### 3. Why Computers Use Binary Internally
Computers use the binary number system internally because digital electronic circuits and transistors reliably operate in two distinct voltage states—ON () and OFF ()—minimizing signal noise and hardware complexity.
