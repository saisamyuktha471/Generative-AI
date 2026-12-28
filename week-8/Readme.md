In Week 8, I implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. I learned how attention works using Query, Key, and Value, how attention scores are calculated, and how multiple attention heads capture different relationships between tokens.

How I did it:

Created a Python program using PyTorch.

Implemented Scaled Dot-Product Attention using Query (Q), Key (K), and Value (V).

Calculated attention scores by multiplying Query with the transpose of Key.

Scaled the scores by dividing them by the square root of the key dimension.

Applied softmax to convert scores into attention weights.

Implemented causal masking to prevent the model from looking at future tokens when required.

Created a Multi-Head Attention class using PyTorch's nn.Module.

Generated Query, Key, and Value using linear layers.

Split the input into multiple attention heads and applied attention separately.

Combined all attention heads and applied the final linear projection.

Displayed the attention weights, output tensors, and their shapes.

Commands used:

cd week-8

pip install -r requirements.txt

python main.py
