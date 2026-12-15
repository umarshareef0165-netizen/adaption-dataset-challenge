# Adaption Dataset Challenge — Umar Shareef

Submission for the **Adaption Dataset Challenge** (Unstop) by **Umar Shareef** — BSCS, University of Agriculture Faisalabad (UAF); full-stack / AI developer.
Team: `umarshareef0165` (solo). Adaption account: umarshareef0165@gmail.com.

This repository documents two datasets improved with **Adaption** (Adaptive Data + AutoScientist), with before/after evaluation for each. The primary dataset is `pakistan_crop_safety_qa`; `sms_scam_detection` is included as a second completed run.

---

## 1. Primary dataset: pakistan_crop_safety_qa

- **Domain:** Agriculture — crop safety question answering for Pakistan (pesticide / crop-protection safety guidance for farmers).
- **Size:** 1,166 rows (adapted version, 14 Dec 2026).
- **Adaption dataset:** https://adaptionlabs.ai/app/dataset/5970c35c-34af-4e9d-a5dc-4454e985f3f1
- **AutoScientist model:** `adaption_qwen3_5_4b_pakistan_crop_safety_qa_a4c9c5c8`

### Problem with the original dataset
The original data had a severe format/quality problem: a baseline **Qwen3.5-4B** model scored only **3/168 = 1.8%** — essentially a format failure, where answers did not follow the expected structure, making the dataset unusable for fine-tuning a reliable crop-safety assistant.

### What Adaption did
Adaptive Data cleaned and restructured the examples into a consistent instruction/response format, and AutoScientist then fine-tuned and evaluated a model on the adapted data against the base model.

### Before / after evaluation

| Metric | Before (original) | After (adapted) | Change |
|---|---|---|---|
| Dataset quality score | 5.0 | 7.3 | **+46% Adaptive Gain** |
| Quality grade | C | B | +1 grade |
| Quality percentile | 6.9 | 10.8 | improved |
| Baseline model score (Qwen3.5-4B) | 3/168 = 1.8% (format failure) | — | — |
| AutoScientist gain vs base model | — | **64.7% gain** | Success |
| Head-to-head win rate (adapted vs base) | 35% (base) | **65% (adapted)** | adapted wins |

Both the Adaptive Data run and the AutoScientist run completed with status **Success** (14 Dec 2026).

---

## 2. Second dataset: sms_scam_detection

- **Domain:** Governance / public safety — detecting scam SMS messages.
- **Completed:** 13 Dec 2026, status **Success**.
- **Result:** **72.5% gain** after Adaption improvement.

This run shows the same workflow generalising from agriculture to a text-classification / safety domain: take a raw, inconsistent dataset, adapt it into a clean training format, and measure the gain.

---

## Demo

- Adaption dashboard (both datasets, runs and gains): https://adaptionlabs.ai/app/dashboard
- Crop dataset detail (Measure / View / Share / AutoScientist tabs): https://adaptionlabs.ai/app/dataset/5970c35c-34af-4e9d-a5dc-4454e985f3f1

Open the crop dataset link and use the **Measure** tab for the before/after quality comparison, the **View** tab to inspect adapted rows, and the **AutoScientist** tab for the fine-tuned model and win-rate evaluation.

## How to use the data

1. Download the adapted dataset (CSV) from the dataset's **Share → Download** tab in Adaption, or use the copies in this repository where included.
2. Fine-tune an instruction model (the AutoScientist run used Qwen3.5-4B) on the adapted instruction/response pairs.
3. Evaluate against the base model on held-out questions; expect the adapted model to follow the answer format and give safer, structured crop-protection guidance.

## Author

**Umar Shareef** — BSCS, University of Agriculture Faisalabad (UAF). Full-stack / AI developer.
GitHub: https://github.com/umarshareef0165-netizen
