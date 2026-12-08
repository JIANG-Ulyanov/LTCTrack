# LTCTrack
Official repository of LTCTrack from the AAAI 2027 paper “Calibrating Long-Tailed Semantic Evidence in Multimodal Tracking via Attribute Response Equilibrium”.

<h1 align="center">LTCTrack</h1>
<p align="center"><strong>Calibrating Long-Tailed Semantic Evidence in Multimodal Tracking<br>via Attribute Response Equilibrium</strong></p>
<p align="center"><strong>AAAI 2027</strong></p>

<p align="center">
  Jiahao Wang<sup>1,*</sup> · Chenxi Jiang<sup>1,*</sup> · Suran Li<sup>1</sup> · Xinyi Wang<sup>2</sup> · Jingyu Wang<sup>1,†</sup><br>
  <sup>1</sup> Northwestern Polytechnical University · <sup>2</sup> Xidian University<br>
  <sup>*</sup> Equal contribution &nbsp; <sup>†</sup> Corresponding author
</p>

<p align="center">
  <a href="#the-long-tail-in-tracking">Motivation</a> · <a href="#how-ltctrack-works">Method</a> · <a href="#benchmark-results">Results</a> · <a href="#citation">Citation</a>
</p>

**LTCTrack** tracks a target in RGB video paired with depth, thermal, or event data. It retrieves visual attributes from the current frame and uses modality-specific prototypes to guide localization. A rare attribute can strengthen the target response when its prototype is reliable enough to guide the tracker.

![LTCTrack architecture showing RGB and auxiliary inputs, the attribute bank, modality-wise prototypes, calibrated search tokens, and the tracking head.](assets/architecture.png)

## The long tail in tracking

Across the datasets we analyzed, the most frequent **10% of attributes account for 53.4% of observations**. This imbalance shows up in the backbone's response maps. In a running sequence labeled *athletic*, the response stays concentrated on the runner. In a sequence labeled *tree-covered*, a rarer attribute, activation spreads into the background. LTCTrack uses both attribute frequency and the consistency of past observations to decide how much weight to give a cue.

<details>
<summary><strong>Explore the attribute bank and response maps</strong></summary>

![Four attribute families, retrieval scores, frequency distributions, and response maps for athletic and tree-covered sequences.](assets/attribute-analysis.png)

The bottom row pairs each response map with its source frame. It shows how the spatial response changes as the target moves.

</details>

<details>
<summary><strong>See tracking examples across head, mid-frequency, and tail attributes</strong></summary>

![Tracking sequences grouped by attribute frequency, from common attributes such as black to rare attributes such as tree-covered.](assets/head-to-tail.png)

</details>

## How LTCTrack works

1. **Retrieve attributes from the RGB search crop.** A frozen CLIP model selects the three best matches from a bank of 302 visual attributes. BERT encodes the retrieved descriptions as language tokens.
2. **Calibrate the search tokens.** During training, a modality-specific library records each attribute's prototype mean, variance, and accumulated support. Tail-Aware Calibration (TAC) uses attribute frequency and prototype reliability to retrieve evidence for each search token. Temporal consistency regulates the size of the correction.
3. **Fuse the two streams for localization.** The RGB and auxiliary streams share encoder weights and exchange selected channels. Reliability-Aware Multimodal Fusion (RAMF) uses temporal consistency, calibration statistics, and agreement between the streams to weight their channels before the tracking head predicts the bounding box.

## Benchmark results

We trained one tracker jointly on LasHeR, DepthTrack, and VisEvent and evaluated it on five benchmarks. All scores below are percentages. **Bold** marks the best result among the trackers compared in the paper for that metric.

| Modality | Benchmark | LTCTrack results |
| --- | --- | --- |
| RGB + thermal | LasHeR | PR **78.7** · SR **62.5** |
| RGB + thermal | RGBT234 | MPR **94.9** · MSR **71.0** |
| RGB + depth | DepthTrack | Precision **69.4** · Recall **70.1** · F-score **69.7** |
| RGB + depth | VOT-RGBD2022 | EAO 79.5 · Accuracy 83.0 · Robustness **95.6** |
| RGB + events | VisEvent | MPR 78.7 · MSR **64.1** |

### Performance on rare attributes

We also evaluated frames whose top-ranked attribute falls in the lower-frequency half after reliability screening. On RGBT234, LTCTrack retains **70.7% MSR** on these frames, within **0.3 percentage points** of its full-set score.

| Benchmark | Metric | Full set | Tail frames | Drop (points) |
| --- | --- | ---: | ---: | ---: |
| LasHeR | SR | 62.5 | 60.7 | 1.8 |
| RGBT234 | MSR | 71.0 | 70.7 | 0.3 |

The DepthTrack ablation isolates the contribution of TAC. Removing it lowers F-score from 69.7 to 66.1 on the full set (**3.6 points**) and from 62.1 to 51.9 on tail frames (**10.2 points**).

<details>
<summary><strong>Training and inference settings</strong></summary>

| Setting | Value |
| --- | --- |
| Visual backbone | Fast-iTPN with 24 Transformer blocks |
| Input resolution | 128 × 128 template and 256 × 256 search crop |
| Optimization | AdamW for 20 epochs, batch size 16, initial learning rate 0.0001 |
| Prototype warm-up | Three epochs, with calibration active from epoch 4 |
| Training hardware | Two NVIDIA A800 GPUs |
| Inference speed | Above 25 FPS on one NVIDIA RTX 4090 |

</details>

## Citation

```bibtex
@inproceedings{wang2027ltctrack,
  title     = {Calibrating Long-Tailed Semantic Evidence in Multimodal Tracking via Attribute Response Equilibrium},
  author    = {Wang, Jiahao and Jiang, Chenxi and Li, Suran and Wang, Xinyi and Wang, Jingyu},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
