# Accessing Claude with API
TAGS: #ClaudeAcademy 
BUILT-ON: [[Building with Claude API]]
ENABLES: 
PREREQUSITIES:

---
# ***Accessing the API***
When building applications with Claude, understanding the complete request lifecycle helps you make better architectural decisions and debug issues more effectively. 
#### ~={yellow}**Five-step request flow**=~:
1. Client Application sends request to User Server
	- User Server contains Claude secret API key required for access.  
2. User Server Anthropic API
	- Use an official SDK (Python, TypeScript, JavaScript, Go, Ruby) or plain HTTP.
	  Required fields:
	    - **API key**: identifies your request
	    - **Model**: e.g. `claude-haiku-4-5`
	    - **Messages**: list containing the user's input
	    - **Max tokens**: cap on generated tokens
3. Claude processes the request
	- Claude processing
		- **Tokenization**: input is split into tokens (words, word parts, symbols).
		- **Embedding**: each token becomes a list of numbers capturing its possible meanings.
		- **Contextualization**: embeddings are refined using surrounding words to pick the likely meaning.
		- **Generation**: an output layer gives next-word probabilities. Claude mixes probability with controlled randomness, appends the chosen word, and repeats.
	- **When generation stops**
		- Max tokens reached
		- End-of-sequence token generated
		- Stop sequence encountered
4. Anthropic API Response passed to User Server
	- **API response contains**
		- **Message**: the generated text
		- **Usage**: input and output token counts
		- **Stop reason**: Indicates if generation ended naturally with End-Of-Sequence or due to exceed allocated number of tokens
5. User Server passes response to Client Application
	- Client application usually displays/utilises the response

![[Message Model.png]]

# ***Environment Set-up***
- Install the necessary dependencies in your Jupyter notebook
- Create a `.env` file in the same directory as your notebook to store your API key securely
- Load the environment variables and create your API client
- The core of making API requests is the `client.messages.create()` function. This function requires three key parameters:
	- **model** - The name of the Claude model you want to use
	- **max_tokens** - A safety limit on response length (not a target)
	- **messages** - The conversation history you're sending to Claude
```bash
pip install anthropic python-dotenv
```

```python
from dotenv import load_dotenv
from anthropic import Anthropic

load_dotenv()

CLIENT = Anthropic()
MODEL = "ANTHROPIC_MODEL"
MAX_TOKENS = NUMBER

def CHAT(MODEL, MAX_TOKENS, *args, 
		SYSTEM_PROMPT=None, TEMPERATURE=0.1, **kwargs
		):
	params = {
		"model": MODEL,
		"max_tokens": MAX_TOKENS,
		"messages":  [
			{"role": "user", "content": "..."},
			{"role": "assistant", "content": "..."},
		], 
		"temperature": TEMPERATURE
	}
	if SYSTEM_PROMPT:
		params["system"] = SYSTEM_PROMPT
	RESPONSE = CLIENT.messages.create(**params)

SYSTEM_MESSAGE = "..."
TEMPERATURE = NUMBER 
RESPONSE = CHAT(MODEL, MAX_TOKENS, SYSTEM_PROMPT=SYSTEM_MESSAGE)

RESPONSE 
# Message(
#     id: STRING IDENTIFIER,
#     content: TextBlock(
#					citation: STRING,
#                   text: STRING,
#                   type: ENUMERATOR ['text' | ]  
#              )
#     model: STRING MODEL NAME,
#     role: 'assistant',
#     stop_reason: ENUMERATOR ['end_turn' | ], 
#     stop_sequence: ENUMERATOR [ None | ], 
#     type: ENUMERATOR ['text'],
#     usage: Usage(
#                   cache_creation_input_tokens: NUMBER,
#                   cache_read_input_tokens: NUMBER,
#                   input_tokens: NUMBER,
#                   output_tokens: NUMBER
#     )
# )
```

~={yellow}***MESSAGES***=~:
Messages represent the conversation between you and Claude, similar to a chat application. There are two types of messages:
- **User messages** - Content to send to Claude
- **Assistant messages** - Responses that Claude generates

~={yellow}***SYSTEM PROMPT***=~:
System prompts are a powerful way to customize Claude response to user input. System prompts shape Claude's tone, style, and approach to match your specific use case.
