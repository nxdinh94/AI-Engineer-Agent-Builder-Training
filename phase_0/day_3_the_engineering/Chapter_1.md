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

# next From Large Language Models to Foundation Models