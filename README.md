# 🔥 ForgeLM Spaces

### From a trained language model → hosted API → production-ready AI chat interface

**ForgeLM Spaces** is the deployment ecosystem for **ForgeLM**, designed to make a custom-trained language model accessible through a hosted API and a modern web-based AI interface.

This repository brings together two deployment layers:

* 🤗 **Hugging Face Space** — runs the ForgeLM model and exposes an OpenAI-compatible API.
* 🌐 **Netlify Edition** — provides a modern AI chat interface and securely proxies requests to the ForgeLM API.

The goal is simple:

> **Train your model once. Deploy it as an API. Connect it to a usable AI application.**

---

## 🚀 What is ForgeLM Spaces?

ForgeLM Spaces provides the infrastructure required to move ForgeLM beyond a local development environment.

Instead of running the model only on your own computer, the architecture separates the system into independent layers:

```text
                    ┌─────────────────────────┐
                    │        User Browser     │
                    │                         │
                    │   ForgeLM Chat UI       │
                    └────────────┬────────────┘
                                 │
                                 │ /api/chat
                                 ▼
                    ┌─────────────────────────┐
                    │     Netlify Edge        │
                    │                         │
                    │  • Request validation   │
                    │  • Guardrails           │
                    │  • Rate limiting        │
                    │  • API key forwarding   │
                    │  • SSE streaming        │
                    └────────────┬────────────┘
                                 │
                                 │ HTTPS
                                 │ /v1/chat/completions
                                 ▼
                    ┌─────────────────────────┐
                    │   Hugging Face Space    │
                    │                         │
                    │      ForgeLM Server     │
                    │      Python + Model     │
                    └────────────┬────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │      ForgeLM Model      │
                    │                         │
                    │ Base Model + Adapter    │
                    └─────────────────────────┘
```

This separation allows the model, API layer, and frontend to evolve independently.

---

# 🧠 Architecture

ForgeLM Spaces consists of three primary layers.

## 1. ForgeLM Model

The actual language model and trained adapter live in the ForgeLM ecosystem.

The model can be based on a supported Transformer architecture and enhanced using a trained adapter such as a LoRA adapter.

```text
Base Model
    +
Trained Adapter
    ↓
ForgeLM
```

---

## 2. ForgeLM Server

The ForgeLM serving layer runs as a long-lived Python process.

It loads the model into memory and exposes an OpenAI-compatible API.

Example endpoint:

```text
/v1/chat/completions
```

This makes ForgeLM compatible with applications that understand the OpenAI-style chat completion interface.

---

## 3. Netlify AI Application

The Netlify deployment provides the user-facing application.

The browser communicates with:

```text
/api/chat
```

instead of directly accessing the ForgeLM server.

The Netlify Edge Function then forwards the request to:

```text
/v1/chat/completions
```

on the ForgeLM server.

This keeps the frontend independent from the model hosting infrastructure.

---

# 📦 Repository Structure

```text
ForgeLM-spaces/
│
├── README.md
├── LICENSE
│
├── forgellm-v2-forgelm/
│   │
│   ├── README.md
│   ├── netlify.toml
│   │
│   ├── netlify/
│   │   └── edge-functions/
│   │       └── chat.ts
│   │
│   └── public/
│       ├── index.html
│       ├── app.js
│       └── styles.css
│
└── forgelm-hf-space/
    │
    ├── README.md
    ├── Dockerfile
    └── requirements.txt
```

---

# 🌐 Netlify Edition

Location:

```text
forgellm-v2-forgelm/
```

The Netlify application is the frontend and API gateway for ForgeLM.

## ✨ Features

### 💬 Multiple Conversations

Create, rename, switch between, and delete conversations.

Conversation state is persisted locally in the browser.

---

### 📝 Markdown Support

ForgeLLM responses can be rendered as Markdown, making technical and structured responses easier to read.

---

### 💻 Code Blocks

Code responses support:

* Syntax highlighting
* Dedicated code blocks
* One-click copy functionality

---

### 🛑 Stop Generation

Users can stop an active model response.

The interface also supports keyboard-based cancellation using:

```text
Esc
```

---

### 🔄 Regenerate Response

Regenerate the previous model response without starting an entirely new conversation.

---

### 🎯 Response Styles

ForgeLLM provides three response-style presets:

```text
Precise
Balanced
Creative
```

