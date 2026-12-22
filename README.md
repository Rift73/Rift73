![Rift73: structure to inference](assets/research.svg)

# Rift73

Independent ML researcher · Malaysia. I study image and video restoration, from representation and model design to practical GPU inference.

## FlashRelay · 2× image super-resolution

[FlashRelay](https://github.com/Rift73/FlashRelay) connects dual-origin tokens and bifocal attention with tile-routed context, a regional dictionary and a deployment-aware GPU path.

| Result | Measurement |
|:--|:--|
| **8.76M** | Parameters |
| **12.58 ms** | Median TensorRT inference¹ |
| **~77.8% less** | Activation memory with selective checkpointing² |
| **915 / 0** | Audited CUDA kernel entries / register spills¹ |

¹ Fixed 576² → 1152², RTX 5090, Windows, TensorRT 10.15, FP32 I/O and CUDA Graph replay; 48 fused blocks. The spill audit covers the five-SM plugin library. [Deployment details](https://github.com/Rift73/FlashRelay#tensorrt-deployment). ² 13.89 → 3.09 GiB, B=16, 128² → 256², BF16 on RTX 5090; checkpointing adds approximately 13–15% compute overhead. [Training details](https://github.com/Rift73/FlashRelay#cuda-training-kernels--selective-checkpointing).

### How it works

![Dual-origin packing: two half-resolution token grids offset by one input pixel, with primary and auxiliary paths](assets/packing.svg)

PU2 packs 2×2 pixels per token. The auxiliary grid starts one input pixel down and right; selected groups exchange state.

<img src="assets/bifocal.svg" width="980" alt="Bifocal attention: local 8×8 and context 32×32 windows over packed tokens, with Fourier position bias">

Bifocal heads use 8×8 local and 32×32 context windows over PU2 tokens; factorized Fourier position bias enters queries and keys.

Beyond these two mechanisms, nine deeper Flash-IET blocks route spatial context between tiles, and a Flash-ATD block uses a regional dictionary. The design builds on IET and ATD ideas; see the [architecture report](https://github.com/Rift73/FlashRelay/blob/main/FlashRelay.pdf) for the full graph and qualifications.

### Controlled evidence

In the controlled C26 run, the 16–20K five-checkpoint mean Y-PSNR was **33.55 dB on Urban100** and **39.47 dB on Manga109** (bicubic 2×). These values belong to the protocol below, not the separate deployment timing.

The [research report](https://github.com/Rift73/FlashRelay/blob/main/research.pdf) compares models trained from scratch under a fixed 20K-iteration protocol on DFLIP bicubic 2×. Validation uses full Urban100 and Manga109, Y-channel PSNR/SSIM with a four-pixel border crop. The headline composite averages five consecutive checkpoints; it is not a standard single-checkpoint benchmark. One deterministic seed (1024), one corpus and one degradation limit generalisation.

The study includes zero-shot IET/ATD knockouts and a paired comparison: a 50-block variant had no statistically significant quality gain at higher latency. Timing in that study uses a separate TensorRT 11.4 protocol; it should not be mixed with the deployment figure above.

## Research & tools

- [DUAL](https://github.com/Rift73/DUAL) — single-image restoration with local and context attention, cross-scale retrieval and regional interaction.
- [RDUAL](https://github.com/Rift73/RDUAL) — recurrent video restoration built on DUAL Light, with bidirectional state propagation and a bundled, separately credited frozen NeuFlow v2 estimator.
- [WSR](https://github.com/Rift73/WSR) — a wide residual trunk and quarter-resolution context stream; Default and Compact variants include Halo retrieval.
- [DRFT](https://github.com/Rift73/DRFT) — an earlier restoration transformer, superseded by DUAL.
- [chaiNNer-C](https://github.com/Rift73/chaiNNer-C) — an independent chaiNNer fork with C/C++ CPU nodes and TensorRT integration; the upstream application and interface are chaiNNer's work.
- [traiNNer-GUI](https://github.com/Rift73/traiNNer-GUI) — a local workbench for recipes, datasets and training monitoring, with Windows and WSL2 paths.
## Research practice

I direct the research, establish constraints, conduct training, evaluate results and make decisions. AI agents contribute substantially to architecture exploration, implementation, benchmarking and review. This is a heavily AI-assisted workflow; the reports and code provide the evidence behind its outcomes.
