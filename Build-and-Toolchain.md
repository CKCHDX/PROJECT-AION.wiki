This **Build & Toolchain** page outlines prerequisites, environment setup, and build instructions for AION.

---

## 1. Prerequisites

* **Host OS**: Linux or macOS (Ubuntu 20.04+, Debian 11+, or macOS Catalina+)
* **Build Tools**:

  * **GNU Make** (v4.3+)
  * **NASM** (v2.15+)
  * **GCC cross-compiler** targeting `i686-elf` (e.g., `gcc-10-i686-elf`)
  * **QEMU** (v5.0+ for emulation)
* **Optional**:

  * **GDB** for debugging in QEMU
  * **xxd**, **hexdump** for inspecting binaries

---

## 2. Setting Up the Environment

1. **Install Dependencies on Ubuntu**

   ```bash
   sudo apt update
   sudo apt install build-essential nasm gcc-10-i686-elf qemu-system-x86 gdb xxd
   ```

2. **macOS via Homebrew**

   ```bash
   brew install nasm x86_64-elf-gcc qemu gdb
   ```

3. **Clone the Repository**

   ```bash
   git clone https://github.com/your-org/AION.git
   cd AION
   ```

---

## 3. Build Instructions

* **Full Build**

  ```bash
  make all
  ```

* **Clean Build**

  ```bash
  make clean && make all
  ```

* **Individual Targets**

  ```bash
  make boot        # builds bootloader
  make kernel      # builds kernel binary
  make qemu        # launches with QEMU
  ```

---

## 4. Running AION

* **In QEMU**

  ```bash
  make qemu
  ```

  Launches QEMU with a 16MB RAM stick and VGA output to the terminal.

* **On Real Hardware**

  1. Write `aion.iso` to USB using `dd`:

     ```bash
     dd if=build/aion.iso of=/dev/sdX bs=4M status=progress
     ```
  2. Boot from USB and watch the VGA text panel.

---

## 5. Debugging Tips

* **QEMU GDB Stub**

  ```bash
  qemu-system-i386 -cdrom build/aion.iso -S -s
  ```

  Then in another terminal:

  ```bash
  i686-elf-gdb build/kernel.bin
  (gdb) target remote :1234
  ```

* **Inspecting Binaries**

  ```bash
  xxd build/boot.o | head
  readelf -h build/kernel.bin
  ```
