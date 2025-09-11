 # Backend overview
* **Used technologies and frameworks:** Python, FastAPI, Uvicorn, Pydantic
### Providers/
* Consists of two abstract base methods that enable messages to be sent in a continuous stream or by one block. 
* Providers directory also consists of specific LLM model providers, all of which implement abstract methods independently, depending on the model and need
* Stream and Non-Stream
  * Streaming          data: {"id": "12345", "model": "llama3.2:1b", "delta": " Go", "done": false}
  * Non-streaming      {"model":"llama3.2:1b","content":"Hello!","finish_reason":"stop","usage":null}

### Services/
* Schemas consists of Pydantic models that define API input/output structure (Requests and Responses)

### Role usage
Roles are needed to structure communication with LLM. 
* Roles:
  * "system" -> set the tone and behavior style (e.g {"role": "system", "content": "You are a helpful assistant."})
  * "user" -> real prompts from actual user (e.g {"role": "user", "content": "Hello, what is the capital of Estonia?"}}
  * "assistant" -> previous responses
  * "tool" -> for future testing, can integrate a function call (e.g. DB query or some API)
   

  



