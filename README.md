# Assignment 06: LC-3 Assembler  
**Course**: CSci 450 – Computer Architecture  

## 📌 Overview
In this assignment, we implement the **LC-3 Assembler**, the highest level of abstraction for the LC-3 architecture.  
Unlike previous assignments where we simulated machine execution, here we are building a **translator** that takes LC-3 assembly source files (`.asm`) and produces binary object files (`.lc3`) that can be loaded and executed by the LC-3 simulator.  

This project uses a **two-pass assembler design**:
- **Pass 1**: Builds the symbol table and assigns addresses to labels.  
- **Pass 2**: Resolves symbols and generates final machine instructions.  

The assembler is written in **C** and follows an object-oriented style, where each `.c|.h` file defines a structure (like a class) with constructor/destructor and related methods.  

---

## 🎯 Objectives
- Understand the design and purpose of a **two-pass assembler**.  
- Implement a **symbol table** using open hashing for label management.  
- Implement a **tokenizer** for line-based parsing of assembly files.  
- Implement **opcode and operand extraction** for LC-3 instructions.  
- Translate LC-3 assembly into binary machine code that the LC-3 simulator can run.  
- Work with low-level string and array manipulation in plain C.  

---

## 📂 Project Structure
- **`symbol-table.[c|h]`**: Implements the open-hashing symbol table used in pass one.  
- **`tokenizer.[c|h]`**: Reads and tokenizes assembly source lines, handles comments and string literals.  
- **`opcode.[c|h]`**: Defines supported LC-3 opcodes and handles opcode extraction.  
- **`operand.[c|h]`**: Extracts and classifies operands (registers, immediates, strings, symbols).  
- **`operation-list.[c|h]`**: Maintains a linked list of operations for pass one results.  
- **`assembler.[c|h]`**: Core assembler implementation, including `pass_one()` and `pass_two()`.  
- **`lc3asm`**: The final assembler executable.  

---

## ⚙️ Key Tasks
1. **Symbol Table**
   - Implemented hashing (`st_hash`) and lookup (`st_lookup`).  
2. **Tokenizer**
   - Reads assembly source, splits into tokens, ignores comments.  
3. **Opcode**
   - Implemented `is_keyword()` to detect valid opcodes/pseudo-ops.  
4. **Operand**
   - Implemented type checks: registers, strings, hex/decimal literals.  
5. **Assembler**
   - `check_for_symbol()` – detect optional labels.  
   - `calculate_symbol_offset()` – resolve symbol addresses in pass two.  
6. **System Tests**
   - End-to-end translation of `.asm` to `.lc3`, verifying correctness.  

---

## ▶️ Running the Assembler
Build and run inside the DevContainer or local environment:

```bash
# Build
make

# Assemble a program (example: halt.asm)
./lc3asm -v -o halt.lc3 progs/halt.asm
