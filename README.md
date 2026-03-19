---
tags:
- gguf
- llama.cpp
- unsloth

---

# trading-mentor-llama3-GGUF : GGUF

---
tags:
- gguf
- llama.cpp
- unsloth
- trading
- finance
- mentor
- llama-3
---

# Trading Mentor Llama 3.2 (GGUF)

A specialized AI assistant fine-tuned for professional trading support, technical analysis, and risk management. This model is designed to act as a mentor for traders across various markets, including Forex, Crypto, and Stocks.

This model was fine-tuned and converted to GGUF format using [Unsloth](https://github.com/unslothai/unsloth).

## 🚀 Key Features

- **Technical Analysis Assistance**: Explains complex indicators (RSI, MACD, Bollinger Bands) and identifies price action patterns.
- **Risk Management Frameworks**: Provides guidance on position sizing, stop-loss placement, and maintaining a healthy risk-to-reward ratio.
- **Trading Psychology Support**: Helps traders manage emotional discipline, deal with FOMO, and maintain a consistent trading journal.
- **Strategy Development**: Guides users through the process of building, backtesting, and refining trading strategies.
- **Multi-Market Insights**: Knowledgeable about Forex pairs, Cryptocurrencies, and Global Equities.

## 🛠 Technical Specifications

- **Base Model**: [Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct)
- **Quantization**: `Q4_K_M` (4-bit quantization, recommended for balanced performance)
- **Fine-tuning Method**: LoRA (Low-Rank Adaptation) via Unsloth.
- **Parameters**: 3 Billion.
- **Context Window**: 128k tokens.

## 💻 How to Use

### Ollama (Recommended)

1. **Install Ollama**: [ollama.com](https://ollama.com)
2. **Create the Model**: Navigate to this directory and run:
   ```bash
   ollama create trading-mentor -f Modelfile
   ```
3. **Run the Model**:
   ```bash
   ollama run trading-mentor
   ```

### Llama.cpp (CLI)

You can run the model directly with `llama-cli` for quick tests:

```bash
llama-cli -hf kishore601/trading-mentor-llama3-GGUF --jinja -p "Hey! I'm new to trading. Can you explain what a stop-loss is?"
```

## 📥 Download

The model weights are available on Hugging Face:
- [trading-mentor-llama3-GGUF](https://huggingface.co/kishore601/trading-mentor-llama3-GGUF)

## ⚖️ License & Attribution

- **Base Model License**: Meta Llama 3 Community License.
- **Fine-tuning**: Trained 2x faster with [Unsloth](https://github.com/unslothai/unsloth).

[<img src="https://raw.githubusercontent.com/unslothai/unsloth/main/images/unsloth%20made%20with%20love.png" width="200"/>](https://github.com/unslothai/unsloth)
