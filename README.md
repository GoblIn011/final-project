test# IoT Federated IDS Simulator

A Windows desktop application (.exe) that **simulates IoT hardware and attacks** while running **real federated learning, IDS, RAG, and LLM** components trained on real data.

## Architecture Overview

`
┌─────────────────────────────────────────────────────────────────────────────┐
│                         IoT Federated IDS Simulator                         │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   ┌──────────────┐  │
│  │   Home A     │  │   Home B     │  │   Home C     │   │  FL Server   │  │
│  │  (Security)  │  │ (Environment)│  │   (Energy)   │   │  (FedAvg)    │  │
│  ├──────────────┤  ├──────────────┤  ├──────────────┤   ├──────────────┤  │
│  │ 🌡 Temp      │  │ 🏃 Motion    │  │ 🌡 Temp      │   │  Global      │  │
│  │ 💡 Light     │  │ 🔌 Plug      │  │ 💡 Light     │   │  Model       │  │
│  │ 📷 Camera    │  │ 🔒 Lock      │  │ 🏃 Motion    │   │  (v0 → v5)   │  │
│  │ ⬢ Gateway    │  │ ⬢ Gateway    │  │ ⬢ Gateway    │   └──────┬─────┘  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │      │
│         │                 │                 │                   │      │
│         └─────────────────┼─────────────────┘                   │      │
│                           ▼                                     ▼      │
│                  ┌─────────────────────────────────────────────────────┐│
│                  │              RAG + LLM Pipeline                     ││
│                  │  ChromaDB + Nemotron 55B (Teacher)                  ││
│                  │  Nemotron Nano 4-8B (Fine-tuned)                   ││
│                  └─────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘
`

## Key Features

| Component | Technology | Status |
|-----------|------------|--------|
| **Simulation Engine** | Python asyncio, 700ms tick | ✅ Real-time |
| **IDS Models** | PyTorch MLP (11 features, 8 classes) | ✅ Real models |
| **Federated Learning** | Flower (FedAvg), 3 clients, non-IID | ✅ 5 rounds |
| **RAG** | ChromaDB + all-MiniLM-L6-v2 | ✅ 358 docs indexed |
| **LLM** | Nemotron 55B (teacher) → Nemotron Nano (QLoRA) | 🔄 Fine-tuning |
| **Policy Engine** | Allowlist + approval workflow | ✅ Dry-run |
| **Frontend** | React + Electron, WebSocket | ✅ Dark theme |
| **Packaging** | PyInstaller + Electron-builder | 🔄 Build |
