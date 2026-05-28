## Understanding Large Language Models
### 1.1 What is an LLM?

A Large Language Model (LLM) is a type of neural network designed to understand and generate human-like text. It is trained on massive amounts of text data, often collected from large portions of the internet.

The word “large” refers to:

    - The enormous amount of training data
    - The huge number of parameters (weights inside the neural network), often billions
LLMs are mainly trained using a simple task called next-word prediction — predicting the next word in a sentence. Surprisingly, this simple training objective enables models to learn language structure, context, and relationships very effectively.

LLMs are built using a special neural network architecture called the transformer, which allows the model to focus on important parts of the input text when generating predictions. This makes them very powerful for handling human language.

Because LLMs generate content, they are considered a form of Generative AI (GenAI).

## 1.2 Applications of LLMs
LLMs can be used to build advanced chatbots and virtual assistants like ChatGPT or Gemini. They can answer questions, support search engines, and help users interact with information more naturally.

They are also useful for knowledge retrieval in specialized fields such as medicine and law. For example, they can search through large document collections, summarize long texts, and answer technical questions.

Overall, LLMs are powerful for almost any task involving understanding or generating text, such as:

- Question answering
- Summarization
- Translation
- Document analysis
- Conversational assistants

The book will focus on explaining how LLMs work from the ground up by building one step by step, especially an LLM that can generate text and perform tasks similar to ChatGPT.


## 1.3 Stages of building and using LLMs

- Learn their strengths and limitations
- Gain the knowledge needed to train or customize models for specific tasks

Custom-built LLMs often perform better than general-purpose models like ChatGPT when specialized for a certain domain.

Examples:
- BloombergGPT for finance
- Medical LLMs for healthcare question answering

---

### Two Main Stages of Building an LLM

#### 1. Pretraining

Pretraining is the first stage where the model learns general language patterns from a massive amount of raw text (unlabeled text).

The model is trained using **next-word prediction**.

Example:

Input:
"The weather today is ..."

Task:
Predict the next word.

The result is a **base/foundation model** with broad language understanding.

Example:
- GPT-3

Capabilities of pretrained models:
- Text completion
- Few-shot learning
- Basic reasoning abilities

---

#### 2. Finetuning

After pretraining, the model is trained further on smaller, task-specific labeled datasets.

This improves performance for specialized applications.

---

### Types of Finetuning

#### Instruction Finetuning

Dataset contains:
- Instructions/questions
- Correct answers

Example:

Instruction:
"Translate this sentence into French."

Answer:
Correct French translation.

Purpose:
- Make the model behave like an AI assistant
- Improve conversational abilities
- Follow user instructions accurately


## 1.4 Using LLMs for different tasks

---

### Structure of the Transformer

The transformer consists of two main parts:

1. **Encoder**
2. **Decoder**

#### Encoder

The encoder:
- Processes the input text
- Converts it into numerical representations called vectors or embeddings
- Captures contextual meaning of the text

Example:
Input:
"This is an example"

The encoder transforms this sentence into contextual vector representations.

---

#### Decoder

The decoder:
- Uses the encoder’s vectors
- Generates output text word by word

Example:
Input translation:
"Das ist ein ..."

The decoder predicts the next word:
"Beispiel"

---

### Self-Attention Mechanism

A key innovation in transformers is the **self-attention mechanism**.

Self-attention allows the model to:
- Focus on important words in a sentence
- Understand relationships between words
- Capture long-range dependencies
- Generate more coherent outputs

This is one of the main reasons transformers became so powerful for language tasks.

---

### Variants of Transformer Models

Two major transformer-based model families are:

1. **BERT**
2. **GPT**

---

#### BERT

BERT stands for:

**Bidirectional Encoder Representations from Transformers**

BERT mainly uses the **encoder** part of the transformer.

## Training Method

BERT is trained using:
- **Masked word prediction**

Example:

Input:
"The cat sat on the [MASK]."

Task:
Predict the missing word.

---

## BERT Strengths

BERT is especially strong at:
- Text classification
- Sentiment analysis
- Document categorization
- Toxic content detection

Example:
- Twitter uses BERT-like systems for toxic content moderation.

---

#### GPT

GPT stands for:

**Generative Pretrained Transformer**

GPT mainly uses the **decoder** part of the transformer.

---

## GPT Strengths

GPT is designed for:
- Text generation
- Text completion
- Translation
- Summarization
- Fiction writing
- Code generation

---

# Zero-Shot and Few-Shot Learning

GPT models can perform tasks without retraining.

## Zero-Shot Learning

The model solves a task:
- Without examples

Example:
"Translate this sentence into French."

---

## Few-Shot Learning

