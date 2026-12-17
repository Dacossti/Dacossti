# Hi, I'm Stave 👋

Master's student in the MVA program at ENS Paris-Saclay.
I'm interested in Optimization and in Probabilistic and Generative Models, and this is where I experiment with them.

[LinkedIn](https://www.linkedin.com/in/stave-icnel-dany-osias/) · [Kaggle](https://www.kaggle.com/staveosias)

---

## 🔬 Selected projects

### Denoising score matching: what does the network actually learn?
*MVA group project, Probabilistic Graphical Models and Deep Generative Models, 2026*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

<p align="center">
  <a href="https://github.com/Dacossti/Denoising-Score-Matching-and-Diffusion-Models/blob/main/poster/poster.pdf"><img src="https://raw.githubusercontent.com/Dacossti/Denoising-Score-Matching-and-Diffusion-Models/main/poster/poster.png" width="600"></a>
</p>

- Showed that, on a finite dataset, the denoising score matching objective is minimised by the score of a Gaussian kernel density estimate, which memorises the training data.
- Showed that trained networks do not reach this minimiser and are **5.7x more accurate** against the true score.
- Compared annealed Langevin dynamics and reverse diffusion samplers on a Gaussian mixture with exact scores, then on handwritten digits.
- Tested DDPM's training objectives: its simplified loss is a reweighted variational bound, and the held-out bound detects memorisation that a Fréchet distance misses.

[Explore the repository →](https://github.com/Dacossti/Denoising-Score-Matching-and-Diffusion-Models)

---

### LLM task planner for robotics
[![Python](https://img.shields.io/badge/python-3.10-blue)](https://www.python.org/)
[![ROS2 Humble](https://img.shields.io/badge/ROS2-Humble-green)](https://docs.ros.org/en/humble/)
[![OpenAI](https://img.shields.io/badge/OpenAI-API-red?logo=openai)](https://platform.openai.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini%20API-orange?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.com/research/gemini)

<p align="center">
  <img src="https://raw.githubusercontent.com/Dacossti/LLM-Task-Planner/main/demo/demo.gif" width="600">
</p>

- Designed a hierarchical LLM planner that maps natural-language instructions to robot action sequences in ROS 2 Humble (Nav2), with OpenAI, Gemini, Hugging Face and OpenRouter backends.
- Built custom Gazebo worlds to test generalization; identified spatial grounding and perception as the main failure modes.

[Explore the repository →](https://github.com/Dacossti/LLM-Task-Planner)

---

### Is there a limit to human lifespan? An extreme value analysis
*Université Grenoble Alpes, 2026*

![R](https://img.shields.io/badge/R-%3E%3D%204.1-blue)
![Shiny](https://img.shields.io/badge/Shiny-Interactive-orange)
![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Graphics-3F4F75)
[![HMD](https://img.shields.io/badge/Data-HMD-5A9BD5)](https://www.mortality.org)
[![HLD](https://img.shields.io/badge/Data-HLD-blueviolet)](https://www.lifetable.de)
[![IDL](https://img.shields.io/badge/Data-IDL-8A2BE2)](https://www.supercentenarians.org)

<p align="center">
  <img src="https://raw.githubusercontent.com/Dacossti/Life-Expectancy-and-Age-Limit/main/demo.gif" width="600">
</p>

- Fitted Generalized Pareto distributions (L-moments) to mortality beyond age 105 and compared them with an adapted Einmahl & Smeets estimator.
- Found a finite upper bound of **125–126 years** (shape parameter ξ ≈ −0.08).
- Built an interactive Shiny app to explore life expectancy trends by country and sex.

[Explore the repository →](https://github.com/Dacossti/Life-Expectancy-and-Age-Limit)

---

### Other work
- [Machine learning and deep learning projects](https://github.com/Dacossti/Machine-Learning-and-Deep-Learning-python-projects): classification, regression and neural network experiments in scikit-learn, TensorFlow and PyTorch.
