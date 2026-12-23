# Datasets for fully AI-generated image detection

[Survey and methods](README.md)

- **Choosing an evaluation set** — [Generator-specific benchmarks](#generator-specific-benchmarks) · [Study-specific evaluation sets](#study-specific-evaluation-sets) · [Web collections](#web-collections)
- **Building a training set** — [Matching object or scene categories](#matching-object-or-scene-categories) · [Using captions of real images](#using-captions-of-real-images) · [Using reconstructions and edits](#using-reconstructions-and-edits) · [Data augmentation](#data-augmentation)

## Evaluation sets

For benchmarks that also include manipulated images, we list only the generators used to produce fully AI-generated images and the corresponding sources of real images. For images collected online, we do not guarantee that all images labeled as generated meet our definition of fully AI-generated images.

The sources of real images may vary across generator-specific subsets of the same evaluation set. SD denotes Stable Diffusion and LDM denotes latent diffusion model.

Select a set name to open the paper. Data links may lead to the full release, including other tasks, or to access instructions. A dash indicates that no separate resource is listed.

### Generator-specific benchmarks

| Evaluation set | Sources of real images | Generators or sources of generated images | Publication | Resources |
| --- | --- | --- | --- | --- |
| [ForenSynths](https://arxiv.org/abs/1912.11035) | LSUN, ImageNet | ProGAN, StyleGAN, BigGAN. StyleGAN2 was evaluated separately. | CVPR 2020 | [Data](https://github.com/PeterWang512/CNNDetection#download-the-dataset) · [Project](https://peterwang512.github.io/CNNDetection/) · [Code](https://github.com/PeterWang512/CNNDetection) |
| [Corvi et al.](https://arxiv.org/abs/2211.00680) | COCO, ImageNet, UCID | ProGAN, StyleGAN2/3, BigGAN, EG3D, Taming Transformer, DALL·E mini/2, GLIDE, LDM, SD, ADM | ICASSP 2023 | [Data](https://github.com/grip-unina/DMimageDetection#test-set) · [Code](https://github.com/grip-unina/DMimageDetection) |
| [UnivFD evaluation](https://arxiv.org/abs/2302.10174) | LSUN, ImageNet, LAION | ProGAN, StyleGAN, BigGAN, guided diffusion, LDM, GLIDE, DALL·E mini | CVPR 2023 | [Data](https://github.com/WisconsinAIVision/UniversalFakeDetect#data) |
| [AIGCDetectBenchmark](https://arxiv.org/abs/2311.12397) | LSUN, ImageNet, FFHQ | ProGAN, StyleGAN/2, BigGAN, WhichFaceIsReal, ADM, GLIDE, Midjourney, SD 1.4/1.5, VQDM, Wukong, DALL·E 2 | arXiv 2023 | [Data](https://modelscope.cn/datasets/aemilia/AIGCDetectionBenchMark/files) |
| [GenImage](https://arxiv.org/abs/2306.08571) | ImageNet | BigGAN, ADM, GLIDE, VQDM, Wukong, Midjourney, SD 1.4/1.5 | NeurIPS 2023 | [Data](https://github.com/GenImage-Dataset/GenImage#dataset) |
| [DiffusionForensics](https://arxiv.org/abs/2303.09295) | LSUN bedrooms, ImageNet | Bedrooms — ADM, DDPM, iDDPM, PNDM, LDM, SD v1/v2, VQ-Diffusion<br>ImageNet — ADM, SD v1 | ICCV 2023 | [Data](https://github.com/ZhendongWang6/DIRE#diffusionforensics-dataset) |
| [Stein et al.](https://arxiv.org/abs/2306.04675) | ImageNet | ADM with and without guidance, LDM, DiT-XL/2, BigGAN, GigaGAN, StyleGAN-XL, RQ-Transformer, MaskGIT | NeurIPS 2023 | [Data](https://github.com/layer6ai-labs/dgm-eval#data-access) |
| [Stein et al.](https://arxiv.org/abs/2306.04675) | LSUN bedrooms | ADM, DDPM, iDDPM, StyleGAN, Diffusion-Projected GAN, Projected GAN, Unleashing Transformers | NeurIPS 2023 | [Data](https://github.com/layer6ai-labs/dgm-eval#data-access) |
| [DRCT-2M · text-to-image subset](https://proceedings.mlr.press/v235/chen24ay.html) | COCO | LDM, SD 1.4/1.5/2.1, SDXL with and without refiner, SD-Turbo, SDXL-Turbo, LCM variants of SD 1.5 and SDXL | ICML 2024 | [Data](https://modelscope.cn/datasets/BokingChen/DRCT-2M/files) |
| [Synthbuster](https://doi.org/10.1109/ojsp.2023.3337714) | RAISE-1k | DALL·E 2/3, Firefly, GLIDE, Midjourney v5, SD 1.3/1.4/2, SDXL | IEEE OJSP 2023 | [Data](https://doi.org/10.5281/zenodo.10066460) · [Code](https://github.com/qbammey/synthbuster) |
| [X-AIGD](https://arxiv.org/abs/2601.19430) | SA-1B, LAION-Aesthetic, COCO, CC3M | SD 1.4, Realistic Vision, SDXL, Realism Engine, PixArt-α, Lumina-Next, SD 3, HunyuanDiT 1.2, FLUX.1 dev and SD 3.5 Large with iPhonePhoto variants, Infinity | ICLR 2026 | [Data](https://huggingface.co/datasets/Coxy7/X-AIGD) |

### Study-specific evaluation sets

| Evaluation set | Sources of real images | Generators or sources of generated images | Publication | Resources |
| --- | --- | --- | --- | --- |
| [Abdullah et al. · SD test](https://arxiv.org/abs/2404.16212) | LAION-Aesthetics | Realistic Vision 1.4, fine-tuned from SD 1.5 | IEEE S&P 2024 | [Request access](https://github.com/secml-lab-vt/EvolvingThreat-DeepfakeImageDetect#datasets-and-model-checkpoints) · [Code](https://github.com/secml-lab-vt/EvolvingThreat-DeepfakeImageDetect) |
| [AEROBLADE](https://arxiv.org/abs/2401.17879) | LAION-Aesthetics 6.5+ | SD 1.1/1.5/2.1, Kandinsky 2.1, Midjourney 4/5/5.1 (Discord) | CVPR 2024 | [Data](https://doi.org/10.5281/zenodo.10997234) |
| [AIGI-Holmes · Protocol III](https://arxiv.org/abs/2507.02664) | COCO | Janus, Janus-Pro 1B/7B, Show-o, LlamaGen, Infinity, VAR, PixArt-XL, SD 3.5 Large, FLUX | ICCV 2025 | [Data](https://huggingface.co/datasets/zzy0123/AIGI-Holmes-Dataset) |
| [Community Forensics · commercial set](https://arxiv.org/abs/2411.04125) | LAION (original), COCO and FFHQ (public) | DALL·E 2/3, Ideogram 1/2, Midjourney 5/6, Firefly Image 2/3, FLUX.1 dev/schnell, Imagen 3 | CVPR 2025 | [Evaluation data](https://huggingface.co/datasets/OwensLab/CommunityForensics-Eval) · [Project](https://jespark.net/projects/2024/community_forensics) |
| [Community Forensics · other test models](https://arxiv.org/abs/2411.04125) | RAISE, ImageNet, FFHQ, COCO (original), COCO and FFHQ (public) | Deci Diffusion V2, GALIP, Kandinsky 2.2, LCM-LoRA variants, Kvikontent, Stable Cascade, DF-GAN, HDiT | CVPR 2025 | [Evaluation data](https://huggingface.co/datasets/OwensLab/CommunityForensics-Eval) · [Project](https://jespark.net/projects/2024/community_forensics) |
| [CO-SPYBENCH](https://arxiv.org/abs/2503.18286) | COCO, CC3M, Flickr, TextCaps, SBU | LDM, SD 1.4/1.5/2/2.1/3 Medium, SSD-1B, Tiny-SD, Small-SD, SegMoE-SD, SDXL, SDXL-Turbo, Playground 2/2.5, PixArt-XL, LCM variants, FLUX.1 schnell/dev | CVPR 2025 | [Data](https://huggingface.co/datasets/ruojiruoli/Co-Spy-Bench) · [Code](https://github.com/Megum1/CO-SPY) |
| [DeepfakeJudge-Detect · text-to-image subset](https://arxiv.org/abs/2602.19715) | Open Images V7 | Gemini, Seedream | CVPR 2026 | [Data](https://huggingface.co/datasets/MBZUAI/DeepfakeJudge-Dataset) · [Code](https://github.com/KjAeRsTuIsK/DeepfakeJudge) |
| [FakeXplained](https://proceedings.iclr.cc/paper_files/paper/2026/hash/701ec28790b29a5bc33832b7bdc4c3b6-Abstract-Conference.html) | Unspecified | DALL·E 2/3, DDIM, DDPM, FLUX.1, GLIDE, Midjourney 4/5, SD 1.4/1.5/2.1/3.5, VQDM, BigGAN, GALIP, VQGAN, StyleGAN-XL, PixArt, DiT, VAR, Infinity, MaskGIT, LlamaGen | ICLR 2026 | [Data release](https://github.com/Gennadiyev/mllm-defake#news) · [Earlier preprint](https://arxiv.org/abs/2506.07045) |
| [Projective Geometry](https://arxiv.org/abs/2311.17138) | LSUN, Berkeley DeepDrive, Mapillary Vistas | SDXL, Kandinsky 3, DeepFloyd IF, PixArt-α | CVPR 2024 | [Data](https://huggingface.co/datasets/amitabh3/Projective-Geometry) · [1024 px](https://huggingface.co/datasets/amitabh3/Projective-Geometry-1024) |
| [SID-Set · full synthesis](https://arxiv.org/abs/2412.04292) | Open Images V7 | FLUX with prompts from Flickr30k and COCO | CVPR 2025 | [Data](https://huggingface.co/datasets/saberzl/SID_Set) |
| [SPAI](https://arxiv.org/abs/2411.19417) | ImageNet, COCO, Open Images, FODB, RAISE | GLIDE, SD 1.3/1.4/2/3, SDXL, FLUX, DALL·E 2/3, GigaGAN, Midjourney 5/6.1, Firefly | CVPR 2025 | [Project](https://mever-team.github.io/spai) |
| [SynRIS](https://arxiv.org/abs/2406.08603) | Pre-2021 web photos matched to each generated image by reverse image search | DALL·E 2, DALL·E 3 (LAION Discord), Imagen, Midjourney (Discord), Kandinsky 2/3, PixArt-α, Playground 2.5, SDXL, SDXL-DPO, SegMoE, SSD-1B, Stable Cascade, Segmind-Vega, Würstchen 2 | CVPR 2024 | [Project](https://fake-inversion.github.io/) |
| [Synthetic-Pop](https://arxiv.org/abs/2509.20890) | COCO, LAION-Aesthetics 6.5+ | Openjourney, Proteus 0.3, RealVisXL 4.0, SD 3.5 Medium, SDXL-Turbo, YiffyMix | NeurIPS 2025 | [Data guide](https://github.com/xigua7105/FerretNet/blob/main/docs/tutorial.md) |
| [TRACE](https://arxiv.org/abs/2510.04225) | ImageNet, COCO | GPT-Image-1, Gemini 2.5 Flash Image | CVPR 2026 | — |

### Web collections

Some studies collect “in-the-wild” evaluation samples from social media and AI art communities. These samples can complement generator-specific evaluation sets by representing images selected and shared by users, potentially under generation and processing conditions that differ from those reproduced by researchers.

| Evaluation set | Sources of real images | Generators or sources of generated images | Publication | Resources |
| --- | --- | --- | --- | --- |
| [DRCT-2M-Wild](https://proceedings.mlr.press/v235/chen24ay.html) | Unspecified | Civitai community models and Midjourney images from Discord | ICML 2024 | [Study repository](https://github.com/beibuwandeluori/DRCT) |
| [Chameleon](https://arxiv.org/abs/2406.19435) | Unsplash and other photography sites | ArtStation, Civitai, Liblib. Includes Midjourney, DALL·E 3 and fine-tuned models. Only generated images that both annotators judged to be real were retained. | ICLR 2025 | [Request access](https://github.com/shilinyan99/AIDE#-chameleon) |
| [CO-SPYBENCH · web images](https://arxiv.org/abs/2503.18286) | CC3M | Civitai, DALL·E 3, Instavibe, Lexica, Midjourney 6 | CVPR 2025 | [Data](https://huggingface.co/datasets/ruojiruoli/Co-Spy-Bench) |
| [SynthWildX](https://arxiv.org/abs/2312.00195) | X | DALL·E 3, Firefly and Midjourney images posted on X | CVPR Workshops 2024 | [Download script](https://github.com/grip-unina/ClipBased-SyntheticImageDetection/tree/main/data/synthwildx) |
| [WildRF](https://arxiv.org/abs/2406.09398) | Facebook, Reddit, X | Images from the same platforms. Individual generators are unknown. | arXiv 2024 | [Data](https://github.com/barcavia/RealTime-DeepfakeDetection-in-the-RealWorld#wildrf) |

For tests of internet transmission and re-digitization, see [RRDataset](https://arxiv.org/abs/2509.09172) (ICCV 2025). [Data](https://doi.org/10.5281/zenodo.14963880) · [Code](https://github.com/ChunXiaostudy/RRDataset)

[Back to top](#datasets-for-fully-ai-generated-image-detection)

## Training data

Aligning the semantic content of real and generated training images can reduce opportunities for a detector to exploit object or scene categories as shortcuts. The choice of generator also matters, as traces of JPEG compression can carry over from the generator’s training images to its outputs ([Corvi et al., CVPR Workshops 2023](https://arxiv.org/abs/2304.06408)).

The three groups below illustrate how studies use real images as a reference for choosing what to synthesize. Studies that combine several of these strategies in a single training set may appear under more than one heading.

### Matching object or scene categories

| Study or dataset | Real images | Positive sample construction | Publication | Resources |
| --- | --- | --- | --- | --- |
| [ForenSynths](https://arxiv.org/abs/1912.11035) | LSUN | ProGAN outputs from 20 category-specific models. A common four-class subset uses cars, cats, chairs and horses. | CVPR 2020 | [Data](https://github.com/PeterWang512/CNNDetection#download-the-dataset) |
| [DiffusionForensics](https://arxiv.org/abs/2303.09295) | LSUN bedrooms | Bedroom images from ADM, PNDM, iDDPM or StyleGAN in separate runs. | ICCV 2023 | [Data](https://github.com/ZhendongWang6/DIRE#diffusionforensics-dataset) |
| [GenImage](https://arxiv.org/abs/2306.08571) | ImageNet | One generator per run in the cross-generator protocol. Class names guide synthesis. | NeurIPS 2023 | [Data](https://github.com/GenImage-Dataset/GenImage#dataset) |
| [TRACE](https://arxiv.org/abs/2510.04225) | ImageNet, COCO | GPT-Image-1 and Gemini 2.5 Flash Image together, using class names as prompts for the ImageNet portion. | CVPR 2026 | — |

[Grommelt et al. (ECCV Workshops 2024)](https://arxiv.org/abs/2403.17608) constructed GenImage training subsets to control for differences in JPEG quality and image size between real and generated images. [UnbiasedGenImage](https://www.unbiased-genimage.org) · [Code](https://github.com/gendetection/UnbiasedGenImage)

### Using captions of real images

Captions from image–text datasets or image captioning models can serve directly as prompts. [Leng et al. (CVPR 2026)](https://arxiv.org/abs/2603.24079) also explored adding details about the scene and the attributes of objects.

| Study or dataset | Real images | Positive sample construction | Publication | Resources |
| --- | --- | --- | --- | --- |
| [DE-FAKE](https://arxiv.org/abs/2210.06998) | COCO | Stable Diffusion outputs from COCO captions. | CCS 2023 | [Code](https://github.com/zeyangsha/De-Fake) |
| [DRCT-2M](https://proceedings.mlr.press/v235/chen24ay.html) | COCO | SD 1.4 or SD 2.1 in separate runs with COCO captions. | ICML 2024 | [Data](https://modelscope.cn/datasets/BokingChen/DRCT-2M/files) |
| [Abdullah et al.](https://arxiv.org/abs/2404.16212) | LAION-Aesthetics | Realistic Vision 1.4 outputs from the captions paired with photographs. | IEEE S&P 2024 | [Request access](https://github.com/secml-lab-vt/EvolvingThreat-DeepfakeImageDetect#datasets-and-model-checkpoints) |
| [Community Forensics](https://arxiv.org/abs/2411.04125) | LAION, ImageNet, COCO, Landscapes HQ, Forchheim, VISION, IMD2020 | Outputs from 4,763 text-to-image models, using existing captions or BLIP descriptions. | CVPR 2025 | [Full](https://huggingface.co/datasets/OwensLab/CommunityForensics) · [Small](https://huggingface.co/datasets/OwensLab/CommunityForensics-Small) · [Project](https://jespark.net/projects/2024/community_forensics) · [Code](https://github.com/JeongsooP/Community-Forensics) |
| [X-AIGD](https://arxiv.org/abs/2601.19430) | SA-1B, LAION-Aesthetic, COCO, CC3M | SD 1.4, Realistic Vision, PixArt-α, Lumina-Next and SD 3 outputs from photo descriptions. | ICLR 2026 | [Data](https://huggingface.co/datasets/Coxy7/X-AIGD) |
| [TRACE](https://arxiv.org/abs/2510.04225) | ImageNet, COCO | GPT-Image-1 and Gemini 2.5 Flash Image together, using captions for the COCO portion. | CVPR 2026 | — |

### Using reconstructions and edits

Image-to-image generation, such as reconstruction and inpainting, can make generated images visually and structurally closer to their real counterparts. The resulting images can serve as positive training samples but fall outside the evaluation scope of fully AI-generated image detection because their production involves external source images.

| Study or dataset | Real images | Positive sample construction | Publication | Resources |
| --- | --- | --- | --- | --- |
| [AlignedForensics](https://arxiv.org/abs/2410.11835) | COCO, LSUN | Reconstructions at the source resolution using a latent diffusion autoencoder. | ICLR 2025 | [Project](https://anisundar18.github.io/AlignedForensics/) · [Code](https://github.com/AniSundar18/AlignedForensics) |
| [DRCT](https://proceedings.mlr.press/v235/chen24ay.html) | COCO | SD v1 or v2 reconstructions of both photographs and generated images. | ICML 2024 | [Data](https://modelscope.cn/datasets/BokingChen/DRCT-2M/files) · [Code](https://github.com/beibuwandeluori/DRCT) |
| [DDA](https://arxiv.org/abs/2505.14359) | COCO | SD 2.1 autoencoder reconstructions with high-frequency detail from the photograph and optional JPEG compression. | NeurIPS 2025 | [Code](https://github.com/roy-ch/Dual-Data-Alignment) |
| [B-Free](https://arxiv.org/abs/2412.17671) | COCO | SD 2.1 reconstructions and inpainted images, with and without restoring the original background. | CVPR 2025 | [Data](https://github.com/grip-unina/B-Free/tree/main/training_data) |

## Data augmentation

For a summary of the training augmentations reported for each detector, see the *Image transformations* column of [Table 9 in Appendix A of our survey](https://arxiv.org/pdf/2502.19716v4).

Here we highlight augmentation strategies specifically designed to influence which image properties a detector learns to exploit.

| Study | Training augmentation | Publication | Resources |
| --- | --- | --- | --- |
| [Doloriel and Cheung](https://arxiv.org/abs/2401.06506) | Random masking of Fourier coefficients within a selected frequency band | ICASSP 2024 | [Code](https://github.com/chandlerbing65nm/FakeImageDetection) |
| [SAFE](https://arxiv.org/abs/2408.06741) | Random masking of spatial patches | KDD 2025 | [Code](https://github.com/Ouxiang-Li/SAFE) |
| [FIND](https://arxiv.org/abs/2603.14220) | Copies of real photographs with added Gaussian noise, labeled as *generated* | AAAI 2026 | — |

[Back to top](#datasets-for-fully-ai-generated-image-detection)
