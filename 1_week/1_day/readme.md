Day 1: The Anatomy of Attention

At the core of every LLM (Llama, GPT, Claude) is a single mathematical breakthrough: Self-Attention.

Before Transformers, AI processed text like a human reading a scroll (left to right, one word at a time). Transformers process text like a human looking at a map (all at once).

The Math: The Scaled Dot-Product Attention

The model uses three matrices—Query (Q), Key (K), and Value (V)—to decide which words in a sentence "matter" to each other.

![Attention](./images/Attention_all_you_need.png)


Q (Query): "What am I looking for?"

K (Key): "What information do I have?"

V (Value): "The actual content/meaning."

squareroot of dk (the denomiator value from above pic): A scaling factor to prevent the math from exploding.

Key Concepts for Today

Neural Network Foundations: Understanding how "Weights" and "Biases" act as the synaptic connections of the model.

Attention Mechanisms: How the model focuses on "Server" and "Crashed" while ignoring "The" and "Is."

Positional Encodings: Since Transformers see all words at once, they need a "coordinate system" to know that "Dog bites Man" is different from "Man bites Dog."

The KV-Cache (Architect's Secret): In your Python sprint, you learned about efficiency. The KV-Cache is how the model "remembers" previous tokens so it doesn't have to re-calculate the entire sentence for every new word.