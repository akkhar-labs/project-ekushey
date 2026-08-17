# Project Ekushey: The Bengali Computer Revolution

**Project Ekushey** is a complete Bengali computing stack. Not a translation layer. Not a keyboard wrapper. Not a Bengali font on top of an English system. A sovereign computing architecture, from processor instruction set to assembler to simulator to SDK, built from first principles in Bengali, for Bengali speakers. This is the foundation of a computer that speaks your mother tongue.

---

## Why Bengali Computing?

Computing has an English monopoly. Every layer of the modern computer, the instruction mnemonics, the assembly syntax, the number systems, the programming languages, the kernels, the file systems, assumes English. If you want to talk to a computer, you must first learn English.

This locks out billions of people. Bangladesh alone has over 200 million Bengali speakers. Most of them cannot program not because they lack intelligence, but because the computer does not speak their language.

Project Ekushey exists to change that.

Not by patching English systems with Bengali translations. But by building a complete, sovereign Bengali computing stack from the ground up. A computer where a Bengali speaker can write a program, assemble it, run it, and understand the output without a single English word.

---

## The Full Stack

The vision spans every layer of computing, from silicon to operating system:

| Layer | Project | What It Does |
|-------|---------|--------------|
| **ISA** | **Nirdeshika-16** | A 16-bit RISC processor designed entirely in Bengali. 16 instructions, 16 registers, 64KB memory. Bengali mnemonics, Bengali registers, Bengali numbers. |
| **Assembler** | **Boyon** | Turns Bengali assembly code into machine code the processor can execute. Write `.বয়ন` files, get `.ব` binaries. |
| **Simulator** | **Shimu** | A virtual CPU that loads and executes Nirdeshika-16 binaries. Full fetch-decode-execute loop, register dumps, Bengali output. |
| **Toolchain** | **Nirdeshika-SDK** | One-command pipeline: write → assemble → simulate → see results. Auto-installs dependencies. Single `nirdeshika --compute` command. |
| **Number System** | **Akkhar-Hex** | A sovereign hexadecimal system using Bengali digits (`০` to `৯`) and Bengali consonants (`ক` to `চ` for 10 to 15). No Latin letters. |
| **Encoding** | **Akkhar-Lipi 7/8** | Custom character encodings designed for Bengali text. Planned for full implementation. |
| **Language** | **Kotha** | A future high-level Bengali programming language. Write code in Bengali sentences. |
| **Kernel** | **BAPS** | A future Bengali operating system kernel. |
| **OS** | **Matrika OS** | A future complete operating system in Bengali. |
| **File System** | **AKFS** | A future Bengali-designed file system (Akkhar File System). |

**Bottom to top:** Nirdeshika-16 at the silicon level. Boyon and Shimu at the tooling level. Nirdeshika-SDK at the developer experience level. And above that, Kotha, BAPS, Matrika OS, and AKFS: the application, kernel, operating system, and storage layers. All in Bengali. All sovereign.

---

## What's Already Built

These four projects are complete, functional, and ready to use today:

### [Nirdeshika-16](https://github.com/Akkhar-Labs/Nirdeshika-16)
A 16-bit RISC processor specification with Bengali instruction mnemonics, Bengali register names, and the Akkhar-Hex number system. The complete ISA specification: 16 instructions, 16 registers, fixed 16-bit encoding.

### [Boyon](https://github.com/Akkhar-Labs/Boyon)
The Bengali assembler. Takes `.বয়ন` (Boyon) source files and produces `.ব` (Bengali) binary files. Supports labels, comments, arithmetic, jumps, and I/O. Written in pure C.

### [Shimu](https://github.com/Akkhar-Labs/Shimu)
The reference simulator. A virtual CPU that executes Nirdeshika-16 binaries. Full fetch-decode-execute cycle, 64KB virtual memory, 16 registers, status flags, and Bengali output with Akkhar-Hex notation. All output in Bengali.

### [Nirdeshika-SDK](https://github.com/Akkhar-Labs/nirdeshika-sdk)
The unified toolchain. One command, `nirdeshika --compute`, assembles your Boyon source, runs it through Shimu, and opens the Bengali simulation results. Available via APT repository, `.deb` package, or source build.

---

## What's Next

These projects are on the roadmap:

| Project | Status |
|---------|--------|
| **Nirdeshika-16-EE** | An extended edition of the 16-bit ISA with more instructions and features |
| **Nirdeshika-32/64** | 32-bit and 64-bit processor architectures, still entirely in Bengali |
| **Akkhar-Lipi 7/8** | Full implementation of the custom Bengali character encodings |
| **Kotha** | A high-level Bengali programming language |
| **BAPS** | Bengali kernel, the core of a Bengali operating system |
| **Matrika OS** | Complete operating system in Bengali |
| **AKFS** | Bengali file system for storing data |

---

## Philosophy

This is not a product. This is sovereignty.

Every layer of this stack is built from first principles. No forking. No translating. No wrapping. The instruction set is Bengali because it was designed in Bengali from the start. The numbers are Bengali because a new number system was invented. The assembler, simulator, and SDK exist because they were built, not because something was renamed.

The goal is not to make English computing accessible to Bengali speakers. The goal is to make Bengali computing exist. A computer where a child in Bogura can write a program in her mother tongue, without ever needing to learn that computers speak a different language.

This is mother tongue computing. The way it should have always been.

---

## Origin

A boy in Bogura, Bangladesh. He wanted to build a Bengali programming language. But something felt wrong. Building a Bengali language on top of an English language, with English tools, English keywords, and English assumptions underneath, felt awkward. A Bengali language deserved more than a translation layer.

So he went deeper. Past the compiler. Past the assembler. Past the instruction set. Down to the lowest level of computing, where the machine learns to speak.

There he designed his own processor. In Bengali.

Project Ekushey is named after Ekushey February, the Bengali Language Movement of 1952, where people gave their lives for the right to speak Bengali. This project carries that same spirit. Language is not a convenience. It is a right.

---

## How to Use

**The fastest way:** Install the [Nirdeshika-SDK](https://github.com/Akkhar-Labs/nirdeshika-sdk) and run:

```bash
nirdeshika --compute your-program.বয়ন
```

This assembles, simulates, and opens the results. Everything in Bengali.

**For deeper exploration:**

- Study the [Nirdeshika-16 ISA](https://github.com/Akkhar-Labs/Nirdeshika-16) specification
- Write assembly programs with [Boyon](https://github.com/Akkhar-Labs/Boyon)
- Run them step by step with [Shimu](https://github.com/Akkhar-Labs/Shimu)
- Explore the full SDK pipeline at [Nirdeshika-SDK](https://github.com/Akkhar-Labs/nirdeshika-sdk)

Each repository has its own README with detailed setup and usage instructions.

---

**Project Ekushey** is a sovereign Bengali computing stack. From the processor to the operating system. Built from first principles. No English required.

**Architect:** Rahat Hasan  
**Lab:** Akkhar Labs