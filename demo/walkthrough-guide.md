# DocuMind walkthrough

[Play the video in the README](../README.md#video-walkthrough) · [Download the full-quality video](https://github.com/avish006/DocuMind/releases/download/v1.1.0/documind-walkthrough-hq.mp4) · [Captions](documind-walkthrough.srt) · [Demo report](documind-demo.pdf)

The recording shows the live application using fictional document data. It covers local setup, text and visual questions, page citations, insufficient evidence, the reading workspace and notes, document switching, request traces, live observability, and the labeled evaluation comparison.

## Recording details

- Website footage re-recorded on December 2, 2026 to replace the blurred captures. The original narration, captions, chapter boundaries, and running time are preserved.
- Duration: approximately 7 minutes 15 seconds, with twelve chapter markers.
- Full-quality download: 1920 × 1080, H.264, 30 fps; audio: AAC mono.
- README player: 1920 × 1080, H.264, 12 fps, AAC mono, 8.78 MB. This web copy fits GitHub's 10 MB attachment limit while preserving the complete narration, captions, and 7:15 runtime.
- Website captures are 1740–1920 pixels wide, composed without enlargement and encoded directly from lossless PNG intermediates. The corrected export copies the original AAC audio without re-encoding.
- Narration: neutral English male neural voice, `en-US-AndrewMultilingualNeural`, at a slightly reduced speaking rate. The voice is synthesized.
- Captions are burned into the video. A separate SRT file is provided for accessibility and reuse.
- The video uses actual UI captures and transitions. Reading holds and shortened waits align the footage with the narration; setup commands and feature explanations appear on labeled cards.
- Credentials were configured before capture and do not appear in the footage or captions.

## Example document

The four-page demo report preserves the Harbor fixture's text and raster chart on pages 1–2. It adds a delivery register on page 3 and a dispatch diagram on page 4. These extra pages are demonstration data and do not change the published benchmark.

| Question | Evidence and expected answer |
| --- | --- |
| Where was the pilot trial held? | Page 1: Cedar Quay |
| How many crates did the west dock handle? | Page 2 chart: 42 crates |
| Which dock had the highest throughput? | Page 2 chart: East dock, 67 crates |
| Which batch has priority service? | Page 3 table: Batch B, 67 crates |
| What comes before loading, and what happens after a failed inspection? | Page 4 diagram: safety inspection; return for correction before loading |
| How many workers unloaded the west dock crates? | Insufficient evidence: no worker count is supplied |

The video also switches to the separate Orchard fixture and asks who led its survey: Mira Vale, page 1.

## Interpreting the measurements

Live queries supply reference-free Ragas relevancy, eligible text faithfulness, retrieval similarity, guardrail measurements, and operational telemetry. Ground-truth correctness, ranking, recall, citation accuracy, and abstention accuracy use the labeled evaluation suite.

The video preserves the distinction between 12/12 guarded gold-fact coverage and 58.4% Ragas factual F1. Provider TTFT measures upstream first-text latency, and costs are paid list-price estimates. The model receives selected text and page images; a dedicated OCR or spreadsheet-parsing subsystem is not claimed.

The missing-key failure shown near the end was deliberately generated to demonstrate validation diagnostics and a clickable trace.

[Run instructions and useful example](../README.md#run-documind) · [Evaluation protocol](../evals/README.md) · [Metric definitions](../docs/metrics.md)
