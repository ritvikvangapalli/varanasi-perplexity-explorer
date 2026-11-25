# Varanasi: The Perplexity Chronicle

An interactive web application exploring language model perplexity and token likelihoods with in-browser **DistilGPT-2** (Transformers.js ONNX inference), themed around the grand cinematic universe of **S. S. Rajamouli** and the timeless ghats of **Varanasi (Kashi)**.

## Features
- **In-Browser Transformer Inference**: Real-time token probability calculations and top-8 predictions using `@huggingface/transformers@3`.
- **Mathematical Perplexity Breakdown**: Step-by-step display of inverse weights $1/P$, token count $N$, and geometric mean perplexity.
- **Cinematic Aesthetic**: Saffron & Agni ember visual identity, custom typography (Cinzel & Yatra One), and dynamic particle canvas.
- **Synthesized Temple Bells & Drone**: Procedural Web Audio API sound effects mimicking authentic brass ghanta and conch drone.
- **Interactive Yajna Sandbox**: Experiment with custom probability distributions and equiprobable states.

## Local Development
Run with any static HTTP server:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.
