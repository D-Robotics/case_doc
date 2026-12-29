---
title: "RTPolicy S600 Fold the Towel (Real Robot)"
description: "Train, quantize, compile, and deploy the RTPolicy real-time multi-view vision-motion policy (VLA) on the RDK S600."
sidebar_position: 4
sidebar_label: 4. RTPolicy S600 Fold the Towel (Real Robot)
---

# RTPolicy S600 Fold the Towel (Real Robot)

## Overview

**RTPolicy** is a real-time multi-view vision-motion policy (VLA) from D-Robotics for high-precision robot manipulation on edge devices. To address the high latency caused by heavy visual backbones, excessive multi-view tokens, and multi-step action generation, it performs cross-view information interaction through view-aware feature fusion before compression, then compresses multi-view tokens into a small number of scene tokens through visual compression; together with few-step flow-matching action generation, this significantly reduces inference overhead. Officially, it achieves an average success rate of 52.26% across all 50 RoboTwin 2.0 tasks (46.4% for pi0) and an average success rate of 72.0% on real dual-arm robots; it achieves real-time inference at 32.9 Hz on the RDK S600. This document uses towel folding as an example to introduce the full training, quantization, and deployment workflow on the RDK S600.

## Workflow overview


```text
Training and inference (RTPolicy)
   RTPolicy: DINOv3-ConvNext-B + DiT Flow-Matching (no language)
   train                      → model training
   openloop                   → native model open-loop test
   rtpolicy_deploy            → native model real-robot test
        │ 
        ▼
Quantization and compilation (OELLM 2.0.0)
   extract_calib.py    → extract VLA calibration data from the LeRobot dataset
   rtp_quant.py doctor        → environment self-check
   rtp_quant.py build         → calibrate → export → convert → compile → link → HBM
   rtp_quant.py check         → numerical validation + performance report
   rtp_quant.py pack          → package artifacts
        │ 
        ▼
On-device deployment and running
   openloop                   → on-device HBM open-loop accuracy validation
   start_server.sh            → on-device HBM real-robot test
```

## Results

<video controls width="100%" preload="metadata">
 <source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-effect.mp4" type="video/mp4" />
 Your browser does not support the video tag.
</video>



## Training and inference

### Environment setup

| Purpose | conda environment | Description |
|-|-|-|
| Training | rtpolicy | RTX 5090 / CUDA 13.3 / Python 3.10 / torch 2.7 / lerobot 0.3.3 |

Perform the following steps on the training host in order:

1. Create and activate the `rtpolicy` conda environment (install FFmpeg 7 as well so TorchCodec can load its shared libraries):

    ```bash
    conda create -n rtpolicy python=3.10 "ffmpeg=7.*"
    conda activate rtpolicy
    ```

2. Clone the RTPolicy repository and install the dependencies (RTX 5090 requires the cu128 build that supports sm_120):

    ```bash
    git clone https://github.com/D-Robotics-AI-Lab/RTPolicy.git
    cd RTPolicy
    python -m pip install \
        torch==2.7.1+cu128 torchvision==0.22.1+cu128 \
        --index-url https://download.pytorch.org/whl/cu128
    python -m pip install -r requirements.txt
    ```

3. Log in to Hugging Face and pull the dinov3 visual module pretrained weights (access to this repository must be requested; make sure the network is reachable when pulling, or switch to an hf mirror):

    ```bash
    hf download facebook/dinov3-convnext-base-pretrain-lvd1689m \
      --local-dir pretrained/dinov3-cnn-base
    ```

    The visual module pretrained weights are located at `pretrained/dinov3-cnn-base/` and include `config.json` and `model.safetensors`.

:::tip
(Optional) View training curves with wandb: activate the `rtpolicy` environment on the training host and run `wandb login YOUR_API_KEY`.
:::

### Data preparation

:::warning
Training uses the LeRobot **v2.1** data format. If your existing data is in 3.0 format, convert it first.
:::

The directory structure of a LeRobot v2.1 dataset is as follows:

```bash
task
├── data
│   └── chunk-000
│       ├── episode_000000.parquet
│       └── ......
├── meta
│   ├── episodes.jsonl / episodes_stats.jsonl / info.json / modality.json / tasks.jsonl
└── videos
    └── chunk-000
        ├── head_cam / left_cam / right_cam
```

:::warning Key names must match
The key names must be consistent with your training configuration.
:::

