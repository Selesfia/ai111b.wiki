```
from transformers import MarianMTModel, MarianTokenizer

# Load English-to-Chinese translation model
en2zh_model_name = 'Helsinki-NLP/opus-mt-en-zh'
en2zh_tokenizer = MarianTokenizer.from_pretrained(en2zh_model_name)
en2zh_model = MarianMTModel.from_pretrained(en2zh_model_name)

# Load Chinese-to-English translation model
zh2en_model_name = 'Helsinki-NLP/opus-mt-zh-en'
zh2en_tokenizer = MarianTokenizer.from_pretrained(zh2en_model_name)
zh2en_model = MarianMTModel.from_pretrained(zh2en_model_name)

# Function for English to Chinese translation
def translate_en2zh(text):
    inputs = en2zh_tokenizer(text, return_tensors="pt", padding=True)
    outputs = en2zh_model.generate(**inputs)
    translated_text = en2zh_tokenizer.batch_decode(outputs, skip_special_tokens=True)[0]
    return translated_text

# Function for Chinese to English translation
def translate_zh2en(text):
    inputs = zh2en_tokenizer(text, return_tensors="pt", padding=True)
    outputs = zh2en_model.generate(**inputs)
    translated_text = zh2en_tokenizer.batch_decode(outputs, skip_special_tokens=True)[0]
    return translated_text

# Example usage
english_text = "Hello, how are you?"
chinese_text = "你好，你好吗？"

en2zh_translation = translate_en2zh(english_text)
zh2en_translation = translate_zh2en(chinese_text)

print("English to Chinese:")
print(english_text, "->", en2zh_translation)

print("\nChinese to English:")
print(chinese_text, "->", zh2en_translation)
```
Make sure to install the transformers library using pip install transformers before running this code. The code uses the MarianMTModel and MarianTokenizer classes from the transformers library to load the pre-trained English-to-Chinese and Chinese-to-English translation models. It then defines functions to perform the translations using these models.

The translate_en2zh function takes an English text as input, tokenizes it, generates the translation using the English-to-Chinese model, and decodes the output tokens to obtain the translated Chinese text.

Similarly, the translate_zh2en function takes a Chinese text as input, tokenizes it, generates the translation using the Chinese-to-English model, and decodes the output tokens to obtain the translated English text.

The example usage section demonstrates how to use these translation functions to translate English to Chinese and Chinese to English.

[README](https://github.com/Selesfia/MidTerm)

Ref : ChatGPT, [cuicaihao(GitHub)](https://cuicaihao.com/the-annotated-transformer-english-to-chinese-translator/)