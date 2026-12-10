# Efficient Training of Navigation Diffusion Policy

Code for the ICROS 2026 paper (Daegu, Korea, July 1-3, 2026):

**Exploration and Acceleration Strategies for Efficient Training of Navigation Diffusion Policy**
(주행 생성 모델의 학습 효율 가속화를 위한 파라미터 탐색 및 가속화 방법)

Wooju Lee, Kemal Tosora, Seungik Lee, Yongseop Jeong, Beom-Su Seo (ETRI)

This repository is built on [InternRobotics/InternNav](https://github.com/InternRobotics/InternNav) (commit `0f82252`).
The original InternNav README is kept as [`README_InternNav.md`](README_InternNav.md).
Our changes are in the second commit only, so `git show HEAD` shows exactly what we added.

## What we changed

Training NavDP (a diffusion-based navigation policy) is slowed down by the data loader, not the GPU. We speed it up in three ways.

| Method | Where | Result (NavDP on InternData-N1 VLN-N1, 8x H200) |
|---|---|---|
| 1. KD-Tree obstacle distance: each waypoint's distance to obstacles uses a KD-Tree, O(N log M), instead of brute force, O(N x M) | `internnav/dataset/navdp_lerobot_dataset.py` (`use_scipy_kdtree`, `use_kdtree_cache`) | samples/s +47.0% (459.9 -> 676.1), same validation loss |
| 2. Offline preprocessing: parquet trajectories -> `.npz`, point clouds -> obstacle `.npy`, cached per worker | `scripts/train/base_train/convert_parquet_to_npz.py`, `convert_ply_to_npy.py` (`use_parquet_cache`) | samples/s +11.6% (516.1 -> 576.0) |
| 3. Grid search of `num_workers` x `batch_size` | `scripts/train/base_train/start_train_*_ablation.sh`, `train_ablation.py` | best at num_workers=4, batch_size=64 (683.2 samples/s) |

## Usage

Install InternNav as in [`README_InternNav.md`](README_InternNav.md), and put the InternData-N1 data under `data/`.

1. Preprocess once (original files are kept):

```bash
python scripts/train/base_train/convert_parquet_to_npz.py --root-dir data/InternData-N1-v0.5-mini/vln_n1/traj_data
python scripts/train/base_train/convert_ply_to_npy.py --root-dir data/InternData-N1-v0.5-mini/vln_n1/traj_data
```

2. Turn on the options in `scripts/train/base_train/configs/navdp_1gpu.py` (or `navdp_1node.py`): `use_scipy_kdtree=True`, `use_kdtree_cache=True`, `use_parquet_cache=True`.

3. Train, or run the grid search (edit the `*_LIST` arrays at the top of the script):

```bash
bash scripts/train/base_train/start_train_1gpu.sh
bash scripts/train/base_train/start_train_1gpu_ablation.sh
```

## License

- Files we added or changed in the second commit: [CC BY-NC 4.0](LICENSE-CC-BY-NC-4.0.md), non-commercial use only.
- All other files come from InternNav and stay under its [MIT License](LICENSE).

## Citation

```bibtex
@inproceedings{lee2026efficient,
  title     = {Exploration and Acceleration Strategies for Efficient Training of Navigation Diffusion Policy},
  author    = {Lee, Wooju and Tosora, Kemal and Lee, Seungik and Jeong, Yongseop and Seo, Beom-Su},
  booktitle = {Proceedings of the ICROS Annual Conference},
  year      = {2026}
}
```

## Acknowledgement

Supported by the IITP grant funded by the Korea government (MSIT) (RS-2023-00215760, Guide Dog: Development of Navigation AI Technology of a Guidance Robot for the Visually Impaired Person), and by the Advanced GPU Utilization Support Program of MSIT and NIPA (02-26-01-0062).
