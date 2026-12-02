FROM python:3.11-slim

WORKDIR /home/app

RUN apt-get update && apt-get install -y --no-install-recommends nano unzip curl \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . /home/app

# PORT et API_URL sont fournis par docker-compose (env_file / environment:)
CMD streamlit run --server.port $PORT app.py
