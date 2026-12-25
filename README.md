# glycemic-risk-pln

An interactive web demo that classifies **hypoglycemia risk** as **LOW**, **MODERATE** or **HIGH**, using weighted rules inspired by **PLN (Probabilistic Logic Networks)** from the [OpenCog](https://opencog.org/) cognitive architecture.

Built as part of an academic internship at ISIMS (Institut Supérieur d'Informatique et de Multimédia de Sfax), summer 2026.

> **Note:** the PLN reasoning in this demo is **simulated**. It reproduces the idea of weighted, confidence-based inference in plain JavaScript and does not run the actual OpenCog engine.

> **Disclaimer:** this is an educational prototype. It is not a medical device and must not be used for real medical decisions.

---

## What it does

The demo takes a patient's situation as input and estimates the risk of hypoglycemia by combining four weighted rules:

| Factor | Weight |
|---|---|
| Glucose level | 40 % |
| Rate of change (per 30 min) | 30 % |
| Time of day | 15 % |
| Insulin dose | 15 % |

A safety rule classifies any current glucose below 54 mg/dL as **HIGH**, whatever the score.

Each rule produces a strength and a confidence value, kept within the [0, 1] range as in PLN truth values. The weighted combination is then mapped to a final risk class: **LOW**, **MODERATE** or **HIGH**.

## Files

| File | Description |
|---|---|
| `glycemic_demo.html` | The interactive demo (HTML, CSS and JavaScript in one file) |
| `test_glucose_high.csv` | Sample test data that covers the **HIGH** risk case |
| `README.md` | This file |

## How to run

1. Download or clone the repository:
   ```bash
   git clone https://github.com/abidadam/glycemic-risk-pln.git
   ```
2. Open `glycemic_demo.html` in any modern web browser. No installation or server is needed.
3. Enter values (or use the sample data from `test_glucose_high.csv`) and check the risk level.

## Background: OpenCog

During the internship, I studied the OpenCog architecture and its main components: AtomSpace, PLN, MOSES, ECAN, Pattern Miner and CogServer, along with several research papers on cognitive architectures. This demo is a small applied example of how weighted, probabilistic rules can support a medical-style decision.

## Possible improvements

- Run the rules on the real OpenCog / PLN engine instead of simulating them
- Test the thresholds and weights on real, anonymised glucose data
- Add more input factors (meals, physical activity)

## Author

**Abid Adam**: Big Data & Data Analysis student at ISIMS, Sfax, Tunisia
GitHub: [abidadam](https://github.com/abidadam)
