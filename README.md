<p align="center">
  <img src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/llscenes.jpg?v=bee463df07d7" width="100%" alt="LLScenes — a collection of editable indoor and outdoor scenes rendered in Blender">
</p>

<p align="center">
  <strong>2,000 editable Blender scenes modeled by coding agents from real-world scans.</strong>
</p>

<p align="center">
  Yuheng&nbsp;Liu<sup>1,4,*</sup> &nbsp; Yuelin&nbsp;Xin<sup>1,4,*</sup> &nbsp; Baihan&nbsp;Yang<sup>2,4</sup> &nbsp; Chen&nbsp;Wang<sup>3,4</sup><br>
  Xin&nbsp;Lin<sup>2,4</sup> &nbsp; Tiexin&nbsp;Li<sup>4</sup> &nbsp; Xinke&nbsp;Li<sup>4</sup>
</p>

<p align="center">
  <sup>1</sup>UC&nbsp;Irvine &nbsp; <sup>2</sup>UC&nbsp;San&nbsp;Diego &nbsp; <sup>3</sup>University&nbsp;of&nbsp;Pennsylvania &nbsp; <sup>4</sup>LLLab<br>
  <sub>* Denotes equal contribution.</sub>
</p>

<p align="center">
  <a href="https://huggingface.co/datasets/lllab/LLScenes"><img src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/button-dataset.svg?v=265e918988c1" alt="Hugging Face"></a>
  &nbsp;
  <a href="https://arxiv.org/abs/2612.34577"><img src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/button-arxiv.svg?v=6c853c2307ec" alt="arXiv"></a>
  &nbsp;
  <a href="https://lllab.org/project/llscenes"><img src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/button-project.svg?v=8e94e298d362" alt="Project Website"></a>
</p>

<h3 align="center">Build With Us</h3>

<p align="center">
  We’d love your help growing LLScenes.<br>
  We plan to update the dataset regularly and expand it to support more research tasks.
</p>

<p align="center">
  To contribute, first join LLLab as an&nbsp;<strong>Explorer</strong>&nbsp;or&nbsp;a&nbsp;<strong>Pathfinder</strong>.<br>
  You can also contact the LLLab team with questions or ideas.
</p>

<p align="center">
  <a href="https://lllab.org/join"><img src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/button-join.svg?v=566158388662" alt="Join Us"></a>
  &nbsp;
  <a href="mailto:contact@lllab.org"><img src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/button-contact.svg?v=ec6940efe545" alt="Contact Us"></a>
</p>

## The dataset

LLScenes brings together **1,000 indoor scenes** from ScanNet++ and **1,000 outdoor scenes** from DL3DV. Each Blender project includes editable meshes, materials, lighting, and the original camera path.

<p align="center">
  <samp>1.4M views · 1.9M mesh parts · 2.4B faces</samp>
</p>

<p align="center">
  <img width="32%" src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/court-base.jpg?v=f4dfe2187006" alt="Original courtyard">
  <img width="32%" src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/court-light2.jpg?v=9a1eae0615d0" alt="Courtyard at dusk with the lanterns lit">
  <img width="32%" src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/court-material.jpg?v=84bae7bd2982" alt="Courtyard with teal paint on the pillars">
  <br>
  <img width="32%" src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/flat-base.jpg?v=2dd52f5900c2" alt="Original dining room">
  <img width="32%" src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/flat-light.jpg?v=c3f9fe0dc1dc" alt="Dining room under warm pendant lighting">
  <img width="32%" src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/flat-material.jpg?v=5a3555b490d8" alt="Dining room with a teal staircase and tabletop">
  <br>
  <sub>Original &nbsp; · &nbsp; Relit &nbsp; · &nbsp; New materials</sub>
</p>

## How we build each scene

1. **Recover the layout.** We use Codex with GPT-6.3 Astra. The agent tracks landmarks across photographs and uses camera poses and occlusion cues to estimate object sizes and positions.
2. **Model in Blender.** The agent writes Python to build meshes, assign materials, and place lights. For a row of windows, a single parameter can control the spacing across the entire façade.
3. **Render and revise.** The agent runs at least two rounds of previews in Blender Cycles. A typical round uses eight original views to check the model against the photographs and three nearby views to spot gaps or floating objects.

We verify the camera pose and focal length at every frame. A human reviewer watches each of the 2,000 rendered sequences alongside the original from start to finish.

## Reconstruction quality

<p align="center">
  <picture>
    <source media="(max-width: 680px)" srcset="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/quality-mobile.png?v=8e875db52282">
    <img width="100%" src="https://llscenes-preview-emikj9gq.dreamycrumb10.chatgpt.site/images/quality.png?v=9eccd6351a72" alt="LLScenes reconstruction quality. ScanNet++ scores are 17.96 dB PSNR, 0.70 SSIM, 0.28 LPIPS, 2.02 cm scan-to-model distance and 77.80% depth agreement within 5 cm. DL3DV scores are 15.35 dB PSNR, 0.41 SSIM, 0.38 LPIPS, 0.31 AbsRel and 33.11° normal error.">
  </picture>
</p>

## Inside a scene

[Request access on Hugging Face](https://huggingface.co/datasets/lllab/LLScenes), then use the `path` field in `scenes.jsonl` to find a scene folder.

```text
scene.blend     Editable Blender scene
model.glb       Static glTF export
track.json      Intrinsics and poses
render_540.mp4  Camera path video
```

Open `scene.blend` to replay the camera path before and after an edit. You can render RGB, depth, surface normals, and object IDs from the same viewpoints.

**Physical simulation.** Some models include pivots for moving parts, such as a door that swings with its handle while the frame stays fixed. To simulate a push, you still need to set the door’s mass, collision shape, and hinge limits. The release does not systematically annotate these properties.

## Citation

If you use LLScenes in your research, please cite our [technical report](https://arxiv.org/abs/2612.34577).

```bibtex
@misc{liu2026llscenes,
  title         = {{LLScenes}: A Dataset of High-Fidelity {3D} Scenes
                   Modeled Agentically from Real-World Scans},
  author        = {Yuheng Liu and Yuelin Xin and Baihan Yang and Chen Wang
                   and Xin Lin and Tiexin Li and Xinke Li},
  year          = {2026},
  eprint        = {2612.34577},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.34577}
}
```

## License

LLScenes is released under the [LLLab Research License 1.0](LICENSE).

<p align="center">
  <a href="https://lllab.org/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://lllab.org/favicon-dark.svg">
    <img src="https://lllab.org/favicon-light.svg" alt="LLLab" width="48" height="48"></picture></a>
</p>
