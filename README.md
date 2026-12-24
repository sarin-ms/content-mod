# Content Mod

[Try the demo](https://content-mod.sarinms.dev/) · [API docs](https://content-mod.sarinms.dev/api)

Paste a comment to see whether the model flags it as toxic. The app also shows the model's confidence and how long the prediction took.

I fine-tuned DistilBERT on the Jigsaw Toxic Comment dataset and got about 87% F1 on held-out data. A FastAPI backend serves the model to a React frontend.

## Try the API

```bash
curl https://sarin-ms-content-mod.hf.space/predict \
  -H "Content-Type: application/json" \
  -d '{"text":"Thanks for fixing the link!"}'
```

The API accepts 1–1,000 characters per request and allows 10 requests per minute per IP.

## Run locally

Use Python 3.11 and Node.js. From the repo root, start the backend in a virtual environment:

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

In a second terminal, run `cd frontend`, then `npm ci` and `npm run dev`. Open the URL Vite prints.
