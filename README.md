# Local LLM NPC

<p align="center">
  <img src="https://img.shields.io/badge/HACKATHON-GARAGE_INFERENCE_2026-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/TIER-1_ABSOLUTE_GARAGE-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/MODEL-Gemma_3n_E2B_E4B-blue?style=for-the-badge" />
</p>

<p align="center">
  <em>"Big Ideas. Cheap Models. The constraint is the creativity."</em>
</p>

---

### The weakest model. The smartest engineering. The maximum impact.

A private, offline-first educational NPC that teaches sustainable farming powered by Gemma 3n, running entirely on-device.

Built in 72 hours for the Garage Inference hackathon where smaller models win and engineering is the differentiator.

<p align="center">
  <b>best_project = weakest_possible_model x highest_possible_impact</b>
</p>

---

## The Problem

1.2 billion people depend on agriculture for their livelihoods. Most farming knowledge is passed down orally or locked behind internet-dependent platforms. Cloud AI cannot reach offline villages. API budgets exclude billions. The education gap is massive, and the tools that could close it assume always-on connectivity and $200/month API bills.

**We do not.**

---

## The Model - Tier 1 Absolute Garage

| Model | Parameters | Format | Tier |
|-------|-----------|--------|------|
| Gemma 3n E2B | 2B | Q4_K_M | Tier 1 |
| Gemma 3n E4B | 4B | Q4_K_M | Tier 1 |

We deliberately chose the lowest eligible tier. Gemma 3n is small, runs on CPU, and barely follows instructions out of the box. That is the point -- we engineered around every limitation to make it teach like a real agricultural educator.

---

## The Engineering -- Making a Dumb Model Smart

A Tier 1 model cannot hold coherent conversations on its own. Here is how we bridged the gap:

### Structured Prompt Engineering
The NPC persona is meticulously shaped through npcBackStory.txt -- a detailed system prompt that forces Socratic teaching, practical examples, and garden-context awareness. The model does not think; it follows a script we wrote.

### JSON Schema Enforcement
Every AI response must conform to a strict npcResponseSchema.json. The model does not just return text -- it returns structured signals that drive game mechanics: learning_checkpoint, topic_completed, assessment_question, garden_interaction, and more. We force the output into a shape the application can actually use.

### Validation Layer
ConversationResponseHandler.cs validates every incoming AI response against the schema. Hallucinations, malformed JSON, off-topic tangents -- caught and redirected. The model breaks. Our validation catches it.

### Signal-Driven Architecture
Instead of treating the model as a general conversationalist, we use it as a state machine driver. The model emits typed signals and the game responds with UI updates, progress tracking, and content unlocking. The model is a narrow tool, not a chatbot.

### Multi-Step Conversation Pipeline
- ConversationStarter initializes the interaction with context
- OllamaService communicates with the local Ollama server
- ConversationResponseHandler parses, validates, and routes responses
- ConversationEventHandler triggers game-world events based on parsed signals
- EducationalConversation tracks learning progress, checkpoints, and assessments

Every step is narrow and well-defined -- exactly what small models excel at.

---

## What It Does

Walk into a beautiful garden. Meet Terra, your personal agricultural educator. No internet. No API keys. No cloud.

- Socratic dialogue -- Terra asks questions, you learn by thinking
- Hands-on activities -- Soil testing, plant observation, compost monitoring
- Progress tracking -- Learning checkpoints, topic completions, assessments
- Garden interactions -- The garden responds to what you are learning
- 100% local inference -- Everything runs on your machine via Ollama

---

## Installation -- One Command Setup

```sh
git clone https://github.com/harsh77788/local-llm-npc.git
```

### Prebuilt Binaries

| Platform | Path |
|----------|------|
| Windows | BIN/WINDOWS/local-llm-npc (4.4).exe |
| Linux | BIN/LINUX/local-llm-npc (4.4).x86_64 |

### From Source

```sh
dotnet restore
# Open in Godot 4.4.1 (Mono/C#) then Press Play
```

### Model Setup

```sh
ollama pull gemma3n:e2b   # Tier 1 lightweight
ollama pull gemma3n:e4b   # Tier 1 full
```

Runs on a $500 laptop. Tested on Jetson Orin Nano Super Developer Kit with SSD + 8GB swap.

### Jetson Orin Nano Setup

For resource-constrained devices, the E4B model requires additional swap:

```sh
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
swapon --show
```

Add to /etc/fstab: /swapfile swap swap defaults 0 0

Recommendation: Run Ollama from SSD, not SD card.

Set your Ollama host URL in game settings (e.g., http://localhost:11434).

---

## Architecture

```
Player
  |
  v
ConversationStarter
  |
  v
OllamaService --> Gemma 3n (local CPU)
  |
  v
Structured JSON Response
  |
  v
ConversationResponseHandler (schema validation + routing)
  |
  v
ConversationEventHandler (game signals + UI)
  |
  v
EducationalConversation (progress + assessments)
```

See PROJECT_ARCHITECTURE.md for full component breakdown.

---

## Cost and Performance

| Metric | Value |
|--------|-------|
| API spend | $0.00 |
| GPU spend | $0.00 |
| Inference cost | Free (runs on CPU) |
| Model cost | Free and open-source |
| Total spend | $0.00 |
| Tokens/sec (E2B, CPU) | 8-12 t/s |
| Tokens/sec (E4B, CPU) | 5-8 t/s |
| Response latency | 1-3 seconds |

Zero recurring cost. Zero API dependency. Works offline forever.

---

## Known Failures -- Honest Documentation

Gemma 3n is Tier 1 for a reason. Here is where it still breaks:

| Failure Mode | Mitigation |
|-------------|------------|
| Schema drift - occasionally generates malformed JSON or missing fields | Validation layer catches and retries |
| Repetition loops - repeats the same Socratic question verbatim | History truncation + freshness check |
| Context loss - forgets previous topics after 4-6 exchanges | Shorter context windows + checkpoint restoration |
| Over-enthusiasm - suggests activities impossible in current game state | EventHandler filters against game state |
| Weak on open-ended questions | Prompt engineering redirects to specific sub-questions |
| E4B model loading requires swap on constrained devices | E2B fallback + swap guide |

---

## Hackathon Submission Checklist

- [x] Working Demo -- Prebuilt binaries for Windows and Linux
- [x] Public Repo -- Apache 2.0, fully open-source
- [x] Model Declaration -- gemma3n:e2b / gemma3n:e4b, Tier 1
- [x] Technical Writeup -- This README + PROJECT_ARCHITECTURE.md
- [x] Cost Metrics -- $0.00, full breakdown above
- [x] Known Failures -- Documented with mitigations

---

## Why This Wins

- Tier 1 model delivering a production-quality educational tool -- maximum Wow Gap
- Solves a real problem -- agricultural education in offline regions
- $0 total cost -- accessible to every builder, everywhere
- Runs on a $500 laptop -- no GPU required
- Honest about failures -- real engineering trade-offs documented

---

## Attribution

- Sprites -- Kenney Asset Store (CC0)
- Audio -- Yellowstone National Park Sound Library (Public Domain)
- Inference Engine -- Ollama
- Model -- Gemma 3n by Google (Apache 2.0)
- Game Engine -- Godot 4.4.1 (MIT)

---

<p align="center">
  Built by Raptors Community -- 72 hours -- One dumb model -- Maximum impact
  <br>
  May 1-4, 2026 -- Garage Inference Hackathon
</p>

<p align="center">
  Star on GitHub: https://github.com/harsh77788/local-llm-npc
</p>
