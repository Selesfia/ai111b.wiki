# Overview
This project aims to develop a language processing system based on the Transformer model, which can implement English to Chinese and Chinese to English translation. We use the OpenAI GPT-3 API as the core technology and utilize its language generation capabilities through appropriate input and response settings to implement the translation functionality.

The following is a sample Python code for a basic translation engine implementation:
```
import openai

# 設置 OpenAI API 金鑰
openai.api_key = 'YOUR_API_KEY'

def translate_text(input_text, source_language, target_language):
    # 根據翻譯方向和輸入文本的格式設置提示
    prompt = f"Translate from {source_language} to {target_language}: {input_text}\n\n"
    
    # 調用 OpenAI GPT-3 API 進行翻譯
    response = openai.Completion.create(
        engine="text-davinci-003",
        prompt=prompt,
        max_tokens=100,
        n=1,
        stop=None,
        temperature=0.7,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.0
    )
    
    # 提取生成的翻譯結果
    translated_text = response.choices[0].text.strip()
    
    return translated_text
```
The translate_text function in the code above takes input text, translation direction, and language type, and generates a translation using the OpenAI GPT-3 API. You can modify and extend it according to your specific needs.
