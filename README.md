# Toronto Guide Chatbot (built from scratch)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Annakhani-DDS/toronto-guide-chatbot/blob/main/Toronto_Guide_Chatbot.ipynb)

A retrieval-based chatbot that answers newcomer questions about Toronto (getting around, food, places to visit, rentals) using classic NLP with no large language model.

## How it works

1. **Pre-processing:** tokenise, lower-case, remove stop words, lemmatise (NLTK).
2. **Intent matching:** TF-IDF vectors and cosine similarity match the user's message to the closest intent.
3. **Spell correction:** `difflib` fixes typos such as *restaurnt* before matching.
4. **Fallback:** if nothing is similar enough, the bot says what it can help with instead of guessing.

## Example

```
You: where can I eat cheap food?
Bot: [food] Try St. Lawrence Market for local food, Kensington Market and Chinatown on Spadina for cheap eats ...
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Toronto_Guide_Chatbot.ipynb
```

To chat, remove the `#` before `chat()` in the last cell and type **bye** to stop.

**Possible next steps:** more intents and example phrases, sentence embeddings instead of TF-IDF, and a simple web interface.

---
Course project, Machine Learning II, George Brown Polytechnic (Fall 2026). Author: Farideh (Anna) Khani, DDS.
