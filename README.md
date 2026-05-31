# Azure AI App

A simple Python Flask app demonstrating containerized deployment on Azure.

## Run locally
```bash
pip install -r requirements.txt
python app.py
```

## Docker
```bash
docker build -t azure-ai-app .
docker run -p 8080:8080 azure-ai-app
```
