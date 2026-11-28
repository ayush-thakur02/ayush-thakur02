<div align="center">
  <a href="https://ayush-thakur02.github.io">
    <img src="https://raw.githubusercontent.com/ayush-thakur02/ayush-thakur02/main/assets/banner.svg" alt="Ayush Thakur — AI systems and research engineering" width="100%" />
  </a>
</div>

<h3 align="center">I build the stack beneath intelligence.</h3>

<p align="center">
  <em>Mathematical systems, authored from first principles:</em><br />
  autodiff → sequence models → inference runtimes → kernels → storage → silicon.
</p>

<p align="center">
  <a href="https://ayush-thakur02.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-ayush--thakur02.github.io-c8ff4d?style=for-the-badge&logo=githubpages&logoColor=05070a" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/ayush-thakur02"><img src="https://img.shields.io/badge/LINKEDIN-ayush--thakur02-67e8f9?style=for-the-badge&logo=linkedin&logoColor=05070a" alt="LinkedIn" /></a>
  <a href="mailto:ayush.th2002@gmail.com"><img src="https://img.shields.io/badge/EMAIL-ayush.th2002%40gmail.com-ff8fa3?style=for-the-badge&logo=gmail&logoColor=05070a" alt="Email" /></a>
  <a href="https://orcid.org/0009-0001-4883-2071"><img src="https://img.shields.io/badge/ORCID-0009--0001--4883--2071-a6d3a0?style=for-the-badge&logo=orcid&logoColor=05070a" alt="ORCID" /></a>
</p>

<div align="center">
  <img src="https://raw.githubusercontent.com/ayush-thakur02/ayush-thakur02/main/assets/metrics.svg" alt="26 public systems, six domains, four languages, two framework kits" width="100%" />
</div>

---

## 01 / THE THESIS

> Frameworks hide the mechanism. I rebuild the mechanism.

Twenty-six public systems trace a path from a gradient tape to a bootable x86_64 kernel. Twenty-two are from-scratch systems and framework kits; four are applied and research repositories with their tooling made explicit. The core systems expose the machinery instead of wrapping someone else's abstraction: **no PyTorch, no TensorFlow, no tokenizer library, no FFT library, no filesystem library**. The applied/research repos use OpenCV, diffusers, NumPy, or SymPy where those are the right tools.

- **Build the framework too.** `tensor-tomb` is a tensor/autograd core; `train-tempest` is the surrounding training runtime.
- **Correctness first.** Deterministic seeds, hand-checkable updates, and known-answer tests where the domain has them.
- **The machine is part of the model.** Paged caches, int4 kernels, batching queues, page tables, and linkers belong in the same conversation as attention.
- **Limits are part of the design.** Every repository documents what it does not do and avoids unmeasured performance claims.

---

## 02 / SELECTED SYSTEMS