If this is your first time using the delivery package, download and extract it first (skip if already extracted):

```bash
wget https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s600_demo/rtpolicy_deploy.tar.gz
tar zxvf rtpolicy_deploy.tar.gz
```

Use the script `scripts/remap_lerobot_keys.py` in the delivery package to convert an existing LeRobot dataset into the RTPolicy-compatible format (key remapping examples: `observation.images.head_camera→head_cam`, `observation.state→state`). Run the following command (replace `<raw dataset path>` and `<dataset output path>` with actual paths):

```bash
cd rtpolicy_deploy
python3 scripts/remap_lerobot_keys.py \
    --src <raw dataset path> --dst <dataset output path>
```

### Configuration file preparation

Add a configuration for your robot under `RTPolicy/configs/rtpolicy_train/`.

:::note Note
The example file is `dit_fm_dinov3cnnb_3v_piper.yaml` (Piper dual-arm, 3 views); replace it with the configuration that matches your robot and number of cameras.
:::

The example configuration is as follows:

```yaml
defaults:
  - policy_config/dit_fm
  - robot_config/piperx_3v                       # you can reuse the piperx_3v file
  - dataset_config/demo_separated_dataset
  - observation_config/dinov3cnnl_3v_cnn_b       # DINOv3 ConvNeXt-Base (the official real-robot setup uses Base, not Large)
  - _self_

# ---- Three settings aligned with the official real-robot setup ----
horizon: 46            # Official platform uses H=46 (paper §V-A Table VI); RoboTwin recipe 32, repository default 8
n_obs_steps: 1         # Official uses 1 (RoboTwin recipe 3); determines pad_before and state history
optimizer:
  lr: 2e-4             # Official real-robot lr=2e-4 (fine-tuning recipe 2e-5)

# ---- Official batch=256; with 8×5090 32G start conservatively at 128 (16 per GPU recommended) ----
train_batch_size: 128

# ---- Inference steps: default 10; change to 4 so training-time val sampling matches deployment (ONNX/HBM NFE=4) ----
model:
  noise_scheduler:
    num_inference_timesteps: 4

train_dataset:
  pad_after: 44        # 46-1-1 = 44 = horizon - pad_before - 1

output_dir: ${base_dir}_dinov3cnnb_3v_piper

# wandb is disabled by default
# Add report_to=wandb on the command line or set WANDB_MODE=offline if needed.
report_to: null

```

**Key configuration notes**: four sub-configurations for policy / observation / robot / dataset.

| Configuration file | Key content (example values) |
|-|-|
| `policy_config/dit_fm.yaml` | <ul><li>horizon=46</li><li>n_obs_steps=1</li><li>hidden_size=2048</li><li>depth=8</li><li>num_heads=32</li><li>flow-matching num_inference_timesteps</li><li>prediction_type=velocity</li><li>batch / epoch</li></ul> |
| `robot_config/piperx_3v.yaml` | <ul><li>image_shape [3,480,640]</li><li>obs: each camera + state[N]</li><li>each action component is N-dimensional</li></ul> |
| `observation_config/dinov3cnnl_3v_cnn_b.yaml` | <ul><li>backbone_target=dinov3cnn</li><li>dim_2d=1024</li><li>backbone_path=pretrained/dinov3-cnn-base</li><li>mv_fuser num_views</li></ul> |
| `dataset_config/demo_separated_dataset.yaml` | <ul><li>rgb_key comes from obs_encoder (camera order)</li><li>val_ratio</li><li>pad_after</li></ul> |

### Training command

**Single-GPU / multi-GPU**: change `train_dataset.path` and `train_dataset.task` to the actual dataset path and name before running; the single-GPU and multi-GPU training commands are shown below, and set `dataloader_num_workers` and `train_batch_size` according to your GPU configuration:

```bash
conda activate rtpolicy && cd RTPolicy
export PYTHONPATH=$PWD HF_HUB_OFFLINE=1
# data_path/dataset_name form the dataset path
# set dataloader_num_workers and train_batch_size according to your GPU configuration

# Single GPU
python main.py --config-path=configs/rtpolicy_train \
    --config-name=dit_fm_dinov3cnnb_3v_piper \
    train_dataset.path=<dataset_path> \
    train_dataset.task=<dataset_name> \
    num_train_epochs=100 \
    dataloader_num_workers=16 \
    train_batch_size=16 \
    val_period=-1 \
    checkpoints_total_limit=20 \
    output_dir=outputs_100ep

# Multi-GPU
accelerate launch \
    --config_file configs/accelerate_config.yaml \
    main.py \
    --config-path=configs/rtpolicy_train \
    --config-name=dit_fm_dinov3cnnb_3v_piper \
    train_dataset.path=<dataset_path> \
    train_dataset.task=<dataset_name> \
    num_train_epochs=100 \
    dataloader_num_workers=64
```

