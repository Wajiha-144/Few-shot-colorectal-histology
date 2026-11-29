# F26-04 — Reproducibility Checklist

 1. Dataset
- [x] Kather Texture 2016 dataset used.
- [x] Total of 5,000 images verified.
- [x] Eight classes, 625 images per class.
- [x] Training split: 2,000 images.
- [x] Validation split: 500 images.
- [x] Novel evaluation split: 2,500 images.
- [x] No overlap between dataset splits.
- [x] Sampled TIFF images checked for RGB format and dimensions.

 2. Preprocessing and Backbone
- [x] Images resized to 224 x 224.
- [x] ImageNet normalization applied.
- [x] ResNet-18 pretrained backbone loaded.
- [x] Feature dimension verified as 512.
- [x] Novel feature matrix shape verified as 2500 x 512.

 3. Checkpoint
- [x] Baseline checkpoint located in Google Drive.
- [x] Checkpoint loaded successfully.
- [x] Checkpoint size recorded as approximately 42.72 MB.
- [ ] Record checkpoint SHA-256 hash for exact file identity.

 4. Episode Protocol
- [x] Official Split A episode file used.
- [x] 600 episodes per shot setting.
- [x] Four-way classification.
- [x] 1-shot, 5-shot and 10-shot settings.
- [x] 15 query images per class.
- [x] Support/query overlap checked.
- [x] All episode image IDs mapped to extracted features.
- [x] No unmapped episode image IDs.

 5. Experimental Reproducibility
- [x] Random seed recorded as 42.
- [x] Five baseline methods freshly evaluated.
- [x] All three shot settings evaluated for each baseline.
- [x] Fresh results compared with previously verified results.
- [x] Fine-tuning results reproduced in the fresh runtime.
- [x] DPA result rows preserved in consolidated results.
- [x] DPA base validation results stored separately.
- [ ] Independent repeated training runs with multiple seeds.

 6. Result Files
- [x] baseline_results_verified.csv
- [x] consolidated_results.csv
- [x] final_comparison_table.csv
- [x] dpa_component_validation.csv
- [x] experimental_protocol_audit.csv

 7. Important Limitations
- Baseline evaluation results were freshly rerun using the current
  experimental setup.
- DPA novel-class results were preserved from previously recorded
  evaluations; they were not independently rerun in this validation.
- DPA base validation uses 100 episodes per setting, whereas
  novel-class Split A evaluation uses 600 episodes per setting.
- A single recorded training seed does not establish robustness
  across multiple independent training runs.
- Results should be interpreted within the specified dataset split
  and evaluation protocol.
