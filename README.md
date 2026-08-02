<p align="center">
  <img src="./assets/profile-banner.svg" alt="GPU systems, quantum software, and scientific engineering" width="100%" />
</p>

<p align="center">
  <img alt="Based in Czechia" src="https://img.shields.io/badge/Based_in-Czechia-334155?style=flat-square" />
</p>

I am a senior C++ and Python engineer working where **GPU performance, quantum
software, and reliable developer tooling** meet. My background spans Linux and
embedded systems, production APIs and cloud platforms, CUDA experiments, and
current open-source work across Qiskit, Qibolab, and NVIDIA CUDA-Q.

I like engineering that can be inspected and reproduced: explicit assumptions,
measured results, focused tests, documented trade-offs, and commands that work
for the next developer.

Much of my recent work uses coding agents for implementation and review, with
every change personally validated; the merged contributions below provide the
audit trail.

## Featured work

### [Native NIXL/UCX weight streaming](https://github.com/spital/nixl-ucx-weight-streaming-poc)

A reproducible systems proof of concept that runs the text portion of a packed
95.2 GB NVFP4 checkpoint on a 32 GB RTX 5090 by keeping most weights in pinned
host memory and staging them through reusable native C++ NIXL/UCX requests.

- A byte-verified 504 MB request reached **28.407 GB/s through NIXL/UCX**,
  matching the **28.210 GB/s** direct `cudaMemcpyAsync` control on the reference
  host.
- A native double-buffered pipeline overlapped UCX transfers with CUDA work and
  measured **1.276x** over the sequential estimate.
- The functional 128B run generated deterministic output at **0.3765 token/s**
  mean end to end; the repository reports this as proof of operation, not a
  production serving result.
- Published artifacts record exact revisions, commands, host/build provenance,
  full-buffer verification, raw samples, and UCX lane selection.

### [qre-virtual-bench](https://github.com/spital/qre-virtual-bench)

An auditable, offline-first proof of concept for comparing quantum workloads
across transparent synthetic device profiles. It combines deterministic Qiskit
transpilation, typed agent orchestration with LangGraph and Pydantic AI, local
evidence retrieval over SQLite FTS5, guarded noise simulation, and reproducible
reports.

- Topology-aware placement produced **19.7% fewer two-qubit gates** for the
  square-grid profile than the heavy-hex-style profile on a 13-case golden set.
- A documented native CUDA 13 / `sm_120` Qiskit Aer build produced **20/20
  CPU/GPU fidelity agreements within 2.22e-16**.
- The repository includes its Qiskit Aer source patch, build provenance,
  committed evaluation artifacts, CI, and a
  [five-minute demonstration path](https://github.com/spital/qre-virtual-bench/blob/main/docs/demo-script.md).

> The device profiles and costs are deliberately synthetic. The project
> separates measured compiler/simulator behavior from illustrative planning
> assumptions instead of presenting proxies as hardware results.

## Selected open-source contributions

The five merged contributions below landed in June 2026; two began during
unitaryHACK 2026.

| Project | Contribution and evidence | Status |
| --- | --- | --- |
| [Qibolab](https://github.com/qiboteam/qibolab/pull/1480) | Added GPU execution through JAX, CuPy, QuTiP, and Dynamiqs, with API controls, performance and accuracy benchmarks, tests, documentation, and reproducible dependencies. | **Merged** |
| [Qiskit C++](https://github.com/Qiskit/qiskit-cpp/pull/159) | Added parameterized-circuit support to QASM3 export, including production code, tests, and release notes. | **Merged** |
| [NVIDIA CUDA-Q](https://github.com/NVIDIA/cuda-quantum/pull/4750) | Extended `mx` and `my` measurement operations over qubit ranges with C++ API and integration-test changes. | In review |
| [Dynamiqs](https://github.com/dynamiqs/dynamiqs/pull/1105) | Added a higher-order automatic-differentiation mode for Hessian computation. | **Merged** |
| [Amazon Braket SDK](https://github.com/amazon-braket/amazon-braket-sdk-python/pull/1292) | Added interactive Plotly circuit visualization to the Python SDK. | **Merged** |
| [rustworkx](https://github.com/Qiskit/rustworkx/pull/1595) | Updated the CI Clippy and rustfmt toolchain and carried the change through review. | **Merged** |

## Additional systems and AI projects

- [Distributed CUDA-Q experiment notes](https://github.com/spital/open-mpi-vast-ai-terraform)
  — an illustrated field note on a successful 32-qubit statevector run across
  two Vast.ai nodes and four GPUs. It records the topology and CUDA-aware Open
  MPI networking lessons rather than presenting a reusable codebase.
- [Local AI service](https://github.com/spital/ai_chat_docker_fastapi_react_vite_ollama)
  — FastAPI and React with an OpenAI-compatible Ollama backend, retrieval,
  validation, observability, tests, CI, containers, and TLS ingress.
- [Czech GPT-2](https://huggingface.co/spital/gpt2-small-czech-cs) — an early
  publicly released Czech GPT-2 model, fine-tuned on Czech Wikipedia on a
  single GTX 1080 Ti; [model notes and provenance](https://github.com/spital/gpt2-small-czech-cs).

## Working toolkit

![C++](https://img.shields.io/badge/C%2B%2B-00599c?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76b900?style=flat-square&logo=nvidia&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929c4?style=flat-square&logo=qiskit&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-fcc624?style=flat-square&logo=linux&logoColor=111827)
![CMake](https://img.shields.io/badge/CMake-064f8c?style=flat-square&logo=cmake&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326ce5?style=flat-square&logo=kubernetes&logoColor=white)

## Community

- Qiskit Advocate, 2025
- Qiskit Global Summer School mentor, 2026
- Czech native; fluent English used daily in international engineering teams

I am based in Czechia and work comfortably across time zones.