These map to server-side generation settings without exposing model internals to the user interface.

---

### 🌑 Forge Theme

A dark theme inspired by the ForgeLM identity.

---

### 💧 Quench Theme

A cooler alternative theme inspired by the metalworking concept of quenching.

```text
Forge  → Heat
Quench  → Cool
```

---

### 📱 Responsive Design

The interface includes a collapsible sidebar and responsive behavior for smaller screens.

---

# ⚡ Netlify Edge Function

The main API proxy is:

```text
netlify/edge-functions/chat.ts
```

The Edge Function acts as the bridge between the browser and ForgeLM.

```text
Browser
   │
   │ POST /api/chat
   ▼
Netlify Edge Function
   │
   │ POST /v1/chat/completions
   ▼
ForgeLM Server
```

The function is responsible for tasks such as:

* Request validation
* System/identity guardrails
* API-key forwarding
* Best-effort per-IP rate limiting
* ForgeLM request forwarding
* Server-Sent Events streaming
* Returning the generated response to the browser

---

# 🤗 Hugging Face Deployment

Location:

```text
forgelm-hf-space/
```

This directory contains the deployment configuration required to run the ForgeLM server inside a Docker-based Hugging Face Space.

The Space runs:

```text
forgelm_serve.py
```

and exposes the model through a public HTTPS endpoint.

A deployed Space will generally have a URL similar to:

```text
https://<username>-<space-name>.hf.space
```

The ForgeLM API is exposed below:

```text
https://<username>-<space-name>.hf.space/v1
```

Chat completions are available through:

```text
https://<username>-<space-name>.hf.space/v1/chat/completions
```

---

# 🐳 Docker Architecture

The Hugging Face deployment uses Docker.

The included Docker configuration follows this general structure:

```text
Python 3.10
     │
     ├── PyTorch / Transformers
     │
     ├── ForgeLM serving code
     │
     ├── Base model
     │
     └── Trained adapter
             │
             ▼
       ForgeLM API Server
             │
             ▼
          Port 7860
```

Hugging Face Spaces expects the Docker application to listen on:

```text
7860
```

---

# 🧩 Model Configuration

The default deployment is configured around:

```text
Base Model:  GPT-2
Adapter:     runs/v1/adapter
Model Name:  ForgeLM-v1
Port:        7860
```

These values can be modified in:

```text
forgelm-hf-space/Dockerfile
```

For example:

```dockerfile
CMD ["python", "forgelm_serve.py",
     "--base-model", "gpt2",
     "--adapter", "runs/v1/adapter",
     "--model-name", "ForgeLM-v1",
     "--port", "7860"]
```

If you trained a different ForgeLM configuration, update the corresponding values.

---

# 📁 Hugging Face Space Layout

The deployed Space should contain something similar to:

```text
forgelm-server/
│
├── Dockerfile
├── requirements.txt
├── forgelm_serve.py
│
└── runs/
    └── v1/
        └── adapter/
            ├── adapter_config.json
            ├── adapter_model.*
            └── tokenizer files
```

The adapter directory represents the trained model component used by ForgeLM.

Large model files may require Git LFS when pushed to Hugging Face.

---

# 🔧 Environment Variables

The Netlify application uses server-side environment variables.

## Required

```text
FORGELM_API_URL=https://<username>-<space-name>.hf.space/v1
```

```text
FORGELM_MODEL=ForgeLM-v1
```

## Optional

```text
FORGELM_API_KEY=<your-api-key>
```

The API key is only required if authentication is implemented for the ForgeLM server.

---

# 🔐 Security

Security is an important part of the architecture.

The browser should **never** contain private server credentials.

The frontend communicates only with:

```text
/api/chat
```

The ForgeLM API configuration remains on the server side.

```text
                   ❌ Browser
                  /          \
                 /            \
        API key /              \ Model URL
               /                \
              X                  X

                   ✅ Netlify
                       │
                       │
             Server-side configuration
                       │
                       ▼
                 ForgeLM API
```

This prevents sensitive configuration from being bundled into the frontend JavaScript.

---

# ⚠️ Hugging Face Authentication

The default Hugging Face deployment does not automatically provide authentication for the ForgeLM API.

That means someone who knows the Space URL may potentially call:

```text
/v1/chat/completions
```

directly.

For public experimentation this may be acceptable.

For a production deployment, consider implementing:

