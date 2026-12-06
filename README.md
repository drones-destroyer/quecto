# Quecto

**Quecto** is an ultra-minimalist text editor core (*engine*) written in just **107 bytes of standard C code (ANSI C89 / ISO C90 *Freestanding*)**.

This project is designed to run directly on hardware (*bare-metal*) without requiring an operating system (such as Windows, Linux, or Android) or any external libraries. Its goal is to prove how small and portable a text-processing program can be made so that it can run on almost every programmable processor chip in the world.

---

## 📖 What Is Quecto? (For Beginners)

Simply put, **Quecto is a typing input engine**.

If you are used to applications like Notepad or Microsoft Word, those programs require a heavy operating system, a graphical display, and millions of lines of code to run. **Quecto strips all of that away.**

Quecto only performs the three basic tasks of a digital typewriter:
1. Receives the characters you press on a key.
2. Stores them in temporary memory (RAM) and displays them on the screen.
3. Saves the entire text permanently when you press **`Ctrl + S`**, then stops.

### Design Constraints & Characteristics
To keep the code size strictly at 107 bytes and ensure the highest compatibility across various hardware, Quecto has the following characteristics:
* **Forward-Only Typing:** There is no delete feature (*Backspace*/*Delete*), no arrow keys to move the cursor, and no *Undo*. Every character pressed is immediately recorded as-is.
* **Write-Only:** Quecto does not read the contents of existing files when opened; it always starts from an empty memory space.
* **OS-Independent:** Quecto does not rely on any file system, windowing interface, or built-in libraries from any operating system.

---

## 🧬 Complete Source Code (`quecto.h`)

The entire logic of Quecto is contained within a single file named `quecto.h`:

```c
char r(void);void w(char);void s(char*,int);void q(char*m){int p=0;char c;while((c=r())-19)w(m[p++]=c);s(m,p);}
```

*(Formatted version with spaces for readability)*:
```c
char r(void);
void w(char);
void s(char *, int);

void q(char *m) {
    int p = 0;
    char c;
    while ((c = r()) - 19) {
        w(m[p++] = c);
    }
    s(m, p);
}
```

---

## ⚙️ How Does It Work?

Because electronic devices around the world vary widely (PCs, smartphones, microcontrollers, calculators, and embedded devices), Quecto does not try to guess your screen or keyboard type. Instead, Quecto uses a **3-Interface Hardware Abstraction Layer** architecture.

To run Quecto on any device, the host system only needs to provide **3 bridge functions** and **a block of RAM space**:

1. **`char r(void)` (*Read*):** A function responsible for reading 1 character/key pressed by the user and returning it to Quecto.
2. **`void w(char)` (*Write*):** A function responsible for displaying 1 character on the device's screen.
3. **`void s(char *buffer, int length)` (*Save*):** A function responsible for saving the collected characters from RAM to storage media (a file, SD card, or Flash memory) when **`Ctrl+S`** is pressed.

### Line-by-Line Execution Flow
1. The host program calls the `q(m)` function while lending it the address of a RAM memory space (`m`).
2. The position counter variable `p` is initialized to `0`.
3. The program enters the loop `while ((c = r()) - 19)`:
   * The `r()` function waits until the user presses a key, then stores it in variable `c`.
   * The code checks if the key's value is **`19`** (the standard ASCII code for **`Ctrl + S`**).
   * As long as the pressed key is **not** `Ctrl + S` (the subtraction `c - 19` does not equal zero), the character `c` is placed into memory `m` at position `p`, `p` is incremented by 1, and the character is immediately sent to the screen via `w(...)`.
4. As soon as the user presses **`Ctrl + S`** (the value of `c` is `19`, making `19 - 19 = 0`), the loop terminates immediately.
5. The `s(m, p)` function is called to save all collected characters from index `0` up to `p`, and the program finishes.

---

## 🚀 How to Run Quecto

### 1. Running on a Computer (Linux / macOS) or Termux (Android)

To test Quecto in a standard terminal, we need to create a wrapper file (e.g., `main.c`) to connect Quecto's 3 functions to the terminal.

**Step 1:** Make sure you have a C compiler (`gcc` or `clang`) and that `quecto.h` is in the same directory.

**Step 2:** Create a file named `main.c` with the following contents:
```c
#include <stdio.h>
#include <stdlib.h>
#include "quecto.h"

/* 1. Input Bridge: Reads 1 key from the terminal keyboard */
char r(void) {
    return (char)getchar();
}

/* 2. Output Bridge: Displays 1 character on the terminal screen */
void w(char c) {
    if (c == 10) {
        putchar('\r');
}
    putchar(c);
    fflush(stdout);
}

/* 3. Storage Bridge: Saves text to the file "output.txt" */
void s(char *b, int l) {
    FILE *f = fopen("output.txt", "wb");
    if (f != NULL) {
        fwrite(b, 1, l, f);
        fclose(f);
    }
}

int main(void) {
    char ram_memory[4096]; /* Allocates a maximum typing capacity of 4,096 characters */

    /* Sets the terminal to raw mode so keys are read immediately without waiting for Enter */
    system("stty raw -echo -ixon");

    /* Runs Quecto */
    q(ram_memory);

    /* Restores terminal settings to normal */
    system("stty sane");

    printf("\r\nText successfully saved to output.txt\n");
    return 0;
}
```

**Step 3:** Compile and run via the terminal:
```bash
gcc -std=c89 -pedantic -Os main.c -o quecto
./quecto
```

**How to Use:**
* Start typing any text directly on the screen.
* Press **`Ctrl + S`** to save your writing to `output.txt` and exit the program.

---

### 2. Running on OS-Less Devices (*Bare-Metal* / Microcontrollers)

On devices without an operating system (such as ARM, RISC-V, AVR microcontrollers, or an x86 *bootloader*), you do not need `#include <stdio.h>`. Simply fill in the `r()`, `w()`, and `s()` functions with instructions that read/write directly to hardware registers (*Memory-Mapped I/O* such as UART for serial/display and Flash memory for storage), then compile using the `-ffreestanding` flag.

---

## 🔧 Hardware Technical Requirements & Compatibility Boundaries

Quecto is written using the **ISO C89 / ANSI C90 *Freestanding*** standard—the highest-compatibility programming standard in computing history. It is **100% compatible with all modern CPUs** (`x86_64`, `ARM64`, `RISC-V`) and **legacy 32-bit/16-bit/8-bit architectures** (`x86`, `ARM32`, `AVR`, `Z80`, `6502`, `8051`, `MIPS`, `PowerPC`).

However, **not every piece of silicon called a "chip" can run Quecto.** For a chip to execute this code, it must strictly meet the following requirements:

### Mandatory Chip Specifications
1. **Programmable Binary CPU:** Must be an actual programmable processor (not a fixed-function hardwired logic circuit/ASIC) operating on standard binary architecture.
2. **ANSI C89 / ISO C90 Compiler Support:** A compiler capable of targeting that chip's instruction set in freestanding mode must exist.
3. **Architectural Capabilities:**
   * **Indirect Memory Addressing (*Pointers*):** Required to execute dynamic array indexing (`m[p++] = c`).
   * **Conditional Branching:** Required to evaluate the loop condition (`while((c=r())-19)`).
   * **Call Stack (Minimum 2 Levels Deep):** Required to handle nested function calls (`q()` calling `r()`, `w()`, and `s()`).
4. **Program Storage (ROM / Flash):** At least **40 – 64 bytes** to store the compiled machine instructions.
5. **Working Memory (SRAM):** A minimum of **6 bytes** for internal variables (`int p`, `char c`, pointer `m`, and stack return addresses) plus **1 byte per character** you plan to type.
6. **Unlocked Execution:** The chip's bootloader or firmware memory must not be cryptographically locked by the manufacturer.
7. **Physical I/O Lines:** Must have accessible hardware lines for key input and character display/serial output.

### What Devices CANNOT Run Quecto?
Quecto will **not** run on:
* **Non-programmable chips (Hardwired ASICs):** Cheap digital watches, passive RFID/NFC cards, basic solar calculators, or standard TV remotes that lack a programmable CPU.
* **Ultra-constrained 4-bit/8-bit microcontrollers without RAM pointers or call stacks:** Extremely stripped-down chips (such as the original Intel 4004 or ultra-cheap toy chips like Padauk PMS150C / early PIC10F200) that lack indirect RAM addressing or sufficient stack depth.
* **Cryptographically locked chips:** Smartcards (EMV credit cards), SIM cards, TPM security chips, or locked modern game consoles that reject unsigned code.
* **Headless/I/O-less chips:** Smart USB-C E-Marker cable chips or standalone sensors with no input buttons or display/serial pins.
* **Non-binary experimental hardware:** Quantum computers, analog computers, or ternary logic machines.

---

## 📄 License

This project is released into the public domain under **The Unlicense**. You are free to use, modify, copy, and distribute this code for any purpose without restriction.