:::tip Training resource reference
- 8 × RTX 5090 32GB + i9-14900KF
- Data: 35 s × 300 episodes
- 100 epochs
- batch 128
- About 45 h
:::

### Artifacts

After training completes, the checkpoint output directory structure is as follows:

```text
checkpoints/<exp_name>/dit_fm_dinov3cnnl_3v/checkpoint-xxxxx
├── config.json            # Model configuration
├── model.safetensors      # Model weights
└── ema/model.safetensors
```

### Open-loop test

Without connecting the robotic arm, run the native model and compare it with the GT. If you have not obtained the delivery package yet, download and extract it first as described in the Data preparation section; if it is already extracted, directly activate the environment and enter the existing directory to run the open-loop test:

```bash
# Run the open-loop test
conda activate rtpolicy
cd rtpolicy_deploy
python3 -m pc openloop  \
       --model   <model_path>   \
       --dataset <dataset_path>  \
       --episode <episode>
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-openloop-terminal-log.png" alt="Native model open-loop test terminal log" style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-openloop-action-comparison.png" alt="Open-loop test comparison between predicted actions and ground-truth actions for the native model" style={{ width: '100%' }} />

### Real-robot test

This section verifies the real-robot performance of the native model, using an AgileX Piper robotic arm as the control platform.

:::warning
In this case, the server (model inference) runs on the host and the client (requests + control) runs on the RDK S600 board. Keep the communication latency between them very low; run both on the same LAN, or migrate the client to the host for testing.
:::

**Environment setup**

```bash
# Copy the client code to the S600 board
scp -r rtpolicy_deploy/client root@<S600_ip>:<path>

# On the PC: download and extract the rtpolicy_deploy package (skip if already extracted in the Data preparation section)
wget https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s600_demo/rtpolicy_deploy.tar.gz
tar zxvf rtpolicy_deploy.tar.gz
```

**Camera and robotic arm configuration (perform these steps on the RDK S600 side)**

- **Camera**


  ```bash
  # Load the ROS 2 environment before querying the serial number
  source /opt/ros/jazzy/setup.bash
  
  # Query the serial number; this serial number will be used in the camera configuration -launch.yaml
  rs-enumerate-devices | grep Serial
  ```

  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-camera-serial-numbers.png" alt="Terminal output of querying camera Serial Numbers" style={{ width: '100%' }} />
- **Robotic arm**

  List the current CAN devices, rename them according to the actual left and right arms and configure the baud rate, then bring up the CAN devices and check their status:

  ```bash
  # List existing CAN devices
  ip link show
  
  # Rename CAN devices; adjust the following commands for the actual left and right arms; the arm names are can_left and can_right
  sudo ip link set canx name can_left
  sudo ip link set canx name can_right
  
  # After renaming the CAN devices, configure the CAN baud rate
  sudo ip link set can_left type can bitrate 1000000
  sudo ip link set can_right type can bitrate 1000000
  
  # Bring up the CAN devices for the left and right arms
  sudo ifconfig can_left up
  sudo ifconfig can_right up
  
  # Check whether the CAN devices are up
  ifconfig
  ```

  | Configuration item | Configuration location / action |
  |-|-|
  | Robotic arm configuration | arms.can_ports under client/config/control.yaml / replace with the actual CAN name |
  | Camera configuration | serials.\* under client/config/control.yaml / replace with the actual camera serial number |

**Running**

First start the inference service on the PC:

```bash
# On the PC: start the inference service
conda activate rtpolicy
cd rtpolicy_deploy
python3 -m pc serve \
        --host <S600_ip> \
        --port 30005 \
        --model <model_path> \
        --rtc \
        --rtc-mode guided
```

Then start the client on the RDK S600 side:

```bash
# On the S600 side: start the client; after Ctrl+C, the robotic arm returns to the home position
cd <client_path>

# setup.sh downloads dependencies; network access is required
bash setup.sh

