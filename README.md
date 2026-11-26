# DiagCompress-Maths
The Core Clinical Problem:
Digital mammograms generate massive volumes of image data (petabytes in hospital PACS databases). Standard lossy compression (such as JPEG) is clinically dangerous because it permanently discards high-frequency details—erasing subtle microcalcifications (<200𝜇m<200μm) and blurring early-stage cancer margins.
The DiagCompress Solution:
DiagCompress is a diagnostically-aware medical image compression framework that evaluates both 2D Discrete Cosine Transform (DCT) and empirical PCA/KLT transforms. Instead of discarding data blindly, it scores transform coefficients using Fisher discriminant ratio and Mutual Information to prioritize tumor and calcification tissues over harmless background.

Zero Diagnostic Loss & Database Savings:
Using a mathematically reversible Exact-Residual pipeline (𝑥=𝑥^+𝑟x=x^+r), the system reconstructs the scan with 100% bit-exact accuracy (00 maximum pixel error, verified via SHA-256 hash matching) while slashing hospital PACS/cloud database storage requirements by 35% to 55% (and up to 85% in high-compaction diagnostic mode).
