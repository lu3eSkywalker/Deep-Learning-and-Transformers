# Deep-Learning-and-Transformers

Overview
--------
This repository contains a collection of Jupyter notebooks exploring deep learning
fundamentals and Transformer model architectures. It is organized into notebooks
for PyTorch basics, Transformer basics, and more advanced Transformer variants
including Byte Pair Encoding (BPE) tokenization and larger parameter models.

Repository Structure
--------------------
/
├── Data/
│   └── star_wars_combined_clean.txt
│       Cleaned Star Wars text corpus used for training/fine-tuning examples.
├── Modern Transformers/
│   ├── Transformer.ipynb
│   │   Base Transformer implementation (encoder-decoder architecture,
│   │   multi-head self-attention, positional encoding, feed-forward layers).
│   ├── Transformer_with_BPE.ipynb
│   │   Transformer trained/tokenized using Byte Pair Encoding (BPE).
│   │   Demonstrates subword tokenization for handling out-of-vocabulary words.
│   └── Transformer_more_parameters.ipynb
│       Larger/deeper Transformer variant with more trainable parameters,
│       useful for comparing capacity and performance against the base model.
├── Pytorch_Basics.ipynb
│   Introduction to PyTorch: tensors, autograd, basic neural network building
│   blocks, and training loops.
└── Transformer_Model_Basics.ipynb
    Walkthrough of a minimal Transformer model from scratch, covering the core
    components before moving to the full implementations above.

Key Concepts Covered
--------------------
- PyTorch tensors and automatic differentiation
- Multi-head self-attention mechanism
- Positional encoding
- Encoder-decoder Transformer architecture
- Byte Pair Encoding (BPE) subword tokenization
- Scaling model parameters (depth/width) and its effect on capacity

How to Use
----------
1. Clone this repository:
       git clone https://github.com/<your-username>/Deep-Learning-and-Transformers.git
2. Open any .ipynb notebook in Jupyter Notebook, JupyterLab, or VS Code.
3. The Data/ folder contains the text corpus referenced by the notebooks.
4. Run cells top-to-bottom; some notebooks may require installing PyTorch and
   tokenizer dependencies (e.g., tokenizers, transformers).

Requirements (suggested)
------------------------
- Python 3.8+
- PyTorch
- Jupyter / JupyterLab
- tokenizers (for BPE notebooks)
- transformers (optional, for reference implementations)

Notes
-----
- All model code is written as educational notebooks, not production-ready code.
- This readme_2.txt is a more detailed companion to readme.txt in the same folder.
- Nothing in this file is committed to the GitHub repository.
