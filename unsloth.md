What is Unsloth Dynamic Quantization?
Unsloth Dynamic Quantization (UD) is a model quantization technique that reduces the memory footprint of large language models while aiming to preserve as much of their original accuracy as possible. Instead of applying the same quantization precision uniformly across all model weights, it uses different precision levels for different parts of the model, helping retain more precision where it matters most while compressing less sensitive weights more aggressively. This allows models to use less VRAM and storage while maintaining better quality than uniformly quantized alternatives at comparable sizes. Unsloth provides these quantized models in formats such as GGUF, making them compatible with inference tools like llama.cpp and Ollama.


Unsloth Dynamic Quantization Glossary

A reference guide to the naming conventions, quantization families, suffixes, and technical terminology used in Unsloth Dynamic (UD) GGUF quantization.

1. Main Prefixes and Quantization Families
Term	Full Form / Meaning	Explanation
UD	Unsloth Dynamic	Unsloth's dynamic quantization naming prefix.
Q	Quantized	Conventional GGUF quantization family.
IQ	Importance-aware Quantization	Quantization methods that use importance information to allocate precision more effectively.
TQ	Ternary Quantization	A family of low-bit quantization methods using ternary-like representations.
K	K-quant	A family of block-based GGUF quantization formats.
2. Suffixes and Modifiers
Term	Meaning	Explanation
S	Small	Identifies a particular quantization variant.
M	Medium	Identifies another quantization variant.
L	Large	Indicates a larger variant where applicable.
XL	Extra Large	An Unsloth-specific variant designation used in dynamic quantization IDs.
NL	Non-Linear	Refers to a non-linear quantization format, notably IQ4_NL.
XXS	Extra Extra Small	A compact variant in the IQ family.
XS	Extra Small	A compact IQ variant.
0	Format 0	Identifies a particular encoding format, as in TQ1_0.
1	Format 1	Identifies another encoding format where applicable.

Note: S, M, and L do not universally indicate file size. In K-quants, they identify different quantization recipes and precision allocations.

3. Quantization Levels

The number following Q or IQ indicates the approximate quantization bit-width or quantization family level. Actual average bits per weight (bpw) can differ because of scales, metadata, and block structures.

Term	Approximate Bits	General Interpretation
Q2	2-bit	Very aggressive compression
Q3	3-bit	Aggressive compression
Q4	4-bit	Good compression/quality balance
Q5	5-bit	Higher quality
Q6	6-bit	Near-high-quality quantization
Q8	8-bit	High-fidelity quantization
IQ1	~1–2 bpw	Extremely aggressive importance-aware quantization
IQ2	~2–3 bpw	Very aggressive importance-aware quantization
IQ3	~3–4 bpw	Aggressive importance-aware quantization
IQ4	~4–5 bpw	Moderate importance-aware quantization
TQ1	~1.7 bpw	Ternary quantization
TQ2	~2.1 bpw	Higher-bit ternary quantization

bpw = Bits Per Weight.

4. Technical Terminology
Term	Full Form	Explanation
GGUF	GPT-Generated Unified Format	Model file format used by llama.cpp and compatible inference applications.
Tensor	Multidimensional Array	Stores model parameters, such as attention and feed-forward weights.
Weight	Model Parameter	Numerical value learned during model training.
Quantization	—	Reducing the numerical precision used to represent model weights.
Dynamic Quantization	—	Using different quantization formats or precision levels for different model components.
Mixed Quantization	—	Combining multiple quantization formats in one model.
Imatrix	Importance Matrix	Information used to estimate which weights or activations are more sensitive to quantization errors.
Codebook	—	A lookup table containing representative values used by certain quantization schemes.
Block Quantization	—	Quantizing groups of weights together using shared scaling information.
Super-block	—	A larger group containing multiple quantization blocks, with shared metadata.
bpw	Bits Per Weight	Average storage cost per model weight.
KL Divergence	Kullback–Leibler Divergence	Measures how much a quantized model's output distribution differs from its reference distribution.
5. Example: Understanding a Quantization ID

Consider the following quantization ID:

UD-Q4_K_XL

Component	Meaning
UD	Unsloth Dynamic
Q4	4-bit quantization family
K	K-quant format family
XL	Unsloth-specific XL designation

In plain English:

UD-Q4_K_XL identifies an Unsloth Dynamic GGUF quantization variant based on the Q4 K-quant family, with Unsloth's XL designation.

6. Important Distinctions
UD: Unsloth's dynamic quantization naming prefix.
IQ: Importance-aware quantization family.
TQ: Ternary quantization family.
K: Block-based K-quant family.
XL: Unsloth-specific designation, not a standard GGUF quantization suffix.
NL: Non-linear quantization designation.
bpw: Actual average bits required to store each model weight.

The suffixes used by different quantization families are not necessarily interchangeable. Their meanings depend on the underlying quantization format.

7. References
Unsloth Documentation
llama.cpp GitHub Repository
GGUF Format Documentation
llama.cpp Quantization Documentation

This glossary is intended as a quick reference for understanding Unsloth Dynamic quantization IDs and GGUF quantization terminology.
