# 🔬 SangerApp

A lightweight, Python-based Streamlit web application for generating high-quality consensus sequences from paired-end Sanger `.ab1` chromatogram files.

Designed for use in molecular biology, diagnostics, and teaching labs.

Link for running program: https://sangerapp.streamlit.app/

---

## ✨ Tutorial

### 🧬 Input paired `.ab1` Sanger reads (forward and reverse)
  <img width="1225" height="603" alt="image" src="https://github.com/user-attachments/assets/6279f2f6-fbce-4755-812e-3a6604cb4541" />


### ✂️ Automatic quality-based trimming
  
#### Analysis Parameters Default:
- Quality Cutoff: 20 (Minimum phred score threshold) (Sequence cannot be trimmed by more than 30% of the sequence length)
- Window Size: 10 (Size of sliding window for quality assessment)
- Adjustment: 0 (How much bp further must the Best Window be to override the First Acceptable Window? If the adjustment is 0, select the First Acceptable Window.)
  
  <img width="465" height="567" alt="image" src="https://github.com/user-attachments/assets/5bcaa8fd-997c-453b-b998-400ca82a6e59" />


### Results
- 🔁 Reverse complement + reverse Phred score handling
  <img width="1512" height="490" alt="image" src="https://github.com/user-attachments/assets/668a3e3a-95c3-417d-938e-7d82e875ce9b" />

- 🧩 Overlap alignment
  <img width="1515" height="657" alt="image" src="https://github.com/user-attachments/assets/184bff46-e0c7-44f1-944b-0b5cda9d70ec" />

- 📊 Output stats
  |   Metric  | Value |
  | --------- | ----- |
  |Matches |  423|
  |Mismatches|  0|
  |Gaps|  1005|
  |Alignment Score|  408|
  |Consensus_Length|  1428|
  |Quality_Cutoff|  20|
  |Window_Size|  10|
  |Start_Adjustment_5_end|  0|
  |Threshold_Type|  Window Mean|
  |Forward_Raw_Length|  1049|
  |Forward_Trimmed_Length|  937|
  |Forward_Kept_Region_bp|  19 - 955|
  |Reverse_Raw_Length|  1009|
  |Reverse_Trimmed_Length|  914|
  |Reverse_Kept_Region_bp|  24 - 937|

- 💾 Export to FASTA, CSV
  <img width="1186" height="179" alt="image" src="https://github.com/user-attachments/assets/ae13892a-a166-4da2-b6c0-2495f8ada942" />

- 💾 (Optional) Blast Result
  <img width="1487" height="582" alt="image" src="https://github.com/user-attachments/assets/642604bb-e1ca-4f14-ae41-2c3f3f5f38cc" />

- 🌐 Web interface (Streamlit) — runs locally or on Streamlit Cloud

---