The model learns from:
- A few examples provided in the prompt

Example:

English: Hello
French: Bonjour

English: Thank you
French:

The model predicts:
"Merci"

---

# Transformers vs LLMs

The terms "transformers" and "LLMs" are often used together, but they are not identical.

## Important Differences

### Not all transformers are LLMs
Transformers can also be used in:
- Computer vision
- Image processing

### Not all LLMs are transformers
Some LLMs use:
- Recurrent architectures
- Convolutional architectures

## 1.5 Utilizing large datasets
Large Language Models (LLMs) like GPT and BERT are pretrained on massive and diverse text datasets from sources such as websites, books, Reddit links, and Wikipedia. GPT-3, for example, used a sampled subset of about **300 billion tokens** from datasets including CommonCrawl, WebText2, Books, and Wikipedia.

This large-scale training helps models learn:
- Language structure and grammar
- Context and meaning
- General knowledge
- Ability to perform many tasks

The training process has two stages:

1. **Pretraining**  
   The model learns general language patterns from huge datasets. This stage is extremely expensive and resource-intensive.

2. **Finetuning**  
   The pretrained model is adapted to specific tasks using smaller datasets, requiring much less computation.

Because pretrained models can be reused for many applications, they are also called **foundation models** or **base models**.


## 1.6 A closer look at the GPT architecture
GPT stands for **Generative Pretrained Transformer**, introduced by OpenAI in 2018. GPT-3 is a much larger version trained on more data, and ChatGPT was created by finetuning GPT-3 with instruction-based training.

GPT models are mainly trained using a simple task called **next-word prediction**:
- The model predicts the next word based on previous words.
- This is a form of **self-supervised learning**, because the training labels are generated automatically from the text itself.

Unlike the original Transformer architecture, GPT only uses the **decoder** part of the transformer. It generates text from left to right, one word at a time, making it an **autoregressive model**.

Key characteristics of GPT:
- Uses decoder-only transformer architecture
- Predicts text sequentially
- Learns from massive unlabeled datasets
- Large scale (GPT-3 has 96 layers and 175 billion parameters)

Although GPT is trained mainly for next-word prediction, it can also perform many other tasks such as:
- Translation
- Text classification
- Spelling correction
- Question answering

These unexpected abilities are called **emergent behaviors**, meaning the model learns capabilities that it was not explicitly trained for through exposure to large and diverse datasets.

## 1.7 Building a large language model

This chapter introduced the foundations of Large Language Models (LLMs) and outlined the process of building a GPT-like model from scratch in three stages:

![figure](./the_stages_of_building_LLMs.png)

1. **Understanding Core Components**  
   Learn data preprocessing and implement the attention mechanism, which is the core of modern LLMs.

2. **Pretraining a GPT-like Model**  
   Build and train a small GPT-style model capable of generating text, while also learning how to evaluate LLM performance. Since full-scale pretraining is extremely expensive, the book focuses on smaller educational examples and using pretrained open-source weights.

3. **Finetuning for Real Tasks**  
   Adapt a pretrained model to perform practical tasks such as:
   - Answering questions
   - Following instructions
   - Text classification

Overall, the book focuses on understanding how GPT-style LLMs work by implementing the architecture, training process, and finetuning pipeline step by step.



## 1.8 Summary
- LLMs have transformed the field of natural language processing, which
previously mostly relied on explicit rule-based systems and simpler statistical methods. 
The advent of LLMs introduced new deep learning-
driven approaches that led to advancements in understanding, generating, and translating human language.
- Modern LLMs are trained in two main steps.
- First, they are pretrained on a large corpus of unlabeled text by using the
prediction of the next word in a sentence as a "label."
- Then, they are finetuned on a smaller, labeled target dataset to follow
instructions or perform classification tasks.
- LLMs are based on the transformer architecture. The key idea of the
transformer architecture is an attention mechanism that gives the LLM
selective access to the whole input sequence when generating the output
one word at a time.
- The original transformer architecture consists of an encoder for parsing
text and a decoder for generating text.
- LLMs for generating text and following instructions, such as GPT-3 and
ChatGPT, only implement decoder modules, simplifying the
architecture.
- Large datasets consisting of billions of words are essential for
pretraining LLMs. In this book, we will implement and train LLMs on
small datasets for educational purposes but also see how we can load
openly available model weights.
- While the general pretraining task for GPT-like models is to predict the
next word in a sentence, these LLMs exhibit "emergent" properties such
as capabilities to classify, translate, or summarize texts.
- Once an LLM is pretrained, the resulting foundation model can be
finetuned more efficiently for various downstream tasks.
- LLMs finetuned on custom datasets can outperform general LLMs on
specific tasks.