# Start the client
bash start_client.sh
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-serve-inference-terminal.png" alt="Terminal log of starting and running the inference service during the real-robot test" style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-client-start-log.png" alt="Client startup log on the S600 board" style={{ width: '100%' }} />



## Quantization and compilation

### Environment setup

Download the OELLM toolchain, create the `oellm` conda environment, and install PyTorch and SDK dependencies:

```bash
# Download the toolchain
wget https://archive.d-robotics.cc/toolchain/llm/s100_s600_llm/llm_2.0.0/D-Robotics_LLM_2.0.0_S600_S100_SDK.tar.gz

# Create the conda environment
conda create -n oellm python=3.10 -y
pip install torch==2.8.0+cu128 torchvision torchaudio==2.8.0 --index-url https://download.pytorch.org/whl/cu128
pip install D-Robotics_LLM_2.0.0_S600_S100_SDK/package/host/*.whl          # horizon / hbdk / hbm
pip install -r D-Robotics_LLM_2.0.0_S600_S100_SDK/llm_compression/requirements.txt
# pip install --force-reinstall setuptools==80.10.2
```

:::warning
Reference version combination: torch 2.8.0+cu128 + horizon_plugin_pytorch 3.3.5 + hbdk4 4.14.1a2
:::

### Calibration data extraction

Run `extract_calib.py` in the `rtpolicy` environment to sample frames from the training dataset and generate `calib_data`:

```bash
conda activate rtpolicy
# Prompts are not used in this project; fill in any value
cd rtpolicy_deploy
python scripts/extract_calib.py --ckpt <model path> \
  --dataset-root <lerobot dataset path> \
  --prompt <task prompt> --output-dir <output path> --num-samples 30
```

Artifacts:

- `calib_data/image/<sid>/image_{0..V-1}.jpg`
- `calib_data/action/<sid>/{state,action,x_t}.npy`
- `calib_data/prompt.json`
- `calib_data/norm_stats.json`

### Quantization

```bash
# Before quantization, set the model path, calibration data path, artifact output path, and SDK path via environment variables
export RTPOLICY_CKPT=<checkpoint path>
export RTPOLICY_CALIB_DATA=<calib_data path>
export RTPOLICY_OUT_ROOT=<artifact output path>
export OE_LLM_SDK=<D-Robotics_LLM_2.0.0_S600_S100_SDK path>
cd <rtpolicy_s600 path>

# Activate the environment
conda activate oellm

# Quantization, compilation, and validation
# Environment self-check (SDK version / toolchain / data / memory)
python rtp_quant.py doctor
# Specify vis/action to determine which model to compile; jobs defaults to 16 and can be changed under rtpolicy_deploy/pipeline/specs.py according to your machine
python rtp_quant.py build vis3_a16/action4                # calib → export → convert → compile
python rtp_quant.py check vis3_a16/action4                # Report model performance, BPU coverage, and fake-quant accuracy (takes a while)
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-vis3-a16-quant-check.png" alt="vis3_a16 quantization check result" style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-action4-quant-check.png" alt="action4 quantization check result" style={{ width: '100%' }} />

**Quantization notes for this case**:

Quantization device: RTX 5090 + i9-14900KF

| Module | Graph type | Cores | Quantization time | Notes |
|-|-|-|-|-|
| `vis3_a16` | View-fusion single-image vision graph | 3 | 58 min (jobs=16) | feature int16 / weight int8 (A16) |
| `action4` | Single-step action-tower graph | 4 | 65 min (jobs=16) | Host runs the Euler denoising loop |

**Artifacts:**

```bash
$RTPOLICY_OUT_ROOT/<module name>/xxxx.hbm          # Compiled artifact
```

**Packaging the on-device deployment package:**

```bash
# Package the model, dependency libraries, configuration files, etc.; the output goes to $RTPOLICY_OUT_ROOT/board
# Use --episode-dataset <dataset_path> --with-episode x to specify the dataset for the on-device open-loop test
python rtp_quant.py pack --with-episode x --episode-dataset <dataset_path>
```

The package contains:

| **File name** | **Contents** |
|-|-|
| model | Model files |
| lib | SDK dynamic libraries |
| include | SDK header files |
| src | Plugin source code and configuration |
| demo | Precompiled content and dynamic libraries |
| server | Service scripts |
| openloop | On-device open-loop test script |
| openloop_data | Packaged xxx dataset |
| config | ckpt configuration and task prompt |
| tools | Tool scripts |


## On-device deployment and running

### Environment setup


```bash
# Move the content packed in the 2.3 quantization flow to the board and extract it
tar zxvf rtpolicy_s600_board.tar.gz
cd rtpolicy_s600_board

