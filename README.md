This poster shows the research of new cost-effecitive LLM training.
If you have some questions, please ask me anytime.

# I'll start our presentation, Patch-Level Training for Continual Pre-Training
These days, LLM, such as ChatGPT and Gemini and DeepSeek, is widly used. However, the training costs of LLMs are increasing exponentially. This is a bottleneck in the development of next-generation LLMs and domein-specific LLMs, for example medical LLM and finantial LLM. With this challenge, many researchers are researching method that can reduce training cost while maintaining model quality.

Patch-Level Training is a methoad that can reduce training costs by up to 50% (fifty) in LLM pre-training. In this work, we study whether Patch-Level Training can reduce continual pre-training costs without lose quality. Now we are teaching prior base knowledge.


# Word Embedding and LM Head flip
In more detail, every word has an index number, and we prepare an Embedding matrix where each word's embedding vector is arranged in index order.
And an one-hot vector is a vector where only the element at the index to the word is 1, and all other elements are 0.
By multiplying this matrix with a one-hot vector, you can extract the embedding for a specific word.

By reversing these steps and multiplying the transposed embedding matrix with the output hidden vector.
By the way, what is hidden vector, model is trained to output vector of next words, but it doesn't perform quite as well as expected — it outputs vectors that are similar one.

And we get the probability vector for generating that word—in other words, the next word.
In Patch-Level Training, LLM is trained for increasing the probability of next K-token in patch.

# Experiment
We condact an experiment. We have 2 models based on Llama-3.2-1B, which model is English model and poor at Japanese skills, were continual pre-trained on 20B tokens of mixed Japanese-English text. One model with patch-level training is PLT model. and the other with normal training is TLT model.
We compared 4 models, Base model that is non-trained, PLT model, TLT model, and TLT-EC model that is trained on equal cost to PLT model.

We evaluated on these metrics.
Perplexity how well LLM predicts the next tokens and lower is better.
Accuracy, Fluency, Detail, Relevance, and Overall score from llm-jp-judge, this metrics can evaluate usual daily tasks performance, like translation, writing, and solving math question.
- Accuracy is just how correct.
- Fluency is whether llm's output is natual.
- Detail is whether llm provide enough answer to the question.
- Relevance is whether llm follow instruction
Japanese MT-Bench and MT-Bench is also usual tasks metrics. Japansese MT-Bench is written in Japanese and MT-Bench is in English.
Changing direction, Japanese Semantic Textual Similarity is benchmark that predict how similar 2 input sentences are.

In simple, Perplexity and Fluency for writing skill, JSTS for reading skill, and the others for knowledge and information processing skill.

For Results, in Perplexity PLT model is worse than TLT model, but about the same as TLT-EC model.
in Accuracy, PLT model is much worse than even TLT-EC model, about the same as Base model.
in JMT-Bench PLT model is much worse than even Base model.
however in fluency detail relevance, PLT model is little better than TLT model.
from these results, we found outputs seem fluent but NOT accurate.

So we setup additional metrics, JSTS benchmark that requires only reading skills and predict similaliry score from 1 to 5, not need fluent long outputs.
in JSTS results that score is Pearson correlation coefficient, PLT model is the same as TLT model.
Therefore, we thought lower in performance may be caused by LM Head and generation.


cos類似度: cosine similarity
差分: difference


Do you know how ChatGPT works? It's simple. In 「台湾のご飯は美味しいです」, predict 「美味しい」from 「台湾のご飯は」. repeating this step, LLM generate texts and solving problem.

