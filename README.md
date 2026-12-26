# Strong, but not too strong

A tablet must survive the bottle and then fall apart in your stomach. Which recipe does both, every day?

**Short answer: binder 3.8%, disintegrant 5.0%, 13.2 kN of force. It passed all four tests in 10,000 of 10,000 simulated runs, because it sits far from the edges of the safe zone.**

**[▶ Make a tablet](https://harshpaswanpro.github.io/tablet-press-lab/)** · **[Read the full report](report/QbD_Process_Development_Report.md)** · **[See all my projects](https://harshpaswanpro.github.io/)**

[![A tablet press and a glass of water with a tablet falling apart](assets/lab.jpg)](https://harshpaswanpro.github.io/tablet-press-lab/)

You choose the glue, the splitter and the force, and press. Four tests tell you if it worked. Then your recipe runs for 2,000 batches with small daily drift.

> The batches are **simulated**. This is a made-up 100 mg tablet and shows a method, not a real product.

## What I found

| Item | Result |
|---|---|
| Settings that matter most, from a risk ranking of 10 | Binder, disintegrant, force |
| Batches needed | 15 (Box-Behnken plan), instead of 27 for every mix of three levels |
| Safe recipes (pass at least 9 times in 10) | 56% of the range I studied |
| Chosen recipe | 3.8% binder, 5.0% disintegrant, 13.2 kN |
| Check batches | 12 of 12 results inside the limits, and 12 of 12 where the model expected |
| Batch sizes | 1 kg in the lab, 25 kg, then 135 kg. The coating pan sets the limit |

- **Glue and force pull both ways.** They make the tablet strong and slow at the same time. Disintegrant is what buys you room.
- **One good batch proves little.** A recipe near the edge passes today and fails when the force drifts by 0.4 kN.
- **The models are good but not perfect.** They found 16 of 18 true effects within their range, with one false alarm.

## How it is built

| Path | What it does |
|---|---|
| `step1_qtpp_fmea.py` | What the tablet must do, and a risk ranking (FMEA) |
| `step2` to `step4` | The 15 batch plan, the simulated results and the four models |
| `step5_design_space.py` | The safe zone, with 1,000 drifting runs for each recipe |
| `step6`, `step7` | Check batches, and the plan for bigger batches |
| `web/` | The 3D lab, written with three.js. It uses the same four models |

```
pip install -r requirements.txt
python run_all.py
npm install && npm run build
```

## Be careful

- The check batches use the same simulator as the first 15. They test my analysis, not a real tablet.
- Drying, milling and particle size were held fixed. Limits, drift and machine sizes are assumptions, listed in the report.

By Harsh Paswan.
