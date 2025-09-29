### Backend
```
cd repo/backend
python -m uv sync
python -m uv run uvicorn app.main:app --reload --port 8000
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