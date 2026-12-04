
FROM python:3.10-slim

WORKDIR /app

ENV PYTHONUNBUFFERED=1
ENV MOCK_LLM=1

# Install PyTorch's standard dependencies from PyPI
RUN python -m pip install --no-cache-dir --upgrade pip \
    && python -m pip install --no-cache-dir \
       --index-url https://pypi.org/simple \
       filelock typing-extensions setuptools sympy networkx jinja2 fsspec

# Install CPU-only PyTorch without downloading dependencies again
RUN python -m pip install --no-cache-dir --no-deps \
    --index-url https://download.pytorch.org/whl/cpu \
    torch==2.14.1+cpu

# Install application dependencies
COPY requirements.txt .

RUN python -m pip install --no-cache-dir \
    --index-url https://pypi.org/simple \
    -r requirements.txt

COPY . .

# Build the policy database inside the Docker image
RUN python ingest.py

EXPOSE 7860

CMD ["sh", "-c", "python -m uvicorn main:app --host 0.0.0.0 --port ${PORT:-7860}"]
