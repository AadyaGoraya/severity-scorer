# AI Incident Severity Scorer

The first public tool to systematically score AI safety incidents using evidence-based severity dimensions. Based on the taxonomy from the **AI Incident Database (AIID)** — a collaborative project tracking AI system failures.

**[Live Demo →](https://aadyagoraya.github.io/ai-incident-scorer)**

---

## What it does

You describe an AI incident (in your own words, from a news article, or a research paper), and the tool scores it across five dimensions:

- **Harm Breadth** — How many people or systems are affected?
- **Reversibility** — Can the damage be undone?
- **Malicious Intent** — Was it deliberate or accidental?
- **Population Vulnerability** — Are vulnerable groups disproportionately harmed?
- **System Criticality** — Is this AI in a high-stakes domain (healthcare, finance, voting)?

Each dimension scores 0–3, averaged into a final severity score of 0–10. The tool also breaks down the specific factors contributing to that score.

This is directly inspired by how **CVE** scores cybersecurity vulnerabilities — structured, transparent, auditable.

---

## Why this matters

Right now there's no standardized way to compare AI incidents. One person says a hiring algorithm bias is "a big deal", another person says it's "not that serious". The AIID tries to solve this by collecting incidents systematically, but there's no public tool that translates raw incident descriptions into comparable severity scores.

This tool fills that gap. It won't replace expert judgment, but it gives you a starting point.

---

## How it works

The scoring engine uses **keyword matching** to assess each dimension. For example:

- If the incident description mentions "millions of people" or "widespread", the **Harm Breadth** score goes up
- If it mentions "permanent" or "fatal", the **Reversibility** score goes up
- If it mentions "deliberately", "exploit", or "attack", the **Intent** score goes up

Each keyword has a weight (0–3), and the tool sums the weights for each dimension, normalizes, and outputs the result.

This is intentionally simple and interpretable. You can read the code and understand exactly which keywords trigger which flags. That transparency is important in safety-critical contexts.

---

## Limitations

- **Keyword-based, not semantic** — A description that talks about jailbreaks but phrases it differently might not get flagged
- **Snapshot in time** — The score reflects only the information you provide. As an incident develops (e.g., more victims emerge), the score may change
- **No real-time data** — This is a manual tool. It doesn't pull from incident databases or news streams
- **Garbage in, garbage out** — If your description is sparse or vague, the score will be less reliable

These aren't bugs — they're design choices. The tool is meant to be transparent and auditable, not a black box.

---

## Tech stack

Vanilla HTML, CSS, JavaScript. No dependencies, no build step, no server.

---

## Examples included

Four preloaded incident examples:
1. Hiring algorithm bias (gender discrimination)
2. LLM jailbreak (drug synthesis instructions)
3. Autonomous vehicle crash (fatality)
4. Deepfake fraud (financial crime)

Click any example to load it and see how the scorer rates it.

---

## Running locally

```bash
git clone https://github.com/aadyagoraya/ai-incident-scorer
cd ai-incident-scorer
open index.html
```

Deploy to GitHub Pages:
1. Push to your repo
2. Settings → Pages → set source to main branch
3. Live at `https://yourusername.github.io/ai-incident-scorer`

---

## Author

**Aadya Goraya** — CS Student  
[GitHub](https://github.com/aadyagoraya) · [CoviDash](https://aadyagoraya.github.io/CoviDash/) · [Finance Tracker](https://aadyagoraya.github.io/FinanceTracker/)
