 # Backend overview
### **Used technologies and frameworks:** Python, FastAPI, Uvicorn, LangChain LangServe, Structlog

## Architecture
* **FastAPI app** is the entrypoint (main.py).
* **LangServe** mounts LLM chains at /api/lc/chat.
* **Chains** (defined in app/chains/chat.py) wrap ChatOllama and choose model depending on NODE_ENV.
* **Redis Integration** serves as message broker between LangServe and worker nodes. Workers subscribe to Redis channels, process queued messages, and resturn results back through Redis
* **Middleware**:
  - CORS for frontend requests
  - Request context for per-request IDs and metadata
  - Redis Connection -> Shared across chains for caching responses and task dispatch (pub/sub)
* **Exception handlers**:
  - Validation errors -> 422 JSON + structured log
  - Unhandled exceptions -> 500 JSON + structured log

## LangServe flow
1. Frontend POSTS JSON to /api/lc/chat/invoke or /api/lc/chat/stream.
2. LangServe hands input to Redis Queue
3. Redis Queue assigns task to worker
4. Worker receives message, calls Ollama and produces structured response. Afterwards the result is published back to Redis
5. Responses are returned as either:
   - Single JSON (invoke)
   - SSE (Server-Sent Events) (stream)
6. Logs are emitted in structured JSON (request ID, path, status).


## Logging
* **Structured JSON** via structlog.
* Every log line includes:
  - timestamp
  - level (e.g. "warning", "error")
  - event
  - request_id
  - path
* Errors capture stack traces for easier debugging.
* All output goes to stdout (easier for K8s usage).

## Health
* GET /api/health
   

  



