# Fully AI-Generated Image Detection: Definition, Recent Advances and Challenges

**Qijie Xu, Can Wang, Jiawei Chen, Chun Chen, Siwei Lyu, Defang Chen**

[Survey on arXiv](https://arxiv.org/abs/2502.19716) · [Detection methods](#detection-methods) · [Datasets](datasets.md) · [Cite the survey](#citation)

This reading list accompanies our survey on distinguishing real photographs from **fully AI-generated images**. We use this term for images synthesized without an external image as input to the generation task. Examples include unconditional, class-conditioned and text-to-image generation.

For studies that also cover editing or manipulation, we focus on the experiments relevant to fully AI-generated image detection. The [training data guide](datasets.md#training-data) also covers reconstructions and edits used to train detectors.

## Updates

- **December 2026** — We released [version 4 of the survey](https://arxiv.org/abs/2502.19716v4) and expanded this collection. We now group detectors by five inductive priors and provide a [guide to evaluation sets and training data](datasets.md).

## Detection methods

We organize artifact extraction strategies according to their primary inductive priors. An *inductive prior* is an assumption that guides the choice of image properties to examine and explains why they are expected to help distinguish real from fully AI-generated images. A single detector may combine strategies from different families, so the same paper may appear in more than one category.

- [Image-internal regularity priors](#image-internal-regularity-priors) — [Pixel-level regularities](#pixel-level-regularities) · [Noise residuals](#noise-residuals) · [Regularities in frequency content](#regularities-in-frequency-content)
- [Generator-consistency priors](#generator-consistency-priors) — [Local density and reconstruction](#local-density-and-reconstruction) · [Denoising and inversion steps](#denoising-and-inversion-steps)
- [Real-image-manifold priors](#real-image-manifold-priors) — [Out-of-distribution detection with real-only models](#out-of-distribution-detection-with-real-only-models) · [Learning a real-image reference](#learning-a-real-image-reference)
- [General-purpose visual representation priors](#general-purpose-visual-representation-priors) — [Fixed visual representations](#fixed-visual-representations) · [Incorporating text](#incorporating-text) · [Adapting pretrained visual representations](#adapting-pretrained-visual-representations)
- [World-knowledge priors](#world-knowledge-priors) — [Explicit geometric analysis](#explicit-geometric-analysis) · [MLLM-based detection](#mllm-based-detection)

Select a title to open the paper. The publication column lists the venue and year when available. Some titles differ between versions. We link only to author resources. A dash means we could not verify a separate resource.

### Image-internal regularity priors

Photographic imaging and AI synthesis involve different processes for producing pixel values and may therefore give rise to different statistical regularities in the image signal. Methods in this family seek to characterize these regularities, such as dependencies among neighboring pixels, and exploit differences between real and generated images for detection.

#### Pixel-level regularities

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **NPR**<br>[Rethinking the Up-Sampling Operations in CNN-based Generative Network for Generalizable Deepfake Detection](https://arxiv.org/abs/2312.10461) | Pixel differences within 2 × 2 blocks | CVPR 2024 | [Code](https://github.com/chuangchuangtan/NPR-DeepfakeDetection) |
| **MLEP**<br>[MLEP: Multi-granularity Local Entropy Patterns for Generalized AI-generated Image Detection](https://arxiv.org/abs/2504.13726) | Local pixel entropy at multiple scales | NeurIPS 2025 | [Code](https://github.com/fkeufss/MLEP) |
| **FerretNet**<br>[FerretNet: Efficient Synthetic Image Detection via Local Pixel Dependencies](https://arxiv.org/abs/2509.20890) | Differences from the neighborhood median | NeurIPS 2025 | [Code](https://github.com/xigua7105/FerretNet) |
| **CoD**<br>[Secret Lies in Color: Enhancing AI-Generated Images Detection with Color Distribution Analysis](https://openaccess.thecvf.com/content/CVPR2025/html/Jia_Secret_Lies_in_Color_Enhancing_AI-Generated_Images_Detection_with_Color_CVPR_2025_paper.html) | Color differences after noisy quantization | CVPR 2025 | — |

#### Noise residuals

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **LNP**<br>[Detecting Generated Images by Real Images](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/5017_ECCV_2022_paper.php) | Denoising residuals and their Fourier spectra | ECCV 2022 | [Code](https://github.com/Tangsenghenshou/Detecting-Generated-Images-by-Real-Images) |
| **RealNet**<br>[RealNet: Efficient and Unsupervised Detection of AI-Generated Images via Real-Only Representation Learning](https://doi.org/10.1609/aaai.v40i45.41234) | Frequency features of photographic noise | AAAI 2026 | [Code](https://github.com/realnet2026/RealNet) |
| **PatchCraft**<br>[PatchCraft: Exploring Texture Patch for Efficient AI-generated Image Detection](https://arxiv.org/abs/2311.12397) | Noise contrast between smooth and textured patches | arXiv 2023 | [Test code](https://github.com/Ekko-zn/AIGCDetectBenchmark) · [Project](https://fdmas.github.io/AIGCDetect/) · [Data](https://modelscope.cn/datasets/aemilia/AIGCDetectionBenchMark/files) |
| **SSP and ESSP**<br>[A Single Simple Patch is All You Need for AI-generated Image Detection](https://arxiv.org/abs/2402.01123) | Noise in the smoothest patch | arXiv 2024 | [SSP code](https://github.com/bcmi/SSP-AI-Generated-Image-Detection) |
| **AIDE**<br>[A Sanity Check for AI-generated Image Detection](https://arxiv.org/abs/2406.19435) | Patch noise combined with OpenCLIP features | ICLR 2025 | [Code](https://github.com/shilinyan99/AIDE) · [Project](https://shilinyan99.github.io/AIDE/) |
| **LOTA**<br>[LOTA: Bit-Planes Guided AI-Generated Image Detection](https://arxiv.org/abs/2510.14230) | Patch selection from low-order bits | ICCV 2025 | [Code](https://github.com/hongsong-wang/LOTA) |
| **LIDA**<br>[Attribution as Retrieval: Model-Agnostic AI-Generated Image Attribution](https://arxiv.org/abs/2603.10583) | Fingerprints from low-order bits | CVPR 2026 | [Code](https://github.com/hongsong-wang/LIDA) |
| **PiD**<br>[PiD: Generalized AI-Generated Images Detection with Pixelwise Decomposition Residuals](https://proceedings.mlr.press/v267/fu25i.html) | Pixel differences after color quantization | ICML 2025 | — |

#### Regularities in frequency content

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **Frank et al.**<br>[Leveraging Frequency Analysis for Deep Fake Image Recognition](https://arxiv.org/abs/2003.08685) | Discrete cosine transform coefficients | ICML 2020 | [Code](https://github.com/RUB-SysSec/GANDCTAnalysis) |
| **Durall et al.**<br>[Watch your Up-Convolution: CNN Based Generative Deep Neural Networks are Failing to Reproduce Spectral Distributions](https://arxiv.org/abs/2003.01826) | Radial profiles of Fourier power | CVPR 2020 | [Code](https://github.com/cc-hpc-itwm/UpConv) |
| **DEFEND**<br>[Leveraging Natural Frequency Deviation for Diffusion-Generated Image Detection](https://openreview.net/forum?id=fPBExgC1m9) | Greater weight on mid and high frequencies | OpenReview 2024 | — |
| **FreqNet**<br>[Frequency-Aware Deepfake Detection: Improving Generalizability through Frequency Space Domain Learning](https://arxiv.org/abs/2403.07240) | High-frequency amplitude and phase features | AAAI 2024 | [Code](https://github.com/chuangchuangtan/FreqNet-DeepfakeDetection) |
| **Zhou et al.**<br>[Beyond Semantic Features: Pixel-level Mapping for Generalized AI-Generated Image Detection](https://arxiv.org/abs/2512.17350) | Pixel remapping to emphasize high-frequency traces | AAAI 2026 | — |
| **SAFE**<br>[Improving Synthetic Image Detection Towards Generalization: An Image Transformation Perspective](https://arxiv.org/abs/2408.06741) | High-frequency wavelet coefficients | KDD 2025 | [Code](https://github.com/Ouxiang-Li/SAFE) |

[Back to detection methods](#detection-methods)

### Generator-consistency priors

Methods in this family use a generative model or one of its components as a reference for detection. The underlying assumption is that real and fully AI-generated images may differ systematically in how closely they conform to patterns learned or produced by the reference model. Such differences may be reflected, for example, in how accurately the model reconstructs an input image.

#### Local density and reconstruction

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **Brokman et al.**<br>[Manifold Induced Biases for Zero-shot and Few-shot Detection of Generated Images](https://arxiv.org/abs/2504.15470) | Local density peaks under a diffusion model | ICLR 2025 | [Code](https://github.com/JonathanBrok/Manifold-Induced-Biases-for-Zero-shot-and-Few-shot-Detection-of-Generated-Images) |
| **DIRE**<br>[DIRE for Diffusion-Generated Image Detection](https://arxiv.org/abs/2303.09295) | Pixel differences after diffusion reconstruction | ICCV 2023 | [Code](https://github.com/ZhendongWang6/DIRE) |
| **ZeroFake**<br>[ZeroFake: Zero-Shot Detection of Fake Images Generated and Edited by Text-to-Image Generation Models](https://doi.org/10.1145/3658644.3690297) | Reconstruction similarity after changing the prompt | CCS 2024 | [Code](https://github.com/TrustAIRLab/ZeroFake) |
| **AEROBLADE**<br>[AEROBLADE: Training-Free Detection of Latent Diffusion Images Using Autoencoder Reconstruction Error](https://arxiv.org/abs/2401.17879) | Perceptual error after autoencoder reconstruction | CVPR 2024 | [Code](https://github.com/jonasricker/aeroblade) · [Data](https://doi.org/10.5281/zenodo.10997234) |
| **FakeInversion**<br>[FakeInversion: Learning to Detect Images from Unseen Text-to-Image Models by Inverting Stable Diffusion](https://arxiv.org/abs/2406.08603) | Input, inverted noise and reconstructed image | CVPR 2024 | [Project](https://fake-inversion.github.io/) |
| **SemGIR**<br>[SemGIR: Semantic-Guided Image Regeneration Based Method for AI-generated Image Detection and Attribution](https://doi.org/10.1145/3664647.3680776) | Pairing an image with one regenerated from its caption | ACM MM 2024 | — |
| **FIRE**<br>[FIRE: Robust Detection of Diffusion-Generated Images via Frequency-Guided Reconstruction Error](https://arxiv.org/abs/2412.07140) | Reconstruction errors before and after frequency filtering | CVPR 2025 | [Code](https://github.com/Chuchad/FIRE) |
| **RDD**<br>[A Debiased Reconstruction-based Framework for Training-Free Detection of AI-Generated Images](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_A_Debiased_Reconstruction-based_Framework_for_Training-Free_Detection_of_AI-Generated_Images_CVPR_2026_paper.html) | Adjusting reconstruction scores for background simplicity | CVPR 2026 | — |

#### Denoising and inversion steps

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **LaRE²**<br>[LaRE²: Latent Reconstruction Error Based Method for Diffusion-Generated Image Detection](https://arxiv.org/abs/2403.17465) | Single-step denoising errors in latent space | CVPR 2024 | [Code](https://github.com/luo3300612/LaRE) |
| **Liang et al.**<br>[Denoising Trajectory Biases for Zero-Shot AI-Generated Image Detection](https://proceedings.neurips.cc/paper_files/paper/2025/hash/dfd12fe50b18505e3c912c4426707cc7-Abstract-Conference.html) | Similarity to intermediate denoising estimates | NeurIPS 2025 | — |
| **ESIDE**<br>[Explainable Synthetic Image Detection through Diffusion Timestep Ensembling](https://arxiv.org/abs/2503.06201) | Combining predictions across diffusion timesteps | AAAI 2026 | [Code](https://github.com/Shadowlized/ESIDE) · [GenHard](https://huggingface.co/datasets/Shadowlized/GenHard) · [GenExplain](https://huggingface.co/datasets/Shadowlized/GenExplain) |

[Back to detection methods](#detection-methods)

### Real-image-manifold priors

Methods in this family characterize the properties of real images and use them as a reference for detection. The underlying assumption is that fully AI-generated images, including those produced by previously unseen generators, may deviate from the distribution of real images in a suitable feature space.

#### Out-of-distribution detection with real-only models

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **LIDA**<br>[Attribution as Retrieval: Model-Agnostic AI-Generated Image Attribution](https://arxiv.org/abs/2603.10583) | Similarity to the mean real-image fingerprint | CVPR 2026 | [Code](https://github.com/hongsong-wang/LIDA) |
| **He et al.**<br>[Beyond the Spectrum: Detecting Deepfakes via Re-Synthesis](https://arxiv.org/abs/2105.14376) | Residuals after super-resolution | IJCAI 2021 | [Code](https://github.com/SSAW14/BeyondtheSpectrum) |
| **SPAI**<br>[Any-Resolution AI-Generated Image Detection by Spectral Learning](https://arxiv.org/abs/2411.19417) | Consistency across reconstructed frequency bands | CVPR 2025 | [Code](https://github.com/mever-team/spai) · [Project](https://mever-team.github.io/spai) |
| **ZED**<br>[Zero-Shot Detection of AI-Generated Images](https://arxiv.org/abs/2409.15875) | Expected versus actual lossless coding costs | ECCV 2024 | [Project](https://grip-unina.github.io/ZED/) |
| **RIGID**<br>[RIGID: A Training-free and Model-Agnostic Framework for Robust AI-Generated Image Detection](https://arxiv.org/abs/2405.20112) | Embedding similarity after adding noise | arXiv 2024 | [Code](https://github.com/IBM-Labs/RIGID) |
| **DEnD**<br>[Towards Generalizable Detector for Generated Image](https://proceedings.neurips.cc/paper_files/paper/2025/hash/87f5d94a4234e93e7854b45ebd04d2ad-Abstract-Conference.html) | Change in energy after adding noise | NeurIPS 2025 | [Code](https://github.com/dav-joy-thon/DEnD-Detection) |
| **ConV**<br>[Detecting Generated Images by Fitting Natural Image Distributions](https://arxiv.org/abs/2511.01293) | Change in the self-supervised training loss | NeurIPS 2025 | [Code](https://github.com/tmlr-group/ConV) |
| **WaRPAD**<br>[Training-free Detection of AI-generated images via Cropping Robustness](https://arxiv.org/abs/2511.14030) | Patch similarity after attenuating high frequencies | NeurIPS 2025 | [Code](https://github.com/sungikchoi/WaRPAD) |
| **DEUA**<br>[Diffusion Epistemic Uncertainty with Asymmetric Learning for Diffusion-Generated Image Detection](https://arxiv.org/abs/2601.14625) | Uncertainty in diffusion noise predictions | ICCV 2025 | [Code](https://github.com/huangyingsong/DEUA) |
| **WePe**<br>[Epistemic Uncertainty for Generated Image Detection](https://arxiv.org/abs/2412.05897) | Embedding stability under encoder weight perturbations | NeurIPS 2025 | [Code](https://github.com/tmlr-group/WePe) |

#### Learning a real-image reference

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **Zhong et al.**<br>[Beyond Generation: A Diffusion-based Low-level Feature Extractor for Detecting AI-generated Images](https://openaccess.thecvf.com/content/CVPR2025/html/Zhong_Beyond_Generation_A_Diffusion-based_Low-level_Feature_Extractor_for_Detecting_AI-generated_CVPR_2025_paper.html) | Likelihood of low-level features under a Gaussian mixture | CVPR 2025 | — |
| **RealNet**<br>[RealNet: Efficient and Unsupervised Detection of AI-Generated Images via Real-Only Representation Learning](https://doi.org/10.1609/aaai.v40i45.41234) | Learning typical noise patterns from photographs alone | AAAI 2026 | [Code](https://github.com/realnet2026/RealNet) |
| **FSD**<br>[Few-Shot Learner Generalizes Across AI-Generated Image Detection](https://arxiv.org/abs/2501.08763) | Distance to real and synthetic class prototypes | ICML 2025 | [Code](https://github.com/teheperinko541/Few-Shot-AIGI-Detector) |
| **GenDet**<br>[GenDet: Towards Good Generalizations for AI-Generated Image Detection](https://arxiv.org/abs/2312.08880) | Teacher–student disagreement on CLIP features | arXiv 2023 | — |

[Back to detection methods](#detection-methods)

### General-purpose visual representation priors

This family is based on the empirical observation that general-purpose visual representations learned through large-scale pretraining may retain information useful for distinguishing real from fully AI-generated images. These methods exploit the discriminative information in pretrained representations, either directly or after adaptation to the detection task, without requiring fully AI-generated images to be out-of-distribution inputs to the model.

#### Fixed visual representations

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **UnivFD**<br>[Towards Universal Fake Image Detectors that Generalize Across Generative Models](https://arxiv.org/abs/2302.10174) | Nearest neighbors or linear classification on CLIP embeddings | CVPR 2023 | [Code](https://github.com/WisconsinAIVision/UniversalFakeDetect) · [Project](https://utkarshojha.github.io/universal-fake-detection/) |
| **VIB-Net**<br>[Towards Universal AI-Generated Image Detection by Variational Information Bottleneck Network](https://openaccess.thecvf.com/content/CVPR2025/html/Zhang_Towards_Universal_AI-Generated_Image_Detection_by_Variational_Information_Bottleneck_Network_CVPR_2025_paper.html) | Information bottleneck on CLIP embeddings | CVPR 2025 | [Code](https://github.com/oceanzhf/VIBAIGCDetect) |
| **D³**<br>[D³: Scaling Up Deepfake Detection by Learning from Discrepancy](https://arxiv.org/abs/2404.04584) | Comparing original and patch-shuffled images | CVPR 2025 | [Code](https://github.com/BigAandSmallq/D3) |
| **RINE**<br>[Leveraging Representations from Intermediate Encoder-blocks for Synthetic Image Detection](https://arxiv.org/abs/2402.19091) | Combining intermediate CLIP features | ECCV 2024 | [Code](https://github.com/mever-team/rine) |

#### Incorporating text

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **Khan and Dang-Nguyen**<br>[CLIPping the Deception: Adapting Vision-Language Models for Universal Deepfake Detection](https://arxiv.org/abs/2402.12927) | Learning class prompts with frozen CLIP encoders | ICMR 2024 | [Code](https://github.com/sohailahmedkhan/CLIPping-the-Deception) |
| **FatFormer**<br>[Forgery-aware Adaptive Transformer for Generalizable Synthetic Image Detection](https://arxiv.org/abs/2312.16649) | Matching local features to image-conditioned prompts | CVPR 2024 | [Code](https://github.com/Michel-liu/FatFormer) |
| **DE-FAKE**<br>[DE-FAKE: Detection and Attribution of Fake Images Generated by Text-to-Image Generation Models](https://arxiv.org/abs/2210.06998) | Joint classification of images and captions | CCS 2023 | [Code](https://github.com/zeyangsha/De-Fake) |

#### Adapting pretrained visual representations

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **B-Free**<br>[A Bias-Free Training Paradigm for More General AI-generated Image Detection](https://arxiv.org/abs/2412.17671) | Fine-tuning DINOv2 on paired images | CVPR 2025 | [Code](https://github.com/grip-unina/B-Free) · [Project](https://grip-unina.github.io/B-Free/) |
| **C2P-CLIP**<br>[C2P-CLIP: Injecting Category Common Prompt in CLIP to Enhance Generalization in Deepfake Detection](https://arxiv.org/abs/2408.09647) | Caption-based contrastive training with class prompts | AAAI 2025 | [Code](https://github.com/chuangchuangtan/C2P-CLIP-DeepfakeDetection) |
| **Xiao et al.**<br>[Unveiling Perceptual Artifacts: A Fine-Grained Benchmark for Interpretable AI-Generated Image Detection](https://arxiv.org/abs/2601.19430) | Aligning attention with annotated artifact regions | ICLR 2026 | [Code](https://github.com/Coxy7/X-AIGD) · [Data](https://huggingface.co/datasets/Coxy7/X-AIGD) |
| **CLIPMoLE**<br>[Mixture of Low-rank Experts for Transferable AI-Generated Image Detection](https://arxiv.org/abs/2404.04883) | Routing image tokens to low-rank experts | arXiv 2024 | [Project](https://github.com/zhliuworks/CLIPMoLE) |
| **GAPL**<br>[Scaling Up AI-Generated Image Detection with Generator-Aware Prototypes](https://arxiv.org/abs/2512.12982) | Weighting generator prototypes with adapted CLIP features | CVPR 2026 | [Code](https://github.com/UltraCapture/GAPL) · [Weights](https://huggingface.co/AbyssLumine/GAPL) |
| **ForgeLens**<br>[ForgeLens: Data-Efficient Forgery Focus for Generalizable Forgery Image Detection](https://arxiv.org/abs/2408.13697) | Shared guidance across encoder stages | ICCV 2025 | [Code](https://github.com/Yingjian-Chen/ForgeLens) |
| **Forensic-MoE**<br>[Forensic-MoE: Exploring Comprehensive Synthetic Image Detection Traces with Mixture of Experts](https://openaccess.thecvf.com/content/ICCV2025/html/Fang_Forensic-MoE_Exploring_Comprehensive_Synthetic_Image_Detection_Traces_with_Mixture_of_ICCV_2025_paper.html) | Combining adapters trained on different image sources | ICCV 2025 | [Code](https://github.com/fangmq77/Forensic-MoE) |

[Back to detection methods](#detection-methods)

### World-knowledge priors

Methods in this family draw on knowledge of the physical world and the relationships among objects in a scene. The underlying assumption is that AI synthesis may produce inconsistencies in image content that become apparent when the depicted scene is examined against relevant geometric, physical, or commonsense constraints. These methods use explicit geometric analysis or multimodal large language models (MLLMs) to examine the scene.

#### Explicit geometric analysis

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **Sarkar et al.**<br>[Shadows Don't Lie and Lines Can't Bend! Generative Models don't know Projective Geometry...for now](https://arxiv.org/abs/2311.17138) | Shadow geometry and perspective consistency | CVPR 2024 | [Code](https://github.com/hanlinm2/projective-geometry) · [Project](https://projective-geometry.github.io/) |

#### MLLM-based detection

| Paper | Key idea | Publication | Resources |
| --- | --- | --- | --- |
| **AIGI-Holmes**<br>[AIGI-Holmes: Towards Explainable and Generalizable AI-Generated Image Detection via Multimodal Large Language Models](https://arxiv.org/abs/2507.02664) | Combining visual experts with language-based judgments | ICCV 2025 | [Code](https://github.com/wyczzy/AIGI-Holmes) · [Data](https://huggingface.co/datasets/zzy0123/AIGI-Holmes-Dataset) |
| **SIDA**<br>[SIDA: Social Media Image Deepfake Detection, Localization and Explanation with Large Multimodal Model](https://arxiv.org/abs/2412.04292) | Joint detection, explanation and tampering localization | CVPR 2025 | [Code](https://github.com/hzlsaber/SIDA) · [Project](https://hzlsaber.github.io/projects/SIDA/) · [Weights](https://huggingface.co/saberzl/SIDA-13B) · [Data](https://huggingface.co/datasets/saberzl/SID_Set) |
| **FakeVLM**<br>[Spot the Fake: Large Multimodal Model-Based Synthetic Image Detection with Artifact Explanation](https://arxiv.org/abs/2503.14905) | Learning from category-specific artifact explanations | NeurIPS 2025 | [Code](https://github.com/opendatalab/FakeVLM) · [Weights](https://huggingface.co/lingcco/fakeVLM) · [Data](https://huggingface.co/datasets/lingcco/FakeClue) |
| **Veritas**<br>[Veritas: Generalizable Deepfake Detection via Pattern-Aware Reasoning](https://arxiv.org/abs/2508.21048) | Planning and revisiting facial artifact assessments | ICLR 2026 | [Code](https://github.com/EricTan7/Veritas) |
| **FakeXplainer**<br>[FakeXplain: AI-Generated Image Detection via Human-Aligned Grounded Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/701ec28790b29a5bc33832b7bdc4c3b6-Abstract-Conference.html) | Learning from human-marked regions and descriptions | ICLR 2026 | [Earlier preprint](https://arxiv.org/abs/2506.07045) · [Data](https://github.com/Gennadiyev/mllm-defake#news) |
| **LTE**<br>[Locate-Then-Examine: Grounded Region Reasoning Improves Detection of AI-Generated Images](https://arxiv.org/abs/2510.04225) | Locating regions before examining their content | CVPR 2026 | — |
| **DX-LLaVA with PRPO**<br>[PRPO: Paragraph-level Policy Optimization for Vision-Language Deepfake Detection](https://arxiv.org/abs/2509.26272) | Adapting paragraph-level facial assessments at test time | ICML 2026 | [Code](https://github.com/tuanrpt/PRPO) |

[Back to detection methods](#detection-methods)

## Citation

If you find our survey or this collection useful in your research, please consider citing our paper.

```bibtex
@article{xu2025fully,
  title={Fully AI-Generated Image Detection: Definition, Recent Advances and Challenges},
  author={Xu, Qijie and Wang, Can and Chen, Jiawei and Chen, Chun and Lyu, Siwei and Chen, Defang},
  journal={arXiv preprint arXiv:2502.19716},
  year={2025}
}
```
