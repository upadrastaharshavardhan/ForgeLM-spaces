# Deploys ForgeLM's serving layer (forgelm_serve.py) as an always-on
# Hugging Face Space, so it has a permanent public HTTPS URL and no
# longer depends on your own computer being on.
#
# This file expects to sit next to a clone of the ForgeLM repo, i.e.
# your Space's repo layout should look like:
#
#   your-space-repo/
#   ├── Dockerfile              <- this file
#   ├── requirements.txt
#   ├── forgelm_serve.py        <- from github.com/upadrastaharshavardhan/ForgeLM
#   ├── forgelm_train.py        <- (optional, not needed to serve)
#   └── runs/
#       └── v1/
#           └── adapter/        <- your trained LoRA adapter + tokenizer
#
# See README.md in this folder for exact setup steps.

FROM python:3.10-slim

WORKDIR /app

# System deps some transformers/tokenizers builds want at install time
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the ForgeLM server code + your trained adapter into the image.
# (Everything under ./runs, including the adapter, ships inside the
# image — Spaces has no separate persistent volume on the free tier.)
COPY . .

# Hugging Face Spaces (Docker SDK) expects the app to listen on 7860
# and routes external traffic to it automatically over HTTPS.
ENV PORT=7860
EXPOSE 7860

# Adjust --base-model / --adapter / --model-name to match your actual
# trained run if it isn't the default v1 GPT-2 adapter shown above.
CMD ["python", "forgelm_serve.py", \
     "--base-model", "gpt2", \
     "--adapter", "runs/v1/adapter", \
     "--model-name", "ForgeLM-v1", \
     "--port", "7860"]
