## 🔢 BCD to HEX Number Conversion

---

## 📌 Project Description

This program is written in **X86/64 Assembly Language** for Linux systems.
It accepts a **BCD (Binary Coded Decimal) number** from the user and converts it into its **equivalent hexadecimal (HEX) representation**.

The program demonstrates:

* User input handling using Linux system calls
* ASCII to decimal conversion
* Decimal to hexadecimal conversion
* Low-level arithmetic operations in Assembly Language

---

## ⚙️ Technologies Used

* **Language:** X86/64 Assembly (NASM)
* **Platform:** Linux (Ubuntu/Kali/WSL)
* **Assembler:** NASM
* **Linker:** LD
* **System Calls:** Linux syscall interface

---

## 🧠 Program Logic

### 1️⃣ Input Phase

* Displays message asking user to enter a BCD number.
* Accepts digits as ASCII characters.

### 2️⃣ ASCII → Decimal Conversion

Each input digit:

* Converted from ASCII to numeric value.
* Multiplied by 10 and accumulated to form decimal number.

Example:

```
Input : 1234
Output Decimal Value : 1234
```

---

### 3️⃣ Decimal → HEX Conversion

* Decimal value is repeatedly divided by **16**.
* Remainders are converted into HEX digits.
* Digits stored from right to left.

Example:

```
Decimal : 1234
HEX     : 04D2
```

---

### 4️⃣ Output Phase

* Displays equivalent hexadecimal number on screen.

---

## 🧩 Key Concepts Used

✅ Registers manipulation (RAX, RBX, RCX, RDX)
✅ Loops and conditional jumps
✅ Linux system calls (`read`, `write`, `exit`)
✅ ASCII encoding
✅ Number base conversion
✅ Macros in Assembly

---

## 📂 Program Structure

| Section       | Purpose                 |
| ------------- | ----------------------- |
| `.data`       | Messages and constants  |
| `.bss`        | Input & output buffers  |
| `.text`       | Program execution logic |
| `scall macro` | Simplifies system calls |

---

## ▶️ How to Compile & Run

### Step 1: Assemble

```bash
nasm -f elf64 bcd_hex.asm
```

### Step 2: Link

```bash
ld -o bcd_hex bcd_hex.o
```

### Step 3: Run

```bash
./bcd_hex
```

---

## 💻 Sample Execution

```
Enter 4 digit BCD number: 1234
Equivalent HEX number: 04D2
```

---

## 🎯 Learning Outcomes

After completing this program, you will understand:

* Assembly language programming fundamentals
* Number system conversions
* Low-level input/output operations
* Use of loops and arithmetic instructions
* Linux syscall mechanism

---

## 🚀 Features

✨ Simple and efficient logic
✨ Uses macro for system calls
✨ Beginner-friendly Assembly implementation
✨ Demonstrates real CPU-level operations

---

## 📖 Conclusion

This project successfully converts a BCD number into its hexadecimal equivalent using **X86/64 Assembly Language**. It provides practical exposure to low-level programming concepts and enhances understanding of processor operations and number system conversions.
