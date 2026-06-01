- The basic unit of a language model is token. A token can be a character, a word, or a
- part of a word (like -tion), depending on the model.2

- For example, GPT-4, a model behind ChatGPT, breaks the phrase “I can’t wait to build AI applications” into nine
tokens, as shown in Figure 1-1. Note that in this example, the word “can’t” is broken
into two tokens, can and ’t. You can see how different OpenAI models tokenize text
on the OpenAI website.

![Figure 1-1. An example of how GPT-4 tokenizes a phrase](tokenization.png)

- The process of breaking the original text into tokens is called tokenization. For
GPT-4, an average token is approximately 3⁄4 the length of a word. So, 100 tokens are
approximately 75 words.



![Figure 1-1. An example of how GPT-4 tokenizes a phrase](token_base_on_languages.png)



#### Why do language models use token as their unit instead of word or character? There are three main reasons:
1. Compared to characters, tokens allow the model to break
words into meaningful components. For example, “cooking”
can be broken into “cook” and “ing”, with both components
carrying some meaning of the original word.
2. Because there are fewer unique tokens than unique words, this
reduces the model’s vocabulary size, making the model more
efficient (as discussed in Chapter 2).
3. Tokens also help the model process unknown words. For
instance, a made-up word like “chatgpting” could be split into
“chatgpt” and “ing”, helping the model understand its struc‐
ture. Tokens balance having fewer units than words while
retaining more meaning than individual characters.

#### There are two main types of language models: masked language models and autoregressive language models.

![figure](masked_model_autoregressive_model.png)


A model’s size is typically measured by its number of parameters. A parameter is a vari‐
able within an ML model that is updated through the training process.7
In general,
though this is not always true, the more parameters a model has, the greater its
capacity to learn desired behaviors.

## From Large Language Models to Foundation Models
### Multimodal Models and Foundation Models

#### Why Language Models Need More Than Text

Traditional language models are powerful but limited to processing text.

Humans understand the world through multiple senses, including:

- Vision
- Hearing
- Touch
- Language

To operate effectively in real-world environments, AI systems must be able to process multiple types of data, not just text.

---

#### From LLMs to Foundation Models

Modern models such as:

- GPT-4V
- Claude 3
- Gemini

can understand both text and images.

Some advanced models can also process:

- Videos
- 3D assets
- Protein structures
- Other complex modalities

Because they support multiple data types and can be adapted for many tasks, these systems are better described as **Foundation Models** rather than simply Large Language Models (LLMs).

##### Why "Foundation"?

The term reflects:

1. Their central role as the foundation of AI applications.
2. Their ability to be adapted and extended for many different use cases.

---

#### Traditional AI vs Foundation Models

Historically, AI research was separated by modality.

##### Natural Language Processing (NLP)
Works only with text.

Examples:
- Translation
- Spam detection
- Text classification

##### Computer Vision
Works only with images.

Examples:
- Object detection
- Image classification

##### Audio Processing
Works only with sound.

Examples:
- Speech-to-Text (STT)
- Text-to-Speech (TTS)

Foundation models break these boundaries by handling multiple modalities within a single model.

---

#### Multimodal Models

A model capable of processing more than one type of data is called a **Multimodal Model**.

Examples of supported modalities:

- Text
- Images
- Audio
- Video

##### Large Multimodal Models (LMMs)

Generative multimodal models are often called **Large Multimodal Models (LMMs)**.

Unlike traditional language models that predict the next token using only text, multimodal models generate outputs based on information from multiple modalities simultaneously.

Example:

Text Input + Image Input
          ↓
    Multimodal Model
          ↓
      Next Token

## From Foundation Models to AI Engineering
### The Rise of AI Engineering

AI engineering is the practice of building applications on top of **foundation models** rather than training machine learning models from scratch.

Traditional **ML engineering** focuses on developing and deploying ML models, while **AI engineering** focuses on leveraging powerful existing models such as GPT, Claude, Gemini, and others.

---

#### Why AI Engineering Is Growing Rapidly

##### 1. General-Purpose AI Capabilities

Foundation models can perform a wide variety of tasks:

- Writing emails and reports
- Answering customer requests
- Explaining contracts
- Generating images and videos
- Assisting with coding
- Creating synthetic training data

This dramatically expands the number of applications AI can support and increases demand for AI-powered products.

---

##### 2. Increased AI Investment

The success of ChatGPT triggered massive investment from:

- Venture capital firms
- Enterprises
- Governments

Key observations:

- AI application costs have decreased significantly.
- Goldman Sachs estimated AI investment could reach:
  - **$100 billion in the United States**
  - **$200 billion globally by 2025**
- AI is increasingly viewed as a competitive advantage.
- More S&P 500 companies are mentioning AI in earnings calls than ever before.

---

##### 3. Lower Barrier to Entry

Modern AI is accessible through APIs.

Instead of:

- Training models
- Managing GPUs
- Hosting infrastructure

Developers can simply:

1. Send a request to an API
2. Receive AI-generated output

Benefits:

- Faster development
- Lower infrastructure requirements
- Non-programmers can build AI applications
- AI itself can generate much of the required code

This allows almost anyone to create AI-powered products.

---

#### Who Builds Foundation Models?

Due to the enormous resources required, foundation models are typically developed by:

- Google
- Microsoft
- Meta
- Baidu
- Tencent
- OpenAI
- Anthropic
- Mistral
- Governments and large research organizations

Most companies focus on **adapting and integrating** these models into domain-specific applications rather than building their own foundation models.

---

#### Explosive Growth of AI Engineering

AI engineering has become one of the fastest-growing engineering disciplines.

Evidence includes:

##### Popular AI Engineering Tools

- AutoGPT
- LangChain
- Ollama
- Stable Diffusion Web UI

##### Growing Professional Skills

- Generative AI
- Prompt Engineering
- ChatGPT
- Prompt Crafting

These skills have seen dramatic growth in professional adoption.

---

#### Why Use the Term "AI Engineering"?

The author prefers **AI Engineering** over terms like:

- ML Engineering
- MLOps
- AIOps
- LLMOps

Reasons:

- Foundation-model development differs significantly from traditional ML workflows.
- The focus is on engineering applications around foundation models rather than operational management.
- Surveys of practitioners show that most prefer the term **AI Engineering**.

---

#### Key Takeaway

**AI Engineering = Building applications using existing foundation models.**

Its rapid rise is driven by:

1. **Powerful general-purpose AI capabilities**
2. **Massive industry investment**
3. **Extremely low barriers to development**

As foundation models become more capable and accessible, AI engineering is emerging as one of the most important software disciplines of the modern era.