* API authentication
* Request quotas
* Rate limiting
* Usage monitoring
* Private infrastructure
* Paid compute
* Network-level controls

The Netlify Edge Function already supports forwarding a configured bearer token when `FORGELM_API_KEY` is present.

---

# 🚀 Deployment Flow

The recommended deployment order is:

```text
1. Train ForgeLM
       │
       ▼
2. Save trained adapter
       │
       ▼
3. Deploy ForgeLM Server
   to Hugging Face
       │
       ▼
4. Obtain public HTTPS API
       │
       ▼
5. Configure Netlify
   environment variables
       │
       ▼
6. Deploy Netlify application
       │
       ▼
7. Open ForgeLM Chat UI
```

---

# 🛠️ Step-by-Step Deployment

## Step 1 — Create Hugging Face Space

Create a new Hugging Face Space using:

```text
SDK: Docker
```

Clone the Space repository locally.

```bash
git clone https://huggingface.co/spaces/<your-username>/<space-name>
cd <space-name>
```

---

## Step 2 — Copy ForgeLM Serving Files

Copy:

```text
Dockerfile
requirements.txt
```

from:

```text
forgelm-hf-space/
```

Then add:

```text
forgelm_serve.py
```

from the ForgeLM project.

---

## Step 3 — Add Your Trained Adapter

Place your trained adapter under:

```text
runs/v1/adapter/
```

Example:

```text
runs/
└── v1/
    └── adapter/
        ├── adapter_config.json
        ├── adapter_model.safetensors
        └── tokenizer files
```

If your training run uses a different directory or model configuration, update the Docker command accordingly.

---

## Step 4 — Push to Hugging Face

```bash
git add .
git commit -m "Deploy ForgeLM server"
git push
```

Hugging Face will automatically build the Docker image and start the Space.

---

## Step 5 — Configure Netlify

Set:

```text
FORGELM_API_URL=https://<username>-<space-name>.hf.space/v1
```

and:

```text
FORGELM_MODEL=ForgeLM-v1
```

If authentication is configured:

```text
FORGELM_API_KEY=<your-api-key>
```

Then redeploy the Netlify application.

---

# 🌐 Netlify Deployment

The Netlify configuration is located at:

```text
forgellm-v2-forgelm/netlify.toml
```

The application publishes:

```text
public/
```

and maps:

```text
/api/chat
```

to the Edge Function:

```text
chat
```

---

## Netlify CLI

Install the CLI:

```bash
npm install -g netlify-cli
```

Initialize the project:

```bash
netlify init
```

Configure the ForgeLM API:

```bash
netlify env:set FORGELM_API_URL https://<username>-<space-name>.hf.space/v1
netlify env:set FORGELM_MODEL ForgeLM-v1
```

Deploy:

```bash
netlify deploy --prod
```

---

# 💻 Local Development

For local testing:

```bash
npm install -g netlify-cli
```

Then run:

```bash
netlify dev
```

The Netlify development environment can run the static application and Edge Function together.

The application can then be tested locally before production deployment.

---

# 🧪 Local ForgeLM Server

You can also run the ForgeLM server locally for development.

The architecture becomes:

```text
Browser
   │
   ▼
Netlify Dev
   │
   ▼
Local ForgeLM Server
   │
   ▼
Local Model
```

A tunnel can optionally expose the local ForgeLM API for testing.

For example:

```bash
cloudflared tunnel --url http://127.0.0.1:8000
```

or:

```bash
ngrok http 8000
```

Then configure:

```text
FORGELM_API_URL=https://<tunnel-url>/v1
```

### ⚠️ Important

A temporary tunnel is suitable for development and experimentation only.

If your computer or tunnel stops:

```text
Netlify → ❌ ForgeLM unavailable
```

For a publicly accessible deployment, use a persistent hosted ForgeLM server.

---

# ⚡ Performance Considerations

The default configuration is designed around a relatively small GPT-2-based model.

CPU inference can be practical for smaller models, but performance depends on:

* Model size
* CPU resources
* Memory
* Number of concurrent users
* Response length
* Generation parameters

Larger models may require:

```text
More RAM
+
More CPU
+
GPU acceleration
```

For production-scale workloads, evaluate the appropriate Hugging Face hardware tier or another dedicated inference environment.

---

# 😴 Hugging Face Free-Tier Behavior

Free Hugging Face Spaces may sleep after inactivity.

