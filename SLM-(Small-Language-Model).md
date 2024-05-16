# Problem

We know LLM (Large Language Model) is the best. There is a correlation between the size of the model and its capability.
However, big LLM is extremely expensive to run.
Forget about running it on the CSIM server. We do not even have a resource to run GPT-4.
Thus, any cloud LLM provider is losing money to hook you to the service.

Recently (probably a long while), we have been interested in finding a smaller model to achieve a smaller task. 
Thus the Small Language Model (SLM) term is defined.

## Why?

Aside from cost, there are more reasons why this is important

1. **The integration of the Neural Processing Unit in CPU (SoC):** This enables portable devices like laptops and Smartphones to run the Deep Learning model more effectively. The trend from cloud LLM will eventually become finding the balance between Local SLM and cloud LLM
2. **Local mean privacy:** Obviously. 
3. **Accessibility and cost:** These two come together. When the cost of ownership is low, adoption is much more feasible. 
4. **Practicality:** As mentioned above, all cloud LLM providers are losing money today. Offloading the task to a local device makes AI more practical. 

# Objective

- Comparing/Finding good SLM
  - [Tiny but mighty: The Phi-3 small language models with big potential](https://news.microsoft.com/source/features/ai/the-phi-3-small-language-models-with-big-potential/)
  - [Introducing Meta Llama 3: The most capable openly available LLM to date](https://ai.meta.com/blog/meta-llama-3/)
  - ...
- Find a good way to train a certain type of data (document, dialog)
  - Amount of data
  - Preprocessing
  - frame as QA?
  - Can we assess the quality of the dataset so we can estimate the outcome performance
- Finding the good use case of SLM
  - Extractor? Word Recognition? Auto-complete?
  - Some classification? Simple text generation?
  - Summarization? (document, conversation, meeting)
  - Can it even do RAG?
- How to train the SLM or new language support
  - Fine-tuning with a huge dataset
  - Translate the input text to English
  - Mapping/Translating tokenizer from local language to English language (https://arxiv.org/pdf/2311.05741)
  - Knowledge Distillation
- Optimizing memory usage
  - [FlashAttention](https://tridao.me/publications/flash2/flash2.pdf)
  - Quantization (16FP, 8bit, 4bit)?
- Compare not only the accuracy but also the cost of ownership (power usage, latency, server)
- Deploying
  - Do we need to convert the model to ONNX?
  - Laptop with NPU. Mac M1-M3, Windows with new Intel CPU, Relatively new smartphone.
    - [Apple CoreML](https://developer.apple.com/machine-learning/core-ml/)
    - [ONNX](https://onnxruntime.ai)
  - Server with decent CUDA GPU. Nvidia 4060ti?, 
  - Server with decent OpenGL GPU. AMD some Radeon?
- Optimization (speed)
  - [Weight out with block sparsity](https://pytorch.org/blog/speeding-up-vits/?hss_channel=lcp-78618366)

# Budgeting

In the initial discussion, we want the SLM to deploy to _Apple Mac Mini M2_ (or M4 when it comes out).
Thus, the initial budget is allocated for the target machine

# Where to start

- [Learning the estimated capability of the Language model with different sizes](https://learn.deeplearning.ai/courses/getting-started-with-mistral/lesson/4/model-selection)
- [Technical report of Phi-3](https://arxiv.org/pdf/2404.14219)
- [Apple Ajax LLM](https://www.reddit.com/r/ios/comments/1cj77a5/siri_for_ios_18_to_gain_massive_ai_upgrade_via/)
- [LLM in a flash](https://arxiv.org/pdf/2312.11514)
- [Role model paper](https://arxiv.org/pdf/2312.13951)