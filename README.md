# MS-TFNet and BIIL-Net

Research implementation of a two-stage deep learning framework for wireless attack detection. MS-TFNet learns directional time-frequency RF representations from DroneAttackRF; BIIL-Net transfers the RF encoder and combines RF and temporal KPI representations for jamming classification under limited supervision and missing modalities.

## Code and access

- [Repository](https://github.com/Tafhee567/MS-TFNet-BIIL-Net)
- [Complete notebook with saved outputs](./fanet-image-with-jamming.ipynb)
- [Open in Google Colab](https://colab.research.google.com/github/Tafhee567/MS-TFNet-BIIL-Net/blob/main/fanet-image-with-jamming.ipynb)
- [Open in Kaggle](https://www.kaggle.com/code/tafhee01/fanet-image-with-jamming)
- [Dependencies](./requirements.txt)
- [MS-TFNet configuration](./configs/mstfnet.yaml)
- [BIIL-Net configuration](./configs/biilnet.yaml)

The original experiments were conducted on Kaggle. The public Kaggle notebook URL and individual contribution branch URL must be added after publication/creation. The Colab link opens the notebook, but execution requires adapting Kaggle-specific paths and restoring data and checkpoints.

## Datasets

- **[DroneAttackRF](https://www.kaggle.com/datasets/cengizhanyapcolu/dronerfattack-dataset):** Kaggle release, six RF intrusion classes. DS64frame is used for training, validation and held-out testing; DS125frame and DS500frame are used for cross-frame evaluation after similarity-based exclusion. See notebook positions 1–4 for discovery, auditing, grouping and preprocessing.
- **[FedJam](https://huggingface.co/datasets/panitsasi/FedJam):** paired RF spectrograms and temporal KPIs, four jamming classes. The official test partition is preserved. See positions 16–19 for local dataset acquisition, overlap filtering, grouping, partitioning and training-only normalization. The exact DroneAttackRF public dataset URL is not recorded here; use the original Kaggle dataset attachment.

## Environment and hardware

Notebook metadata records Python 3.13.16. The efficiency evaluation records PyTorch 2.11.0+cu130 and NVIDIA Tesla T4 (14.56 GiB available GPU memory). These are recorded environment observations, not proof that all earlier sessions used identical versions. Other dependency versions and CPU/RAM details should be recorded from the original environment before claiming exact environment reproduction.

## Running the experiments

1. Import the notebook into Kaggle and enable a GPU. Attach the original DroneAttackRF and locally saved FedJam datasets under `/kaggle/input`.
2. Install missing packages using `pip install -r requirements.txt` in a compatible environment. Use a PyTorch/torchvision build appropriate to the GPU and CUDA runtime.
3. Run positions 1–5 and 7–14 for source-domain training and evaluation. Preserve the source checkpoint `mstfnet_v1_best.pth` and preprocessing statistics.
4. Run the FedJam acquisition and initialization block (positions 16–19), including the correction in position 17, then positions 20–23 for representation investigation and BIIL-Net construction.
5. Use position 28 for unified training. Its active schedule is restricted by runtime settings; adjust the active budgets, models and regimes to reproduce the desired experiments. Restore earlier checkpoints and histories where required. Position 29 evaluates saved checkpoints; positions 31–32 examine dataset dependence and missing modalities; position 35 performs ablations; positions 38 and 40 provide efficiency and controlled optimization experiments.
6. Preserve outputs and artifacts from `/kaggle/working/DroneAttackRF_Research` and `/kaggle/working/BIIL_Research`. Positions 26 and 33 contain artifact preservation code.

This is an archival notebook with saved outputs, not a verified clean-run pipeline. Positions 16 and 24 contain historical NameErrors; later initialization/training cells address these stages. Do not blindly run all cells. Some experiments depend on artifacts from previous Kaggle sessions. The YAML files document settings and are not automatically loaded by the original notebook.

## Notebook navigation and manuscript evidence

All positions below are one-based notebook positions, including Markdown and empty cells, not execution counts or the internal CELL labels. Open the [notebook](./fanet-image-with-jamming.ipynb) and search the corresponding heading. Table/figure numbering refers to the supplied 24-page manuscript draft and must be updated for the final reformatted paper.

| Manuscript item | Notebook positions | Source / heading |
|---|---|---|
| Table 1: architecture and parameter counts | 5, 21, 23 | STEP 08; KPI encoder; CELL 18 |
| Table 2: DroneAttackRF partitions | 1–4 | Dataset audit; STEP 06-FIX; STEP 07 |
| Table 3: FedJam partitions | 16–19 | CELL 14 / CELL 14-FINAL |
| Table 4: MS-TFNet classification | 8–9 | STEP 10; STEP 11 |
| Table 5: MS-TFNet ablation | 10–13 | STEP 12A/B/C/E |
| Table 6: BIIL-Net supervision budgets | 25, 28–29 | CELL 19 training; CELL 20 evaluation |
| Table 7: comparative evaluation and transfer | 28–29 | Unified training; saved checkpoint comparative test |
| Table 8: missing-modality performance | 32 | CELL 23 |
| Table 9: comparative robustness | 32 | CELL 23 |
| Table 10: directional latent recovery | 32 | CELL 23 |
| Table 11: BIIL-Net ablation | 35 | CELL 24 |
| Figure 1: source confusion matrices | 8–9 | STEP 10/11 |
| Figure 2: optimization and prediction dynamics | 28–29 | Training histories / saved histories; final plotting script to verify |
| Figure 3: target confusion matrices | 25, 29 | CELL 20 evaluation |
| Figures 4–5: missing-modality curves | 32 | CELL 23 |
| Source training curves | 7 | STEP 09 |
| Source ROC and AUC | 8 | STEP 10 |
| Source Grad-CAM and feature analysis | 14 | STEP 13–18 |
| Dataset dependence and discriminability | 31 | CELL 21 |
| Computational efficiency | 38 | CELL 25 |
| Controlled optimization | 40 | CELL 26 |

This index identifies source experiments, not a completed numerical reconciliation of every final manuscript value. Manually drawn architecture diagrams and any externally formatted plots need their original figure files or plotting scripts added separately. Saved checkpoints and result archives should be published where dataset and artifact licenses permit; do not commit private credentials or oversized checkpoints directly to Git.
