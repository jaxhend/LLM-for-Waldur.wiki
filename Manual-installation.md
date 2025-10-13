### Redis
```
redis-server
```

### Backend
```
cd repo/backend
python -m uv sync
python -m uv run uvicorn app.main:app --reload --port 8000
```

### Ollama worker
```
cd ollama_worker
python ollama_worker.py
```

### LLM
```
ollama serve
```

### Frontend
```
cd repo/frontend
npm install -g yarn
yarn install
yarn run dev
```


### Backend API test
Invoke test:
```
curl -X POST http://127.0.0.1:8000/api/lc/chat/invoke \
  -H "Content-Type: application/json" \
  -d '{"input":"Explain RAG in one sentence."}'
```
Stream test:
```
	curl -N -X POST http://127.0.0.1:8000/api/lc/chat/stream \
  -H "Content-Type: application/json" \
  -d '{"input":"Explain RAG in one sentence."}'
```
Health test:
```
	curl -N -X GET http://127.0.0.1:8000/api/health
```