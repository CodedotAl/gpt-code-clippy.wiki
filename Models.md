## GPT-Neo
GPT-Neo is an implementation of model & data-parallel GPT-2 and GPT-3-like models by Eleuther Ai, utilizing Mesh Tensorflow for distributed support and specially designed for TPUs.

## Causal Language Modelling
Causal language modelling is the task of predicting the token following a sequence of tokens. In this situation, the model only attends to the left context (tokens on the left of the mask) (HuggingFace (n.d.)) and thus is useful for generation tasks.

## Gradient Accumulation


![GPT-Neo architecture](https://miro.medium.com/max/6000/0*NWhpHJn3f17fH6ih.png)

## Model base
* To view the model cards please click the links provided in the `Model`column below

|    Model     |    Dataset Used     |   pass@1    |   pass@2    |   pass@5    |   pass@10   |
|     ---      |          ---        | :---------: | :---------: | :---------: | :---------: |
| [gpt-neo-125M](https://huggingface.co/EleutherAI/gpt-neo-125M) | The Pile |    0.12%    |    0.24%    |    0.61%    |    1.22%    |
| [gpt-neo-125M](https://huggingface.co/flax-community/gpt-neo-125M-apps) |    [APPS](https://github.com/hendrycks/apps) (Train)     |    0.06%    |    0.12%    |    0.30%    |    0.61%    |
| [gpt-neo-125M](https://huggingface.co/flax-community/gpt-neo-125M-apps-all)|[APPS](https://github.com/hendrycks/apps) (Train + Test) | TBD... |
| [gpt-neo-1.3B](https://huggingface.co/flax-community/gpt-neo-1.3B-apps)|[APPS](https://github.com/hendrycks/apps) (Train)| TBD... |
| [gpt-neo-1.3B](https://huggingface.co/flax-community/gpt-code-clippy-1.3B-apps-alldata-2) | [APPS](https://github.com/hendrycks/apps) (Train + Test) | Desc... |
| [gpt-neo-125M](https://huggingface.co/flax-community/gpt-neo-125M-code-clippy/tree/1e-4lr-1024bs) |  [Code Clippy Data](https://the-eye.eu/public/AI/training_data/code_clippy_data/code_clippy_dup_data/)   |    0.00%    |    0.00%    |    0.00%    |    0.00%    |
| [gpt-neo-125M](https://huggingface.co/flax-community/gpt-neo-125M-code-clippy-dedup-filtered-no-resize-2048bs) |  [Code Clippy Data (Deduplicated)](https://the-eye.eu/public/AI/training_data/code_clippy_data/code_clippy_dedup_data/)  |    0.00%    |    0.00%    |    0.00%    |    0.00%    |
| [gpt-neo-125M](https://huggingface.co/flax-community/gpt-neo-125M-code-clippy-code-search-all) |  [Code Search Net Challenge](https://huggingface.co/datasets/code_search_net) (All)  |    0.00%    |    0.00%    |    0.00%    |    0.00%    |
| [gpt-neo-125M](https://huggingface.co/flax-community/gpt-neo-125M-code-clippy-code-search-py) |  [Code Search Net Challenge](https://huggingface.co/datasets/code_search_net) (Python)  |    0.00%    |    0.00%    |    0.00%    |    0.00%    |
| [gpt-neo-125M (**trained from scratch**)](https://huggingface.co/flax-community/gpt-neo-125M-code-clippy-dedup-scratch) |  [Code Clippy Data (Deduplicated)](https://the-eye.eu/public/AI/training_data/code_clippy_data/code_clippy_dedup_data/) (All)  |    0.00%    |    0.00%    |    0.00%    |    0.00%    |