| SYSTEM | WHAT IT PROVES |
|:--|:--|
| **[tensor-tomb](https://github.com/ayush-thakur02/tensor-tomb)** <br /> `Rust` | A tensor core and reverse-mode autograd tape with matmul, bias, softmax, serialization, and hand-written adjoints. |
| **[train-tempest](https://github.com/ayush-thakur02/train-tempest)** <br /> `Rust` | A training runtime with datasets, deterministic batching, SGD/Momentum/Adam, metrics, and atomic checkpoints. |
| **[eigenvoid](https://github.com/ayush-thakur02/eigenvoid)** <br /> `Rust` | Reverse-mode autodiff from an explicit tape: linear, logistic, softmax models and k-means without a framework. |
| **[transformer-tartarus](https://github.com/ayush-thakur02/transformer-tartarus)** <br /> `Rust` | A character-level transformer with causal attention, residual paths, a hand-written backward pass, and AdamW. |
| **[cache-charon](https://github.com/ayush-thakur02/cache-charon)** <br /> `Rust` | Paged KV-cache simulation: reference-counted prefix sharing, LRU/FIFO/heavy-hitter eviction, and memory accounting. |
| **[kernel-cthulhu](https://github.com/ayush-thakur02/kernel-cthulhu)** <br /> `C · x86_64` | A QEMU-only hobby kernel: Multiboot1, long mode, identity paging, IDT/PIC/PIT, cooperative scheduler, serial shell. |
| **[cipher-cerberus](https://github.com/ayush-thakur02/cipher-cerberus)** <br /> `C · AES-NI` | AES-128/192/256 and AES-GCM from scratch, including GHASH, tag verification, and an optional AES-NI block path. |

---

## 03 / THE ATLAS

### Framework kits

| SYSTEM | PROOF | STACK |
|:--|:--|:--|
| **[tensor-tomb](https://github.com/ayush-thakur02/tensor-tomb)** | Dense tensors, rank-2 matmul, stable softmax, shape contracts, serialization, reverse-mode tape and adjoints. | `Rust` |
| **[train-tempest](https://github.com/ayush-thakur02/train-tempest)** | Validated datasets, deterministic batching, SGD/Momentum/Adam, schedules, metrics, checkpoints, generic trainer. | `Rust` |

### Learning and intelligence

| SYSTEM | PROOF | STACK |
|:--|:--|:--|
| **[eigenvoid](https://github.com/ayush-thakur02/eigenvoid)** | Autodiff tape, optimizers, linear/logistic/softmax regression, k-means. | `Rust` |
| **[entropy-hydra](https://github.com/ayush-thakur02/entropy-hydra)** | CART trees, random forests, OOB error, k-fold CV, model inspection. | `C` |
| **[markov-chimera](https://github.com/ayush-thakur02/markov-chimera)** | Discrete and diagonal-Gaussian HMMs; forward-backward, Viterbi, Baum-Welch. | `Rust` |
| **[margin-abyss](https://github.com/ayush-thakur02/margin-abyss)** | Kernel SVM via SMO, KKT diagnostics, bounded kernel cache, one-vs-one multiclass. | `Rust` |
| **[transformer-tartarus](https://github.com/ayush-thakur02/transformer-tartarus)** | Character transformer with causal attention, MLP, residuals, manual backward pass. | `Rust` |
| **[byte-basilisk](https://github.com/ayush-thakur02/byte-basilisk)** | Byte-level BPE training, special tokens, lossless encode/decode, versioned vocab. | `Rust` |
| **[stochastic-specter](https://github.com/ayush-thakur02/stochastic-specter)** | Greedy, top-k/p, min-p, typical, eta, Mirostat-style sampling; entropy/KL/chi-square. | `Rust` |
| **[descent-daemon](https://github.com/ayush-thakur02/descent-daemon)** | SGD through Lion/Adafactor, schedules, convergence tasks, checkpointed optimizer state. | `Rust` |
| **[monte-carlo-morrigan](https://github.com/ayush-thakur02/monte-carlo-morrigan)** | Metropolis-Hastings and fixed-depth HMC; split R-hat and autocorrelation ESS. | `Rust` |

### Inference and serving

| SYSTEM | PROOF | STACK |
|:--|:--|:--|
| **[cache-charon](https://github.com/ayush-thakur02/cache-charon)** | Paged KV-cache allocator, prefix sharing, reference counts, eviction-policy lab. | `Rust` |
| **[speculative-sphinx](https://github.com/ayush-thakur02/speculative-sphinx)** | Exact single-token and linear-chain speculative verification, residual resampling, tree masks. | `Rust` |
| **[quantization-quasar](https://github.com/ayush-thakur02/quantization-quasar)** | int8/int4 quantization, absmax/percentile/MSE calibration, packing, SQNR/cosine. | `C` |
| **[serving-siren](https://github.com/ayush-thakur02/serving-siren)** | HTTP/JSON server, dynamic batcher, metrics, Docker/Compose/K8s/Helm. | `Rust` |

### Systems and metal

| SYSTEM | PROOF | STACK |
|:--|:--|:--|
| **[kernel-cthulhu](https://github.com/ayush-thakur02/kernel-cthulhu)** | Boot protocol, long mode, page tables, interrupts, physical memory, heap, scheduler, shell. | `C · asm` |
| **[elf-labyrinth](https://github.com/ayush-thakur02/elf-labyrinth)** | ELF64 object parsing, section merging, symbol resolution, relocations, executable writing. | `C` |
| **[leviathan-log](https://github.com/ayush-thakur02/leviathan-log)** | Log-structured filesystem with CRC records, alternating areas, compaction, crash-tail fsck. | `C` |
| **[shard-shoggoth](https://github.com/ayush-thakur02/shard-shoggoth)** | Sharded checkpoints, CRC32C, mmap reads, generation-scoped shards, atomic index rename. | `Rust` |
| **[cipher-cerberus](https://github.com/ayush-thakur02/cipher-cerberus)** | AES block cipher, GCM/GHASH, constant-time tag compare, AES-NI encryption path. | `C · asm` |

### Kernels and signals

| SYSTEM | PROOF | STACK |
|:--|:--|:--|
| **[convolution-wraith](https://github.com/ayush-thakur02/convolution-wraith)** | CNN tensors, direct conv/pool/dense forward and backward, IDX tooling, training CLI. | `C` |
| **[fourier-phantom](https://github.com/ayush-thakur02/fourier-phantom)** | Radix-2 FFT, Bluestein arbitrary sizes, convolution, deterministic signal generators. | `C` |

### Applied and research

| SYSTEM | PROOF | STACK |
|:--|:--|:--|
| **[LCM-LoRA](https://github.com/ayush-thakur02/LCM-LoRA)** | Few-step latent-consistency image generation in a Colab notebook with matched SDXL/SD1.5/SSD-1B LoRA pairs. | `Python · Colab` |
| **[object-tracking-opencv](https://github.com/ayush-thakur02/object-tracking-opencv)** | YOLOv4 DNN detection plus a greedy centroid tracker with CPU/CUDA paths and annotated video output. | `Python · OpenCV` |
| **[lcp-error-bounds](https://github.com/ayush-thakur02/lcp-error-bounds)** | Certified max-norm bounds for H-matrix inverses, monotone refinement, LCP majorants, reproducible checks. | `Python · NumPy` |
| **[prime-window-sums](https://github.com/ayush-thakur02/prime-window-sums)** | Reproducible prime-window experiments, exact record scans, SymPy audits, and versioned datasets. | `Python · SymPy` |

---

## 04 / HOW I BUILD

```text
mathematics  →  framework kits  →  models  →  inference  →  kernels  →  storage  →  silicon
   eigenvoid      tensor-tomb       markov-chimera   cache-charon   convolution-wraith   leviathan-log   kernel-cthulhu
```

1. **Derive it.** If the update rule, recursion, or on-disk layout cannot be explained, it is not done.
2. **Make it deterministic.** Seeded experiments, stable tie-breaks, reproducible traces.
3. **Attack the edges.** Malformed CSV, torn logs, zero-probability sequences, relocation overflow, bad keys, OOM paths.
4. **Ship the evidence.** Tests, benchmarks, design notes, and explicit limitations live beside the code.

---

## 05 / RESEARCH AND BACKGROUND

| ROLE | CONTEXT |
|:--|:--|
| **Founder & CEO** | Reconfigure — machine learning solutions for real-world problems. |
| **Research** | 25+ publications across IEEE, Scopus, and international venues; 10+ copyrights; patents in progress. |
| **Community** | Vice President, Artificial Intelligence Club, Amity University; IEEE speaker and open-source advocate. |
| **Education** | BCA & MCA, Amity University, Noida; industry training with HCLTech, LG Electronics, and Kailash Healthcare. |

<p align="center">
  <a href="https://ayush-thakur02.github.io/assets/Ayush%20Resume.pdf"><img src="https://img.shields.io/badge/RESUME-PDF-05070a?style=for-the-badge&logo=adobeacrobatreader&logoColor=c8ff4d" alt="Resume" /></a>
  <a href="https://bio.link/ayush_thakur02"><img src="https://img.shields.io/badge/BIO.LINK-ayush__thakur02-05070a?style=for-the-badge&logo=linktree&logoColor=67e8f9" alt="Bio link" /></a>
</p>

---

## 06 / SIGNAL

<p align="center">
  <strong>Open to hard problems at the intersection of machine learning, inference systems, and low-level engineering.</strong>
</p>

<p align="center">
  <a href="https://github.com/ayush-thakur02">GitHub</a> ·
  <a href="https://ayush-thakur02.github.io">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/ayush-thakur02">LinkedIn</a> ·
  <a href="mailto:ayush.th2002@gmail.com">Email</a> ·
  <a href="https://orcid.org/0009-0001-4883-2071">ORCID</a>
</p>

<p align="center"><em>"The boundaries of technology exist only to be surpassed."</em></p>
