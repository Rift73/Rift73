![Rift73: Structure to inference](assets/research.svg)

# Rift73

**Independent machine learning researcher · Malaysia**

I study image and video super-resolution: how to reconstruct fine detail faithfully, including in manga and animation, while making the most of a single consumer GPU. My work connects neural architecture research and optimisation with hardware-aware design, GPU kernel engineering and inference optimisation.

I use a heavily AI-assisted scientific and engineering workflow to turn constrained compute into stronger research outcomes—from model experiments to practical deployment.

## Research portfolio

**[FlashRelay](https://github.com/Rift73/FlashRelay)** · Flagship 2× image super-resolution architecture combining dual-origin tokens and bifocal attention with tile-routed context, a regional dictionary and a GPU deployment path. [Architecture report](https://github.com/Rift73/FlashRelay/blob/main/FlashRelay.pdf)

**[DUAL](https://github.com/Rift73/DUAL)** · Single-image restoration exploring local and context attention, cross-scale self-exemplar retrieval, regional interaction and dynamic kernel routing.

**[RDUAL](https://github.com/Rift73/RDUAL)** · Recurrent video restoration built on DUAL Light, with bidirectional flow-guided state propagation and a bundled, separately credited frozen NeuFlow v2 estimator.

**[WSR](https://github.com/Rift73/WSR)** · A wide full-resolution residual trunk with a quarter-resolution context stream; Default and Compact variants add Halo retrieval.

**[DRFT](https://github.com/Rift73/DRFT)** · An earlier restoration transformer with image-wide normalisation and dense refinement, retained for reference and superseded by DUAL.

## Systems & infrastructure

**[chaiNNer-C](https://github.com/Rift73/chaiNNer-C)** · An independent chaiNNer fork that rewrites CPU image nodes in C/C++ with multicore/SIMD and adds TensorRT integration. The upstream application, node graph and interface are chaiNNer’s work.

**[traiNNer-GUI](https://github.com/Rift73/traiNNer-GUI)** · A local workbench for YAML recipes, dataset inspection and training monitoring, with optimised data loading and a Windows/WSL2 workflow.

## FlashRelay · selected evidence

| Result | Measurement |
|:--|:--|
| **8.76M** | Parameters |
| **12.58&nbsp;ms** | Median TensorRT inference¹ |
| **77.8%&nbsp;less** | Activation memory with selective checkpointing² |
| **915 / 0** | Audited CUDA kernel entries / register spills¹ |

¹ Fixed 576² → 1152², RTX 5090, Windows, TensorRT 10.15, FP32 I/O and CUDA Graph replay; 48 fused blocks. The spill audit covers the five-SM plugin library. [Deployment details](https://github.com/Rift73/FlashRelay#tensorrt-deployment)

² 13.89 → 3.09 GiB, B=16, 128² → 256², BF16 on RTX 5090; checkpointing adds approximately 13–15% compute overhead. [Training details](https://github.com/Rift73/FlashRelay#cuda-training-kernels--selective-checkpointing)

In the controlled C26 run, the 16–20k five-checkpoint mean Y-PSNR was **33.55 dB on Urban100** and **39.47 dB on Manga109**. Models were trained from scratch for 20k iterations on DFLIP bicubic 2× with one seed (1024), then evaluated on the full sets with a four-pixel border crop. The [research report](https://github.com/Rift73/FlashRelay/blob/main/research.pdf) details the multi-checkpoint protocol and a separate TensorRT 11.4 timing protocol, distinct from the deployment measurement above.

## Research workflow

My workflow is heavily AI-assisted. I direct the research, set constraints and experimental designs, conduct training, evaluate results and make the technical decisions; AI agents contribute substantially to architecture exploration, implementation, benchmarking and review.
