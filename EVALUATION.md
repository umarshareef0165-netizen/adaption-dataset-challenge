# Before / After Evaluation

Author: Umar Shareef (UAF BSCS, full-stack/AI developer). Team: umarshareef0165.

## pakistan_crop_safety_qa (primary)
- Adaption: https://adaptionlabs.ai/app/dataset/5970c35c-34af-4e9d-a5dc-4454e985f3f1
- Rows: 1,166 adapted (14 Dec 2026)
- Original baseline: Qwen3.5-4B scored 3/168 = 1.8% (format failure)
- Quality: 5.0 -> 7.3 (+46% Adaptive Gain), grade C -> B, percentile 6.9 -> 10.8
- AutoScientist: 64.7% gain vs base, win rate adapted 65% vs base 35%
- Model: adaption_qwen3_5_4b_pakistan_crop_safety_qa_a4c9c5c8
- Status: Success

## sms_scam_detection
- Adaption: https://adaptionlabs.ai/app/dataset/91c31275-bc09-4ba3-ac0d-63052a2f326d
- Rows: 13,353 adapted (13 Dec 2026)
- Quality: 4.0 -> 6.9 (+72.5% gain), grade D -> C, percentile 7.6 -> 8.4
- Task: prompt-completion classification of SMS as SCAM / SUSPICIOUS / legitimate
- Status: Success

## Demo
- Dashboard: https://adaptionlabs.ai/app/dashboard
- Use Measure tab for before/after, View tab for rows, AutoScientist tab for model evaluation, Share tab to download CSV/JSONL/Parquet.