Therefore, after a period without requests:

```text
User request
     │
     ▼
Space sleeping
     │
     ▼
Space wakes up
     │
     ▼
Model loads
     │
     ▼
Response
```

The first request can therefore take significantly longer.

This is expected behavior rather than necessarily an application failure.

---

# 🔄 Independent Deployment

One of the main advantages of this architecture is that each layer can be changed independently.

For example:

```text
                 ┌───────────────┐
                 │   ForgeLM     │
                 │     Model     │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │  API Server   │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ Netlify Proxy │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │   Web UI      │
                 └───────────────┘
```

You can:

* Retrain the model
* Replace the adapter
* Change the base model
* Move the API server
* Redesign the frontend
* Change response styles
* Add authentication

without requiring the entire system to be rebuilt as one application.

---

# 🎯 Design Philosophy

ForgeLM Spaces follows a simple architecture principle:

> **Keep the model where compute belongs, keep the interface where users belong, and connect them through a clean API boundary.**

This gives ForgeLM a path from:

```text
Research
   ↓
Training
   ↓
Model
   ↓
Inference Server
   ↓
Hosted API
   ↓
AI Application
   ↓
End User
```

---

# 🧱 Technology Stack

| Layer            | Technology                    |
| ---------------- | ----------------------------- |
| Language Model   | ForgeLM                       |
| Base Model       | GPT-2 by default              |
| Fine-tuning      | Adapter / LoRA-based workflow |
| Model Serving    | Python / ForgeLM server       |
| API              | OpenAI-compatible API         |
| Model Hosting    | Hugging Face Spaces           |
| Containerization | Docker                        |
| Frontend         | HTML / CSS / JavaScript       |
| Edge Layer       | Netlify Edge Functions        |
| Streaming        | Server-Sent Events            |
| Deployment       | Netlify + Hugging Face        |

---

# 📊 Request Lifecycle

A normal chat request follows this path:

```text
User enters message
        │
        ▼
Frontend creates chat request
        │
        ▼
POST /api/chat
        │
        ▼
Netlify Edge Function
        │
        ├── Validate request
        ├── Apply guardrails
        ├── Apply rate limiting
        └── Forward request
        │
        ▼
ForgeLM /v1/chat/completions
        │
        ▼
Model inference
        │
        ▼
Streaming response
        │
        ▼
Netlify Edge Function
        │
        ▼
Browser
        │
        ▼
Rendered AI response
```

---

# 🔮 Future Possibilities

ForgeLM Spaces can serve as the foundation for additional capabilities such as:

* 🔑 User authentication
* 👥 Multi-user accounts
* 📊 Usage analytics
* 💾 Server-side conversation storage
* 🧠 Long-term memory
* 📚 RAG integration
* 🔌 Tool calling
* 🤖 AI agents
* 🧪 Model evaluation
* 📈 Inference monitoring
* ⚡ GPU-backed inference
* 🛡️ Advanced API security
* 💰 Usage-based quotas
* 🌍 Multi-region model serving

---

# 🔗 Related Project

ForgeLM Spaces is the deployment companion for the main ForgeLM project.

### ForgeLM

```text
https://github.com/upadrastaharshavardhan/ForgeLM
```

The main ForgeLM repository contains the core model/training/serving implementation.

This repository focuses on:

```text
Deployment
+
Hosting
+
API Exposure
+
Web Application
```

---

# 👨‍💻 Author

## Upadrasta Harsha Vardhan

AI Automation Engineer and developer focused on:

* Artificial Intelligence
* Large Language Models
* AI Agents
* Quality Engineering
* Test Automation
* Developer Tools
* AI-powered Automation

ForgeLM is part of an ongoing effort to build practical AI systems that bridge research, engineering, automation, and real-world applications.

---

# ⭐ Support the Project

If ForgeLM or ForgeLM Spaces is useful to you:

* ⭐ Star the repository
* 🍴 Fork the project
* 🐛 Report issues
* 💡 Suggest improvements
* 🔧 Submit pull requests
* 📢 Share the project

Every contribution helps improve the project.

---

# 📄 License

This project is distributed under the license included in:

```text
LICENSE
```

Please review the license before using or redistributing the project.

---

<p align="center">

### 🔥 ForgeLM Spaces

**From trained model → hosted API → usable AI application.**

Built by **Upadrasta Harsha Vardhan**

</p>
