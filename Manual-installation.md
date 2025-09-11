### Backend
```
cd repo/backend
pyhton3 -m uv sync
python -m uv run uvicorn app.main:app --reload --port 8080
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


### Backend curl test
```
curl -X POST http://127.0.0.1:8080/api/v1/chat -H "Content-Type: application/json" -d "{ \"messages\":[{\"role\":\"system\",\"content\":\"Be concise.\"},{\"role\":\"user\",\"content\":\"Explain RAG in one sentence.\"}], \"model\":\"llama3.2:1b\", \"temperature\":0.3, \"stream\":false }"
```