![Abstract study of image structure and computation](assets/research.svg)

# Rift73

**Independent machine learning research · Malaysia**

I study image and video restoration, neural architectures and the systems needed to run them. The questions range from preserving manga screentones to making high-resolution inference practical on a GPU. My experiments are designed around a single consumer GPU.

## FlashRelay

[FlashRelay](https://github.com/Rift73/FlashRelay) is an experimental 2× image super-resolution architecture connecting representation design to deployment. Dual-origin half-resolution grids feed bifocal 8×8 and 32×32 attention; deeper blocks use IET-inspired tile-coarsened sparse routing. An ATD-inspired regional dictionary, multi-tap synthesis and a Haar exit complete the model. The [technical report](https://github.com/Rift73/FlashRelay/blob/main/FlashRelay.pdf) describes the architecture; the [research report](https://github.com/Rift73/FlashRelay/blob/main/research.pdf) documents controlled experiments and latency-aware model selection.

**Memory.** Selective checkpointing reduced reported activation memory from **13.89 to 3.09 GiB**, with roughly 13–15% compute overhead, for batch 16, 128×128 LR to 256×256 output, BF16 on an RTX 5090. This is activation memory, not total device memory. [Training kernels and checkpointing](https://github.com/Rift73/FlashRelay#cuda-training-kernels--selective-checkpointing)

**Inference.** The repository reports **12.58 ms median** for fixed 576×576 to 1152×1152 inference on an RTX 5090, Windows, TensorRT 10.15, FP32 I/O and CUDA Graph replay, with all 48 blocks fused. The reported 79.76 dB is parity against PyTorch FP32, not reconstruction PSNR. [Deployment details](https://github.com/Rift73/FlashRelay#tensorrt-deployment)

**GPU kernels.** The TensorRT engine embeds a five-SM plugin library; the repository reports 915 audited entries with zero spills.

**Quality.** In the controlled C26 run, the report's 16–20k five-checkpoint mean Y-PSNR is **33.55 dB on Urban100 / 39.47 dB on Manga109** (2× bicubic, four-pixel border crop). [Controlled scoreboard](https://github.com/Rift73/FlashRelay/blob/main/research.pdf)

**Method.** Controlled 2× runs train from scratch on DFLIP bicubic crops with AdamW, Charbonnier loss, BF16 and one seed (1024). Validation uses Y-channel PSNR/SSIM on Urban100 and Manga109 with a four-pixel border crop, plus an Urban97 cross-check; the headline composite averages five consecutive checkpoints. Zero-shot knockouts probe IET/ATD interaction, and paired image-level intervals found no significant gain for a 50-block variant at greater latency. Latency is measured separately under a specified TensorRT and CUDA Graph protocol. These are project results, not claims of peer-reviewed publication. [Protocol and results](https://github.com/Rift73/FlashRelay/blob/main/research.pdf)

## Architecture studies

[DUAL](https://github.com/Rift73/DUAL) explores neighbourhood attention across local and context windows, cross-scale self-exemplar retrieval, regional channel interaction and dynamic kernel routing for image restoration.

[RDUAL](https://github.com/Rift73/RDUAL) extends the DUAL Light foundation to recurrent video restoration, with aligned state fusion, bidirectional sweeps and chunked look-ahead. Its motion estimator is the bundled, frozen third-party NeuFlow v2.

[WSR](https://github.com/Rift73/WSR) combines a full-resolution wide residual trunk with a lower-resolution context stream and gated interaction. Its Default and Compact variants add overlapping donor-support retrieval. [DRFT](https://github.com/Rift73/DRFT) is an earlier transformer retained for historical reference and integrations; it is superseded by DUAL.

## Research infrastructure

[chaiNNer-C](https://github.com/Rift73/chaiNNer-C) is an independent fork of chaiNNer, not an affiliated project. It rewrites CPU image nodes in C/C++ and adds TensorRT engine nodes with tiling and FlashRelay integration; the upstream application and node-graph interface are chaiNNer's work.

[traiNNer-GUI](https://github.com/Rift73/traiNNer-GUI) provides a local browser workbench for recipes, datasets and training monitoring, alongside Windows/WSL2 launch and data-loading work. Its repository documents the configurations behind its throughput measurements.

## How I work

This is a heavily AI-assisted workflow. I  direct research, establish constraints, conduct training, evaluate results and make decisions. AI agents contribute substantially to architecture exploration, implementation, benchmarking and review. Reports and repositories are the primary evidence; results are conditioned on the stated hardware and protocols.
