<!--
**Easton-Yi/Easton-Yi** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
<div align="center">

<h1>Hi, I'm Yiwei (Easton) 👋</h1>

<p>
<img src="https://img.shields.io/badge/ANU-Advanced%20Computing%20%28Honours%29-4a90d9?style=flat-square&labelColor=0d1117" alt="ANU Advanced Computing Honours" />
&nbsp;
<img src="https://img.shields.io/badge/Specialisation-Machine%20Learning-4a90d9?style=flat-square&labelColor=0d1117" alt="Machine Learning" />
</p>
<p>
<a href="mailto:u7878352@anu.edu.au">
  <img src="https://img.shields.io/badge/u7878352%40anu.edu.au-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
</a>
</p>

<p>
<code>generative models</code> &nbsp;·&nbsp;
<code>computer vision</code> &nbsp;·&nbsp;
<code>training & inference optimisation</code>
</p>

</div>

<br>

---

## About

I work on **generative models** and how to make them work better — from improving the quality and diversity of generated images to reducing the memory cost of video generation. I enjoy taking a research question through implementation, experiments, and analysis, and understanding the trade-offs behind the results.

Currently studying **Bachelor of Advanced Computing (Honours)** at the **Australian National University (ANU)**, specialising in **Machine Learning**.

- 🔬 &nbsp;Worked on **inference-time optimisation** for text-to-image **diffusion**.
- 🛠️ &nbsp;Hands-on experience with **diffusion and flow models**, **model training**, and **KV-cache quantisation**.
- 🌱 &nbsp;Exploring **controllable generation** and **spatial and temporal consistency** in visual generative models.

<br>

---

## Projects

<br>

**🎨 &nbsp;Image Generation & Inference-Time Optimisation**

<table>
<tr>
<td width="100%" valign="top">

### [FloorRefine](https://github.com/Easton-Yi/Initial_Noise_Optimization)

**Improving the quality–diversity trade-off in text-to-image diffusion.**

An independent research project combining **diversity-oriented noise design** with **quality-guided refinement**, without retraining the model. Evaluated on **SDXL-Turbo and FLUX.2 Klein**, FloorRefine achieves approximately **43% and 90% higher DreamSim diversity** than white-noise generation, respectively, with predicted preference remaining near baseline levels. Its noise designs also improve predicted preference over stronger pink noise at similar diversity. Compared with the evaluated 149-update DivGen configuration, FloorRefine achieves **higher predicted preference with approximately 85% less optimisation time**. Visual comparisons show broader variation in object design, colour, viewpoint and composition, alongside improved local detail after refinement.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/Diffusion-6e7681?style=flat-square" alt="Diffusion" />
<img src="https://img.shields.io/badge/Inference--Time_Optimisation-6e7681?style=flat-square" alt="Inference-Time Optimisation" />

</td>
</tr>
</table>

<br>

**⚡ &nbsp;Efficient Video Generation**

<table>
<tr>
<td width="100%" valign="top">

### [Quant-VideoGen: Mixed-Bit KV Cache Compression](https://github.com/Easton-Yi/Quant-VideoGen)

**Exploring the memory–quality trade-off in autoregressive video generation.**

A group-project extension of **QuantVideoGen** for **Self-Forcing**, using **INT1/INT2 mixed precision** across temporal KV-cache segments. Adds a **Triton 1-bit quantisation path**, mixed-bit cache storage, and matching dequantisation. The mixed policy reduces average quantised payload precision to as low as **1.5 bits**, with experiments measuring reconstruction fidelity against BF16 outputs using **PSNR, SSIM, and LPIPS**.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/Triton-6e7681?style=flat-square" alt="Triton" />
<img src="https://img.shields.io/badge/KV_Cache_Quantisation-6e7681?style=flat-square" alt="KV Cache Quantisation" />

</td>
</tr>
</table>

<br>

**🌊 &nbsp;Generative Model Training & Sampling**

<table>
<tr>
<td width="100%" valign="top">

### [Flow Matching & MeanFlow](https://github.com/Easton-Yi/COMP4680-8650-Flowmatching)

**Understanding how training objectives and sampling choices shape generation.**

Implemented and trained **flow-based generative models**, comparing **velocity and data prediction** parameterisations and **ODE sampling** methods. Explored **few-step generation and MeanFlow**, analysed training and sampling behaviour, and investigated poor samples from velocity-prediction training through targeted experiments.

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/Flow_Matching-6e7681?style=flat-square" alt="Flow Matching" />
<img src="https://img.shields.io/badge/MeanFlow-6e7681?style=flat-square" alt="MeanFlow" />

</td>
</tr>
</table>

<br>

---

## Tech Stack

<br>

<table>
<tr>
  <td><b>Languages</b></td>
  <td>
    <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square" alt="Java" />
    <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="C" />
  </td>
</tr>
<tr>
  <td><b>ML / AI</b></td>
  <td>
    <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
    <img src="https://img.shields.io/badge/Triton-6e7681?style=flat-square" alt="Triton" />
    <img src="https://img.shields.io/badge/Diffusion-6e7681?style=flat-square" alt="Diffusion" />
    <img src="https://img.shields.io/badge/Flow_Matching-6e7681?style=flat-square" alt="Flow Matching" />
    <img src="https://img.shields.io/badge/Transformers-6e7681?style=flat-square" alt="Transformer Models" />
  </td>
</tr>
<tr>
  <td><b>Development</b></td>
  <td>
    <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
    <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
    <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
  </td>
</tr>
</table>