# Set up the environment
source env.sh 4
bash setup.sh

# Build the plugin on first use (skip if already built)
cd src && ./build.sh && cd ..
```

### Runtime configuration (rtpolicy_runtime.json)

| Field | Description |
|-|-|
| runtime_type | Must equal the plugin registration name `RtpolicySdk` |
| model.denoise_num | Number of denoising steps |
| model.model_runner.visual / action | Visual / action HBM names |
| model.backends.\* | Core allocation + L2M (`HB_DNN_USER_DEFINED_L2M_SIZES=6:6:6:6`) |
| model.euler_step | true = Euler is performed outside the graph on the host side |
| interface.action_horizon / raw\_\*\_size | Chunk length / action dimension |
| processing.use_absolute_action | Absolute actions; no delta accumulation |

### Policy plugin (rtpolicy_policy.cc)

Inherits `oellm::vla::VlaPolicy` and registers with `OELLM_REGISTER_VLA_POLICY("RtpolicySdk", ...)`. All geometric constants come from `rtpolicy_config.h` (generated by gen_config.py).

- **Init**: Load the vision and action HBMs + norm_stats.
- **Run**: Vision once → state normalization → noise initialization → Action N-step Euler → denormalization.

### Open-loop test

Without connecting the robotic arm, run the HBM frame by frame and compare it with the GT:

First specify the data path under `openloop` for the open-loop test, then run the open-loop test script:

```bash
# Specify the data path under openloop for the open-loop test
python3 openloop/openloop.py --eval-data openloop_data/<eval_epxxxx> --samples 0
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/en/rtpolicy-board-openloop-result.png" alt="On-device HBM open-loop test comparison between predicted actions and ground-truth actions" style={{ width: '100%' }} />

### Real-robot test

**Environment setup**
The environment setup mainly requires configuring the camera serial numbers and robotic arm CAN names; refer to the camera and robotic arm configuration in Stage 1, "Real-robot test" (originally Section 1.7).


**Running**
The control side captures the camera and arm states; the on-device runtime connects back as a TCP client (`:30005`); the control side performs trajectory stitching and then drives the robotic arm.

```bash
# Start the server (model inference)
cd rtpolicy_s600_board
bash start_server.sh

# In another terminal, start the client (camera + robotic arm)
cd rtpolicy_s600_board
bash start_client.sh
```

**Architecture**
- Control side: protocol, asynchronous inference, gripper timing integration, trajectory stitching (C2 + piecewise-jerk QP), fixed-rate linear interpolation execution, camera/arm backends, logging.
- Server side: protocol, data processing, model inference.

:::warning
Key parameters are in `rtpolicy_s600_board/client/config/control.yaml`. The default parameters are for the towel-folding task; when switching to another task, adjust them according to the actual task, including inference frame rate, control frame rate, post-processing parameters, etc.
:::

---

## Metrics reference

| Model | cos | mae | Inference latency |
|-|-|-|-|
| visual | 0.99951 | 0.02541 | \~20.1ms |
| action | 0.99999 | 0.00258 | \~4.5ms |

| **Inference frame rate** | **BPU average** | **BPU peak** |
|-|-|-|
| 2.5hz | 8.38% | 47.5% |
| 25hz | 29.64% | 63.25% |

:::warning
To lower the device threshold required for quantization, this case splits the model into visual and action parts, and denoising invokes the model multiple times, so performance is slightly lower than the paper's numbers. The paper's native method exports the whole model together; to achieve the paper's performance, follow the method in the paper.
:::

---

## Troubleshooting

| Issue | Cause | Solution |
|-|-|-|
| 4-core action cannot run inference | Explicit L2M is required | Set `HB_DNN_USER_DEFINED_L2M_SIZES=6:6:6:6` |
| Robotic arm barely moves | Post-processing arm weights use default values | Determine w_acc / w_jerk for your robot |
| Abnormal actions | Images are sent to the model in the wrong order | Keep the camera order consistent across training/quantization/deployment (= config.json rgb_key) |
| On-device NormProcessor crashes | norm_stats is missing the state entry | Regenerate it with extract_calib.py (state + actions are now produced together) |
| Calibration data extraction fails | Dataset format mismatch | Prepare the data in LeRobot v2.1 format |