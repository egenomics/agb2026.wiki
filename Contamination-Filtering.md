# Contamination Filtering

Contamination filtering reduces false-positive detections caused by laboratory or reagent contamination ("kit-ome") that can be introduced during DNA extraction and library preparation. The filtering is applied in two independent steps, each targeting a different source of
contamination. ASVs are never removed, but they are annotated with a `Contamination_Flag` column so that downstream analyses can handle them appropriately.

---
