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