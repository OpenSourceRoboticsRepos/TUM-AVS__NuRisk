# CLAUDE.md

NuRisk (ICRA 2026): a pipeline that turns CommonRoad scenarios into a visual question answering (VQA) dataset with a risk score (0 collision ... 5 negligible) for every agent near the ego car. Python scripts, no package, no ROS.

## Stages

1. External: [Frenetix-Motion-Planner](https://github.com/TUM-AVS/Frenetix-Motion-Planner) drives the ego car; output `logs.csv` and one BEV image per time step (0.1 s).
2. `Trajectory_collection/main_multi.py`: ego and obstacle CSV files with lanelet IDs.
3. `Safety_metrics_collection/safety_multi.py`: distances, relative velocity and TTC in the ego frame.
4. `CloesdID_identification/filter_close_obstacles_multi.py`, `extract_close_metrics_multi.py` (agents in a window around the ego), then `Riskscore_calculation/risk_score_calculator_multi_enhanced.py` and `csv_to_json_enhanced.py`.
5. `finetune_preprocess/`: `create_groundtruth_dataset.py`, `prepare_sequential_dataset.py` (5 frames, 2 Hz), `create_sequential_groundtruth_dataset.py`, `create_qwen_finetune_dataset.py`, `clean_existing_dataset.py`, `prepare_cleaned_dataset_with_images.py`, `convert_to_vqa_parquet_fixed.py`.
6. `training/`: LoRA fine-tuning of Qwen2.5-VL with an external repository (GPU; not part of the demo).

Each script has its paths at the top or in `main()` (`/home/yuan/Risk/...`); most of them do not read `config.py`. `run_pipeline.py` leaves out stage 2, `filter_close_obstacles_multi.py` and `csv_to_json_enhanced.py`. The script that writes `plots_resampled/` (2 Hz frames) is not in the repository.

## Docker

The root `Dockerfile` is the CUDA image for stage 6. `docker/Dockerfile.demo` is a CPU image for stages 1-5:

```bash
docker build -f docker/Dockerfile.demo -t osrr/tum-avs__nurisk:demo .
mkdir -m 777 <data>
docker run --rm -v <data>:/data osrr/tum-avs__nurisk:demo fetch   # reference data, once
docker run --rm -v <data>:/data osrr/tum-avs__nurisk:demo         # demo
```

- `docker/demo/entrypoint.sh`: the order of the demo.
- `fetch_scenarios.sh`, `fetch_hf_text.py`: XMLs and authors' planner logs; text columns of the published dataset (images are not downloaded).
- `run_frenetix.py`: stage 1 on 10 scenarios. `run_stages.sh`: stages 2-5, upstream scripts unchanged. `resample_frames.py`: the missing 2 Hz step.
- `compare.py`: comparison with Fig. 3b of the paper and with the published dataset; prints `[demo] RESULT: PASS|FAIL`.
