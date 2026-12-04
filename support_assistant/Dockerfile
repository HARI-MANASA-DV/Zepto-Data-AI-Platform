
FROM python:3.10-slim

WORKDIR /app

ENV PYTHONUNBUFFERED=1
ENV MOCK_LLM=1

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Build the policy database inside the Docker image
RUN python ingest.py

EXPOSE 7860

CMD ["sh", "-c", "python -m uvicorn main:app --host 0.0.0.0 --port ${PORT:-7860}"]
