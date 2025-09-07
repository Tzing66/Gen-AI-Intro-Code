# Text Generation Playground (TinyLlama)

This project is a **beginner-friendly demo** of generative AI using [Hugging Face Transformers](https://huggingface.co/docs/transformers/index).  
It loads an **instruction-tuned model** (TinyLlama-Chat) and lets you experiment with prompts while adjusting parameters like **temperature**, **top-p**, and **top-k** to see how they affect creativity.  

---

## 📌 Features
- Loads a lightweight, open-source model: `TinyLlama/TinyLlama-1.1B-Chat-v1.0`  
- Supports **Windows CPU/GPU (CUDA)** with automatic device detection  
- Chat-style prompt formatting for instruction-tuned behavior  
- Adjustable parameters to explore creativity vs. determinism  
- Example demos:  
  - Writing an informative paragraph  
  - Suggesting creative ideas for a café  
  - Temperature sweep to compare outputs  

---

## 🚀 Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/text-generation-playground.git
cd text-generation-playground
```

### 2. Install dependencies
```bash
pip install "transformers>=4.43" torch accelerate sentencepiece safetensors
```

### 3. Run the notebook / script
Open the Jupyter notebook or run the Python script:  
```bash
python main.py
```

---

## ⚙️ How It Works
- **Chat formatting**: wraps your text into a *system* + *user* style so the model replies like an assistant.  
- **Generation function**: takes your prompt and produces new text with controllable length & creativity.  
- **Temperature, top-p, top-k**: parameters that balance predictability vs. imagination in the output.  

---

## 📖 Example Output
Prompt:  
```
Write a friendly, informative paragraph about why generative AI is useful in everyday work.
```  
Output:  
```
Generative AI can help with everyday tasks by drafting emails, summarizing notes, or brainstorming ideas...
```

---

## 🌟 Takeaways
1. Instruction-tuned models follow directions better than raw GPT-2.  
2. You can control style/creativity with a few simple parameters.  
3. The setup is clean, portable, and ready to extend into apps like chatbots or writing tools.  
