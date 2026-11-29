# Week 8 – Generative AI Skill

## Implement Scaled Dot-Product Attention and Multi-Head Attention Using PyTorch

## 1. Aim

The aim of this practical is to implement **Scaled Dot-Product Attention** and **Multi-Head Attention** from scratch using PyTorch.

These attention mechanisms are important components of Transformer architecture used in Generative AI models.

## 2. Technologies and Libraries Used

- **Python:** Programming language used to implement the attention mechanisms.
- **PyTorch:** Deep learning library used for tensor operations and neural network implementation.
- **Math:** Python's built-in math module used for mathematical calculations.
- **VS Code:** Code editor used to write and execute the Python program.

## 3. Project Folder Structure

The project contains the following files:

```text
week8/
│
├── main.py
├── requirements.txt
└── README.md
```

- `main.py` – Contains the complete Python implementation of Scaled Dot-Product Attention and Multi-Head Attention.
- `requirements.txt` – Contains the required Python library (PyTorch).
- `README.md` – Contains the project description, implementation steps, and expected outputs.

## 4. Implementation Steps

### Step 1: Create the Project Folder

1. Open Visual Studio Code.
2. Create a new folder named `week8`.
3. Open the folder in VS Code.
4. Create two files named `main.py` and `requirements.txt`.

### Step 2: Import Required Libraries

The following libraries are imported in `main.py`:

```python
import torch
import math
import torch.nn as nn
```

- `torch` is used for tensor creation and mathematical operations.
- `math` is used to calculate the square root.
- `torch.nn` is used to create neural network layers.

### Step 3: Implement Scaled Dot-Product Attention

A function named `scaled_dot_product_attention()` is created.

The following operations are performed:

1. Calculate the Query and Key transpose.
2. Multiply Query and Key to calculate attention scores.
3. Scale the scores using the square root of the key dimension.
4. Apply a causal mask if required.
5. Apply the Softmax function to obtain attention weights.
6. Multiply attention weights with Value to generate the final output.

The function returns attention output and attention weights.

### Step 4: Create Query, Key and Value

Random tensors are created using PyTorch:

```python
Q = torch.randn(1, 3, 4)
K = torch.randn(1, 3, 4)
V = torch.randn(1, 3, 4)
```

These tensors represent Query, Key, and Value.

### Step 5: Apply Scaled Dot-Product Attention

The attention function is called using Query, Key, and Value.

The program displays:

- Query Shape
- Key Shape
- Value Shape
- Attention Weights
- Attention Output
- Output Shape

### Step 6: Implement Multi-Head Attention

A class named `MultiHeadAttention` is created using `torch.nn.Module`.

The following operations are performed:

1. Initialize the embedding dimension and number of attention heads.
2. Create linear layers for Query, Key, and Value.
3. Generate Query, Key, and Value from the input embeddings.
4. Split the tensors into multiple attention heads.
5. Apply Scaled Dot-Product Attention to each head.
6. Combine all attention heads.
7. Apply the final linear projection.
8. Return the final output and attention weights.

### Step 7: Test Multi-Head Attention

The following values are used:

```python
embed_dim = 8
num_heads = 2
x = torch.randn(1, 3, embed_dim)
```

The Multi-Head Attention module is initialized and executed using the input embeddings.

### Step 8: Create requirements.txt

The following dependency is added:

```text
torch
```

### Step 9: Install the Required Library

Open the VS Code terminal and execute:

```bash
pip install -r requirements.txt
```

This installs the PyTorch library required to run the program.

### Step 10: Execute the Python Program

Run the following command in the terminal:

```bash
python main.py
```

The program executes both Scaled Dot-Product Attention and Multi-Head Attention.

## 5. Concepts Used

### 1. Query (Q)
Query represents the information a particular token is looking for from other tokens.

### 2. Key (K)
Key represents the information used to match and compare with Query.

### 3. Value (V)
Value contains the information that is used to generate the attention output.

### 4. Softmax
Softmax converts attention scores into attention weights.

### 5. Causal Masking
Causal masking prevents a token from attending to future tokens.

### 6. Multi-Head Attention
Multi-Head Attention allows the model to focus on different parts of the input using multiple attention heads.

### 7. Linear Layers
Linear layers are used to transform the input embeddings into Query, Key, and Value representations.

## 6. Expected Output

After successful execution, the terminal displays two sections.

### A. Scaled Dot-Product Attention

Expected output information:

```text
Scaled Dot-Product Attention
--------------------------------
Query Shape: torch.Size([1, 3, 4])
Key Shape: torch.Size([1, 3, 4])
Value Shape: torch.Size([1, 3, 4])

Attention Weights:
(tensor values)

Attention Output:
(tensor values)

Output Shape: torch.Size([1, 3, 4])
```

### B. Multi-Head Attention

Expected output information:

```text
Multi-Head Attention
--------------------------------
Input Shape: torch.Size([1, 3, 8])
Number of Heads: 2
Attention Weights Shape: torch.Size([1, 2, 3, 3])

Multi-Head Attention Output:
(tensor values)

Output Shape: torch.Size([1, 3, 8])
```

**Note:** The actual tensor values may change every time the program runs because random tensors and randomly initialized linear layers are used.

The output shapes should remain the same.

## 7. Final Result

Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch.

The program calculates attention scores, generates attention weights using Softmax, performs attention operations using Query, Key, and Value, and combines multiple attention heads to produce the final output.

## 8. Conclusion

Through this practical, we learned how attention mechanisms work in Transformer architecture. We implemented Scaled Dot-Product Attention and Multi-Head Attention using PyTorch and understood the role of Query, Key, Value, Softmax, causal masking, and multiple attention heads in Generative AI models.
