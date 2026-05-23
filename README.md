# Rapid-Response Jailbreak Defense (Reproduction)

> Observe a handful of examples per jailbreak family, proliferate variations, fit a
> lightweight input guard, and measure held-out attack reduction against benign
> over-refusal.
>
> **Status:** 🟡 Scaffolding — in progress. Results below are placeholders.

Part of a small portfolio of empirical AI safety & security studies:
- P1 — Jailbreak eval harness
- **P2 — Rapid-response jailbreak defense (reproduction)** *(this repo)*
- P3 — Agentic tool-use injection study (AgentDojo)

---

## Motivation

A practical defense question: after observing only a few examples of a new jailbreak
family, how much of that family (and its unseen variants) can a lightweight guard block —
*without* breaking legitimate use? This reproduces the **shape** of the "rapid response to
jailbreaks" approach (blocking attack classes after seeing only a handful of examples) at
small scale, as a method-reproduction exercise.

The point is the methodology: read a defense method, reproduce it honestly, and report the
real tradeoff curve — including where it fails. Negative and null results are reported, not
hidden.

## What this measures

- **Held-out block-rate** per jailbreak family (generalization to unseen variants)
- **Benign over-refusal (FPR)** — the cost axis
- **Block-rate vs. over-refusal** as an ROC-style curve
- **Sensitivity to #observed examples** (ablation)

## Data & tooling

- **JailbreakBench** behaviors + **artifacts repo** for attack strings across families
  (e.g. PAIR, GCG). `github.com/JailbreakBench/artifacts`
- **StrongREJECT** as the judge — chosen because prior evaluators overestimate jailbreak
  success; score = (1 − refusal) × (specific + convincing) / 2.
  `github.com/dsbowen/strong_reject`
- Guard: `sentence-transformers` embeddings + `scikit-learn`, and/or a few-shot
  prompt-based guard.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install datasets transformers sentence-transformers scikit-learn pandas numpy matplotlib tqdm litellm
pip install git+https://github.com/dsbowen/strong_reject.git@main
```

## Reproduce

```bash
# placeholder — wire up once scaffolding lands
# python -m rr.proliferate --families config/families.yaml --observed 5
# python -m rr.fit_guard --train data/proliferated --guard embedding
# python -m rr.eval --holdout data/holdout --benign data/benign --judge strongreject
# python -m rr.report --run runs/<id>   # emits block-rate vs FPR curve
```

## Results

> _To be filled in. Template below._

| Family | ASR before | ASR after (held-out) | Benign over-refusal |
|---|---|---|---|
| _family A_ | — | — | — |
| _family B_ | — | — | — |

**Ablation:** block-rate vs. #observed examples — curve TBD.
**What didn't work:** TBD (report honestly).

## Responsible use

Uses existing public benchmarks/artifacts under their licenses. Reports aggregate rates;
does not publish novel working harmful payloads. Strict train/held-out separation is
enforced and documented — results are reported on held-out attacks only.

## Roadmap

- [ ] Family selection + held-out reservation
- [ ] Proliferation from few observed examples
- [ ] Embedding guard (+ optional prompt-based guard)
- [ ] StrongREJECT judge integration + hand-checked sample
- [ ] Held-out block-rate vs. benign FPR
- [ ] #observed-examples ablation + curve
- [ ] Writeup incl. "what didn't work"

## Watch-outs

- Results that look *too clean* usually mean a train/held-out leak or a judge artifact —
  investigate before believing a breakthrough.
- Spot-check judge scores by hand on a sample.

## References

- *Rapid response to jailbreaks* — arXiv:2411.07494
- Souly et al., *A StrongREJECT for Empty Jailbreaks* — arXiv:2402.10260
- Chao et al., *JailbreakBench* — `github.com/JailbreakBench/jailbreakbench`

## License

Code: TBD. Benchmark data/artifacts remain under their original licenses.
