---
title: ForgeLM Server
emoji: 🔥
colorFrom: red
colorTo: yellow
sdk: docker
app_port: 7860
pinned: false
---

# ForgeLM Server (Hugging Face Space)

This Space runs `forgelm_serve.py` from
[ForgeLM](https://github.com/upadrastaharshavardhan/ForgeLM) as an
always-on, publicly reachable OpenAI-compatible API — no tunnel, no
dependency on your own computer staying on.

Once deployed, your Space's public URL looks like:

```
https://<your-hf-username>-<space-name>.hf.space
```

The API lives under `/v1`, e.g.:

```
https://<your-hf-username>-<space-name>.hf.space/v1/chat/completions
```

That full `/v1` URL is what you put in the Netlify site's
`FORGELM_API_URL` environment variable.

## 1. Set up the Space

1. Go to https://huggingface.co/new-space
2. Pick a name (e.g. `forgelm-server`), set **SDK: Docker**, visibility
   your choice (public is fine — it just serves inference, no secrets
   are baked into the image as long as you leave `FORGELM_API_KEY`
   handling to a separate step, see below).
3. Clone the new empty Space repo locally:
   ```bash
   git clone https://huggingface.co/spaces/<your-username>/forgelm-server
   cd forgelm-server
   ```

## 2. Add the ForgeLM server + your trained adapter

```bash
# Copy this Dockerfile + requirements.txt into the Space repo
cp /path/to/Dockerfile /path/to/requirements.txt .

# Copy forgelm_serve.py from your ForgeLM clone
cp /path/to/ForgeLM/forgelm_serve.py .

# Copy your trained run (adapter + tokenizer) — this is the model itself
mkdir -p runs/v1
cp -r /path/to/ForgeLM/runs/v1/adapter runs/v1/adapter
```

The adapter directory contains real model weight files, which can be
large. If any single file is over 10MB, Hugging Face will ask you to
use Git LFS — just follow the prompt it gives you (`git lfs install`,
`git lfs track "*.bin"` or `*.safetensors`, etc.) before committing.

If your run isn't the default `v1` GPT-2 adapter, edit the `CMD` line
in `Dockerfile` to match your actual `--base-model` / `--adapter` /
`--model-name` values.

## 3. Push

```bash
git add .
git commit -m "Deploy ForgeLM server"
git push
```

The Space will build automatically (watch progress in the "Logs" tab
on the Space's page). First build can take a few minutes since it's
downloading the base model (e.g. GPT-2) plus installing PyTorch and
friends — this happens once and gets cached.

## 4. Point Netlify at it

In your Netlify site's environment variables, set:

```
FORGELM_API_URL=https://<your-hf-username>-<space-name>.hf.space/v1
FORGELM_MODEL=ForgeLM-v1
```

(no `FORGELM_API_KEY` needed unless you add your own auth — see below)
then redeploy the Netlify site.

## Notes

- **Free-tier Spaces sleep after a period of inactivity** and take a bit
  to "wake up" on the next request (the first message after a quiet
  spell will be slow). This is a normal trade-off of the free tier, not
  a bug. If you need it always warm, HF offers paid always-on hardware
  tiers for Spaces.
- **This Space has no built-in authentication** — anyone with the URL
  can call `/v1/chat/completions` directly, bypassing your Netlify site
  entirely, and will consume your Space's free compute quota. If that's
  a concern, add a small API-key check inside `forgelm_serve.py` (or in
  front of it) and set the same value as `FORGELM_API_KEY` in both this
  Space's settings and Netlify's environment variables — `chat.ts`
  already sends it as a Bearer token when present.
- CPU inference on a 124M-parameter GPT-2 adapter is fine on the free
  CPU tier. A larger base model (e.g. TinyLlama) will be noticeably
  slower on free CPU hardware — consider a paid GPU Space tier if you
  move to a bigger model.
