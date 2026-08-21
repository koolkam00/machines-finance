# Specialized intelligence, demonstrated

An application project for the **Finance & Strategy Manager, Machines** role at Anthropic.

**Live page:** https://koolkam00.github.io/machines-finance

## What this is

I put a real workload on rented accelerators, measured what it cost per unit of work, and
built the rent-vs-own model that follows from it.

| Per 1,000 documents | Cost | Priced by |
| --- | --- | --- |
| GPT-5.6-sol, rented frontier API | $52.91 | per token |
| Llama-3.1-8B, tuned and owned | **$1.77** | per chip-hour |

A $2 LoRA fine-tune moved an 8B from 66.9% to 90.3% field accuracy against a frontier
reference at 97.4%, at roughly 1/30th the cost per document and half the latency. Breakeven
on the one-time cost to specialize lands inside the first day at 100K documents a month.

## Why it is framed this way

Renting prices intelligence per token, so the bill scales with volume and never amortises.
Owning prices it per chip-hour, so the bill is a capacity decision with a one-time cost in
front of it. The two converge only at a utilization you have to forecast. The calculator on
the page is that forecast in miniature, and the same three inputs scale from one workload to
a fleet: cost per unit of work on each side, the one-time cost, and the crossover volume.

The extraction accuracy is not the point. It is the evidence that the workload is real and
that the cheaper option actually clears the quality bar.

## Honest notes

- The frontier reference is a competitor's model. It is what I measured against, and it is
  the strongest available baseline rather than a flattering one.
- Costs are serverless-rate equivalents at public list prices, August 2026.
- The featured calculator preset is solved from the eval results, so it reproduces the
  measured per-document costs exactly rather than approximating them.

## Repo contents

- `index.html` — the entire site, self-contained apart from webfonts
- `preview.png` — link-preview card

## Disclaimer

No affiliation with Anthropic or Fireworks AI. This is an independent application project.

Andrew Kam · andrew.kam00@gmail.com
