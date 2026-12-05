# Project 1 Plan: `matmul-engine`

A fast matrix-multiply engine. You write it in C++, speed it up step by step on the CPU, call it from Python, and then port it to an NVIDIA GPU with CUDA. Every step is measured with benchmarks.

## Why this project

Matrix multiply ("matmul") is the core math inside every AI model. Making it fast teaches the skills our target roles ask for:

| Skill | Where it shows up |
|---|---|
| C++ and Python | The whole project |
| Memory and caches, performance engineering | Phase 2. Matches NVIDIA, Apple and HFT/quant dev roles |
| GPU kernels (CUDA) | Phase 4. Matches the NVIDIA AI Compiler and Kernel Intern role |
| Measuring runtime and reporting results | Every phase. The NVIDIA posting stresses this |
| AI agents for optimization | Phase 5, which can grow into project 2 |

## Your profile (from the quiz, 2026-12-05)

- UTD Software Engineering, sophomore (graduating 2029). Target is Summer 2027 internships in Texas or anywhere.
- Main interest is making code run fast. Also interested in ML and in building products. Math is fine but not a passion.
- Ranked roles: **1. Systems/GPU/performance SWE** (NVIDIA, Apple), **2. ML infrastructure** (Google, NVIDIA), **3. Quant developer** (Jane Street, JPMorgan; C++ speed work, not quant research), **4. General SWE** (backup, with the most openings).
- Comfortable with C++. Has done CS1/CS2 and discrete math/probability. Has not yet taken Data Structures or Computer Architecture.
- New to Git, GitHub and the terminal. Uses a Mac only (M4 Pro). CUDA work will run on Google Colab's free GPU.
- Can spend 10+ hours a week. Has a resume. Teaching style: Cameron writes the code, Claude guides and steps in when asked.

## Phases

Each phase ends with a commit on GitHub and a benchmark number in the README.

### Phase 0: Setup (about 1 to 2 sessions)
- Learn the terminal basics: `cd`, `ls`, `mkdir`, running programs.
- Git and GitHub: create a GitHub account, then `git init`, commit, branch, and push.
- Install CMake, which generates the build commands for C++ projects.
- Set up the folder layout: `src/`, `include/`, `tests/`, `bench/`, `python/`, `docs/`.

### Phase 1: Naive matmul and benchmark harness
- Write the three-loop matmul for N×N `float` matrices.
- Add a correctness test that compares against a simple reference and allows a tiny floating-point error.
- Add a benchmark: time it with `std::chrono` and report **GFLOPS**, meaning billions of math operations per second. Matmul does 2·N³ operations.
- *Concepts to learn:* Big-O, row-major memory layout, how to benchmark properly (warm-up runs, repeated runs, taking the median).

### Phase 2: Make it fast on the CPU
1. Reorder the loops (i-k-j) so memory is read in order. This alone often gives a huge speedup.
2. Tiling (blocking): work on small blocks that fit in the CPU cache, the small, fast memory next to the CPU.
3. Multithreading: split the work across your M4 Pro's cores with `std::thread`.
4. SIMD: one instruction processes several numbers at once. Use ARM NEON intrinsics, or help the compiler auto-vectorize.
5. Compare against Apple's Accelerate library (`cblas_sgemm`), the professional baseline.
- *Concepts to learn:* the memory hierarchy (registers, L1/L2 cache, RAM), parallelism, and compiler optimization flags (`-O3`).

### Phase 3: Python bindings and charts
- Make your C++ callable from Python with **pybind11**.
- Write a Python script that benchmarks every version against NumPy and plots GFLOPS against matrix size with matplotlib.
- Put the chart in the README. It's the first thing a recruiter will see.

### Phase 4: GPU with CUDA (Google Colab)
- Write a naive CUDA kernel, then a shared-memory tiled kernel, and compare both against cuBLAS (NVIDIA's own library).
- Profile with Nsight Compute if Colab supports it. Otherwise use CUDA events for timing.
- *Concepts to learn:* threads, blocks and warps, global vs. shared memory, memory coalescing.

### Phase 5 (stretch, can seed project 2): Auto-tuner
- Write a script that searches tile sizes and thread counts to find the fastest settings.
- Later you can add an LLM agent that reads the benchmark results and suggests the next experiment. That is exactly what the NVIDIA posting describes.

## Target resume bullet (fill in real numbers)

> Built a C++/CUDA matrix-multiplication engine with Python bindings, using cache tiling, multithreading and SIMD to reach **X GFLOPS (Y× over naive, Z% of Apple Accelerate)** on CPU and **W% of cuBLAS** on GPU. Benchmarked across sizes with an automated harness.

## Timeline (alongside applications)

Summer 2027 applications are open **now** (Dec 2026), and many close early. Don't wait for the project to be finished before applying.

- **This week:** Phase 0. Apply now with your current resume to roles that are open.
- **Winter break:** Phases 1 to 3. Put the project on your resume and GitHub as soon as Phase 2 has numbers.
- **January:** Phase 4. Keep applying and update your resume.
- **Alongside the project:** 3 to 5 LeetCode problems a week (arrays, hash maps, two pointers). Take Data Structures and Computer Architecture as soon as your degree plan allows.

Note: the NVIDIA "AI Compiler and Kernel Intern" (Austin) posting closed on 2026-11-29. Watch NVIDIA's careers page for new Summer 2027 postings.
