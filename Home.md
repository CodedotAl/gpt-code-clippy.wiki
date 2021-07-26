# GPT Code Clippy: The Open Source version of GitHub Copilot

<p align="center">
    <br>
    <img src="https://raw.githubusercontent.com/ncoop57/gpt-code-clippy/camera-ready/code_clippy_logo.jpg" width="256"/>
    <br>
    Courtesy of the awesome Aimee Trevett!
<p>

GPT-Code-Clippy (GPT-CC) is a community effort to create an open-source version of [GitHub Copilot](https://copilot.github.com/), an AI pair programmer based on [GPT-3](https://arxiv.org/abs/2005.14165), called [GPT-Codex](https://arxiv.org/abs/2107.03374). GPT-CC is fine-tuned on our [GPT Code Clippy dataset](https://github.com/ncoop57/gpt-code-clippy) sourced from publicly available code on GitHub. It was created to allow researchers to easily study large deep learning models that are trained on code to better understand their abilities and limitations. GPT-CC uses the [GPT-Neo](https://github.com/EleutherAI/gpt-neo) model as the base language model, which has been pretrained on the [Pile](https://pile.eleuther.ai/) dataset and we use the [Causal Language Modelling](https://arxiv.org/pdf/1901.07291v1.pdf) objective to train the model.


<p align="center">
    <br>
    <img src="https://raw.githubusercontent.com/ncoop57/gpt-code-clippy/camera-ready/code-clippy-demo.gif" width="1024"/>
    <br>
    Demo of our VSCode extension in action using one of our GPT-Code Clippy models

<p>


## Our key contributions
* Our self-curated open-source(d) dataset: [`Code Clippy Data`](https://the-eye.eu/public/AI/training_data/code_clippy_data/)
* Open sourced codebase: [`GPT Code Clippy`](https://github.com/ncoop57/gpt-code-clippy)
* Our code-generation [model base](https://github.com/ncoop57/gpt-code-clippy/wiki/Models) with supporting model cards 
* [`VSCode extension`](https://github.com/ncoop57/code-clippy-vscode) and [HuggingFace Space app](https://huggingface.co/spaces/flax-community/code-clippy-problem-solver) for immediate use
> We just added a feature to our demo which takes a screenshot of the code generated via [Carbon](https://carbon.now.sh/) which can be easily shared on social media!
> ![](https://i.imgur.com/r3J92W3_d.webp?maxwidth=760&fidelity=grand)


## How did we do it?
To train our model, we used Huggingface's [Transformers](https://github.com/huggingface/transformers) library and specifically their [Flax](https://github.com/google/flax) API to fine-tune our model on various code datasets including one of our own, which we scraped from GitHub. Please visit our [datasets page](https://github.com/ncoop57/gpt-code-clippy/wiki/Datasets) for more information regarding them. We used the hyperparameters discussed in the [GPT-3 small](https://github.com/EleutherAI/gpt-neo/blob/master/configs/gpt3_small_256.json) configuration from EleutherAI's [GPT-Neo](https://github.com/EleutherAI/gpt-neo) model. Modifying the batch size and learning rate as suggested by people in EleutherAI's discord server when fine-tuning the model. We decided to fine-tune rather than train from scratch since in OpenAI's [GPT-Codex](https://arxiv.org/abs/2107.03374) paper, they report that training from scratch and fine-tuning the model are both equally in performance. However, fine-tuning allowed the model to converge faster than training from scratch. Therefore, all of the versions of our models are fine-tuned.

Our training scripts are based on the Flax Causal Language Modelling script from [here](https://github.com/huggingface/transformers/blob/master/examples/flax/language-modeling/run_clm_flax.py). However, we heavily modified this script to support the GPT3 learning rate scheduler, weights and biases report monitoring, and gradient accumulation since we only had access to TPUv3-8s for training and so large batch sizes (1024-2048) would not fit in memory.

Please visit our [models page](https://github.com/ncoop57/gpt-code-clippy/wiki/Models) to see the models we trained and the results of our fine-tuning.

## Future
<p align="center">
    <br>
    <img src="https://avatars.githubusercontent.com/u/68924597?s=200&v=4" width="128"/>
    <br>
<p>

We are excited to share that we will be joining hands with [Eleuther AI](https://www.eleuther.ai/) to bring this project to the next level! EleutherAI has kindly agreed to provide us with the necessary computing resources to continue developing our project. Our ultimate aim is to not only develop an open-source version of Github's Code Copilot but one which is of comparable performance and ease of use. To that end, we are continually expanding our dataset and developing better models. The following are few action items we aim to tick off in the near future:
* Pretrain the model from scratch with the dataset we have curated from GitHub: This would be quite a straightforward process with the computing resources from Eleuther AI
* Experiment with the use of GPT-J in code generation as recommended by [Evaluating Large Language Models Trained on Code
](https://arxiv.org/pdf/2107.03374.pdf)
* Expand the capabilities of GPT Code Clippy to other languages especially underrepresented ones
* Devising a custom loss function that penalises uncompilable code
* Devise ways to update version and updates to programming languages


## Citations
* Thomas Wolf, et al. "Transformers: State-of-the-Art Natural Language Processing." Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing: System Demonstrations. Association for Computational Linguistics.
* Mark Chen, et al. "Evaluating Large Language Models Trained on Code." (2021).
* Gao, Leo et al. "The Pile: An 800GB Dataset of Diverse Text for Language Modeling". arXiv preprint arXiv:2101.00027. (2020).
* Black, Sid et al. "GPT-Neo: Large Scale Autoregressive Language Modeling with Mesh-Tensorflow" (2021).

## Thank you!
Last but not least, we would like to thank 🤗 Hugging Face for organizing the Flax-Jax Community Week, especially Patrick and Suraj for their fantastic support and ☁️ Google Cloud for providing access to TPUs

