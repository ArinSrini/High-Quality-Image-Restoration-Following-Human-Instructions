# High-Quality Image Restoration Following Human Instructions

**Can a restoration model fix a real phone photo from a plain-English request, even when the photo has several problems at once?**

This project applies and stress-tests **InstructIR** (Conde, Geigle and Timofte, ECCV 2024), an all-in-one image restoration model that takes a free-form instruction ("remove the raindrops", "it's too dark") alongside the image. We reproduced the published pipeline, then took it beyond its benchmark images:
- self-captured phone photos with **compound degradations** (motion blur plus sensor noise plus low light)
- **multi-turn instruction chains**, where the output of one instruction becomes the input to the next

> Course project · Digital Image Processing (BCSE403L), VIT Chennai, Winter 2023–24
> Arindham Srinivasan and Arvind Venkat Ramanan

![Rain removal followed by a retouching instruction](images/results/rain_results.png)

## What We Did

1. **Reproduction.** We set up the pretrained 7-degradation InstructIR checkpoint (NAFNet image backbone plus a sentence-encoder text branch) and re-ran the published demos: deraining, denoising (σ = 50), motion deblurring (GoPro) and low-light enhancement (LOL). Notebook: `Project_Demo.ipynb`.
2. **Instruction chaining.** Instead of one instruction per image, we applied two in sequence. For example, *"remove the raindrops, keep the content intact"* followed by *"make it look stunning, like a professional photo"*. This tests whether the model treats the second request as a new task or degrades an already-clean image.
3. **Out-of-distribution photos.** We captured our own photos on phones in poor conditions: handheld portraits with blur and grain, and a nearly black indoor shot of a laptop screen. We then wrote the instructions the way a non-expert would, often naming two problems in one sentence: *"there is too much noise, remove everything, and the phone was also shaking, stabilise that as well"*. Notebook: `Custom_Demo.ipynb`.
4. **Interactive demo.** A Gradio app (`app.py`) for trying arbitrary images and prompts.

## Results

| Input → instruction 1 → instruction 2 | Observation |
|---|---|
| ![](images/results/building_result.png) | **Heavy noise (σ = 50).** The first instruction removes almost all the noise. The second ("make it look stunning") mainly boosts contrast and saturation instead of inventing detail, which is the safe behaviour for a restoration model. |
| ![](images/results/rain_results.png) | **Rain streaks.** Removed cleanly while keeping the bird and the texture of the rocks. The follow-up instruction lifts exposure and colour. |
| ![](images/results/Custom%20Images/dark.png) | **Own photo, near-black screen.** "Brighten the image, very dark it is" recovers readable on-screen text from an almost black capture, with no reference image. |

**What We Learned**

- **Single instructions generalise well** to our own photos, even though the phrasing was informal and nothing like the benchmark prompts.
- **Compound instructions are the weak spot.** When one sentence named two degradations (noise *and* camera shake), the first pass gave only a mild improvement. A separate follow-up instruction aimed at sharpness produced clearly crisper edges, such as the spectacle frames in our handheld portraits. Turn-by-turn instructions worked better than one combined request.
- **Chaining is stable but not free.** A second "make it professional" pass rarely damages content, but on already-clean inputs it mostly changes tone and colour rather than restoring detail. This matches the model being trained on one instruction per degradation type.

*These are qualitative observations on a small set of images, not a benchmark. Our own photos have no clean reference, so PSNR/SSIM cannot be computed for them.*

## Run It

```bash
pip install -r requirements_gradio.txt
python app.py                 # Gradio demo
jupyter notebook Custom_Demo.ipynb
```

The pretrained weights are in `models/` (`im_instructir-7d.pt`, `lm_instructir-7d.pt`). A GPU is optional, since inference on these image sizes runs on CPU.

## Repository Layout

```
Project_Demo.ipynb      reproduction on the paper's benchmark images + instruction chaining
Custom_Demo.ipynb       our own photos and prompts
app.py, predict.py      Gradio / Cog inference entry points
models/                 InstructIR model code and pretrained 7-degradation weights
text/                   text-encoder wrapper and sample prompts
images/                 inputs; images/results/ holds our outputs
```

## Credits

InstructIR is the work of Marcos V. Conde, Gregor Geigle and Radu Timofte. The model code and pretrained weights in `models/`, `text/`, `app.py`, `predict.py` and `utils.py` come from the [official repository](https://github.com/mv-lab/InstructIR) under the MIT License (see `LICENSE`). Our contributions are the experiments, the custom data, the prompt design and the analysis above.

```bibtex
@inproceedings{conde2024instructir,
  title     = {InstructIR: High-Quality Image Restoration Following Human Instructions},
  author    = {Conde, Marcos V. and Geigle, Gregor and Timofte, Radu},
  booktitle = {European Conference on Computer Vision (ECCV)},
  year      = {2024}
}
```
