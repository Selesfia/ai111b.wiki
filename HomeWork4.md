# Using openai to generate current time
```
import openai
import datetime

# Set OpenAI API key
openai.api_key = 'YOUR_API_KEY'

def get_current_time():
    # Get current time
    current_time = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    return current_time

# Get current time
current_time = get_current_time()

# Pass the current time as a hint to GPT-3 to generate a response
prompt = f"What is the current time? \n\nCurrent time is: {current_time}.\n\n"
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

# Extract the generated response
generated_text = response.choices[0].text.strip()

# output result
print("Generated Response:")
print(generated_text)

```

## Note that when using this code, replace 'YOUR_API_KEY' with your valid OpenAI API key. Also, make sure you have installed the necessary libraries like openai and datetime in your system.
[Reference](https://github.com/ccc111b/py2cs/tree/master/_%E6%9B%B8/AI%E5%AF%A6%E6%88%B0/01-openai)