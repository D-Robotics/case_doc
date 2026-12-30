---
title: "RTPolicy S600 叠毛巾（真机）"
description: "在 RDK S600 上完成 RTPolicy 实时多视角视觉运动策略（Multi-View Visuomotor Policy）的训练、量化编译与板端部署运行全流程。"
sidebar_position: 4
sidebar_label: 4.4 RTPolicy S600 叠毛巾（真机）
---

# 4.4 RTPolicy S600 叠毛巾（真机）

## 简介

**RTPolicy** 是地瓜机器人推出的实时多视角视觉运动策略（Multi-View Visuomotor Policy），面向机器人在边缘设备上的高精度操作。针对视觉骨干过重、多视角 token 过多与动作生成需多步迭代带来的高延迟，它通过视角感知特征融合在压缩之前完成跨视角信息交互，再由视觉压缩把多视角 token 压到少量场景 token，配合少步流匹配动作生成显著降低推理开销。官方在 RoboTwin 2.0 全部 50 个任务上平均成功率达 52.26%（pi0 为 46.4%），真机双臂平均 72.0%；在 RDK S600 上实现 32.9hz 的实时推理。本文将以叠毛巾为例，介绍其在 RDK S600 上的训练、量化与部署全流程。

## 流程总览


```text
训练与推理（RTPolicy）
   RTPolicy：DINOv3-ConvNext-B + DiT Flow-Matching（无语言）
   train                      → 模型训练
   openloop                   → 原生模型开环测试
   rtpolicy_deploy            → 原生模型真机测试
        │ 
        ▼
量化与编译（OELLM 2.0.0）
   extract_calib.py    → 从 LeRobot 数据集提取 VLA 校准数据
   rtp_quant.py doctor        → 环境自检
   rtp_quant.py build         → 校准 → export → convert → compile → link → HBM
   rtp_quant.py check         → 数值验收 + 性能报告
   rtp_quant.py pack          → 产物打包
        │ 
        ▼
板端部署与运行
   openloop                   → 板端 HBM 开环精度验证
   start_server.sh            → 板端 HBM 真机测试
```

## 运行效果

<video controls width="100%" preload="metadata">
 <source src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-effect.mp4" type="video/mp4" />
 您的浏览器不支持 video 标签。
</video>



## 训练与推理

### 环境准备

| 用途 | conda 环境 | 说明 |
|-|-|-|
| 训练 | rtpolicy | RTX 5090 / CUDA 13.3 / Python 3.10 / torch 2.7 / lerobot 0.3.3 |

在训练主机上依次完成以下操作：

1. 创建并激活 `rtpolicy` conda 环境（需一并安装 FFmpeg 7，供 TorchCodec 加载动态库）：

    ```bash
    conda create -n rtpolicy python=3.10 "ffmpeg=7.*"
    conda activate rtpolicy
    ```

2. 克隆 RTPolicy 仓库并安装依赖（RTX 5090 需安装支持 sm_120 的 cu128 构建）：

    ```bash
    git clone https://github.com/D-Robotics-AI-Lab/RTPolicy.git
    cd RTPolicy
    python -m pip install \
        torch==2.7.1+cu128 torchvision==0.22.1+cu128 \
        --index-url https://download.pytorch.org/whl/cu128
    python -m pip install -r requirements.txt
    ```

3. 登录 huggingface 并拉取 dinov3 视觉模块预训练权重（该仓库需申请，拉取时确保网络通畅，或者更换 hf 源）：

    ```bash
    hf download facebook/dinov3-convnext-base-pretrain-lvd1689m \
      --local-dir pretrained/dinov3-cnn-base
    ```

    视觉模块预训练权重位于 `pretrained/dinov3-cnn-base/`，其中包含 `config.json` 和 `model.safetensors`。

:::tip
（可选）用 wandb 看训练曲线：在训练主机上激活 `rtpolicy` 环境后执行 `wandb login YOUR_API_KEY`。
:::

### 数据准备

:::warning
训练使用 LeRobot **v2.1** 数据格式，若已有数据是 3.0 版本请先转换。
:::

LeRobot v2.1 数据集的目录结构如下：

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

:::warning 键名一致
键名需与你的训练配置保持一致。
:::

首次使用交付包时，先下载并解压功能包（已解压可跳过）：

```bash
wget https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s600_demo/rtpolicy_deploy.tar.gz
tar zxvf rtpolicy_deploy.tar.gz
```

用交付包下的脚本 `scripts/remap_lerobot_keys.py` 把已有 LeRobot 数据集转成 RTPolicy 兼容格式（键名 remap 如 `observation.images.head_camera→head_cam`、`observation.state→state`）。指令如下（将 `<原生数据路径>`、`<数据集输出路径>` 替换为实际路径）：

```bash
cd rtpolicy_deploy
python3 scripts/remap_lerobot_keys.py \
    --src <原生数据路径> --dst <数据集输出路径>
```

### 配置文件准备

在 `RTPolicy/configs/rtpolicy_train/` 下增加一份你机器人的配置。

:::tip 说明
示例文件为 `dit_fm_dinov3cnnb_3v_piper.yaml`，piper 双臂 3 视角，换成你的机器人/相机数对应配置。
:::

示例配置如下：

```yaml
defaults:
  - policy_config/dit_fm
  - robot_config/piperx_3v                       #可复用piperx_3v文件
  - dataset_config/demo_separated_dataset
  - observation_config/dinov3cnnl_3v_cnn_b       # DINOv3 ConvNeXt-Base（官方真机用 Base，不是 Large）
  - _self_

# ---- 对齐官方真机的三项 ----
horizon: 46            # 官方 platform 设置 H=46（论文 §V-A Table VI）；RoboTwin 配方 32、仓库默认 8
n_obs_steps: 1         # 官方 1（RoboTwin 配方 3）；决定 pad_before 与 state 历史
optimizer:
  lr: 2e-4             # 官方真机 lr=2e-4（微调配方 2e-5）

# ---- 官方 batch=256；8×5090 32G 先保守取 128（建议 16/卡） ----
train_batch_size: 128

# ---- 推理步数：默认 10，改 4 让训练期 val 采样与部署(ONNX/HBM NFE=4)口径一致 ----
model:
  noise_scheduler:
    num_inference_timesteps: 4

train_dataset:
  pad_after: 44        # 46-1-1 = 44 = horizon - pad_before - 1

output_dir: ${base_dir}_dinov3cnnb_3v_piper

# wandb 默认关闭
# 需要时命令行加 report_to=wandb 或 WANDB_MODE=offline。
report_to: null

```

**关键配置说明**： policy / observation / robot / dataset 四份子配置。

| 配置文件 | 关键内容（示例值） |
|-|-|
| `policy_config/dit_fm.yaml` | <ul><li>horizon=46</li><li>n_obs_steps=1</li><li>hidden_size=2048</li><li>depth=8</li><li>num_heads=32</li><li>flow-matching num_inference_timesteps</li><li>prediction_type=velocity</li><li>batch / epoch</li></ul> |
| `robot_config/piperx_3v.yaml` | <ul><li>image_shape [3,480,640]</li><li>obs: 各相机 + state[N]</li><li>action 各分量均 N 维</li></ul> |
| `observation_config/dinov3cnnl_3v_cnn_b.yaml` | <ul><li>backbone_target=dinov3cnn</li><li>dim_2d=1024</li><li>backbone_path=pretrained/dinov3-cnn-base</li><li>mv_fuser num_views</li></ul> |
| `dataset_config/demo_separated_dataset.yaml` | <ul><li>rgb_key 取自 obs_encoder（相机顺序）</li><li>val_ratio</li><li>pad_after</li></ul> |

### 训练命令

**单卡 / 多卡**：按实际数据集路径和名称修改 `train_dataset.path`、`train_dataset.task` 后执行；单卡与多卡训练命令如下，`dataloader_num_workers` 与 `train_batch_size` 请根据显卡情况设置：

```bash
conda activate rtpolicy && cd RTPolicy
export PYTHONPATH=$PWD HF_HUB_OFFLINE=1
#data_path/dataset_name组成数据集路径
#dataloader_num_workers，train_batch_size请根据显卡情况设置

#单卡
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

#多卡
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

:::tip 训练资源参考
- 8 × RTX 5090 32GB + i9-14900KF
- 数据 35 s × 300 条
- 100 epochs
- batch 128
- 约 45 h
:::

### 产物

训练完成后，checkpoint 输出目录结构如下：

```text
checkpoints/<exp_name>/dit_fm_dinov3cnnl_3v/checkpoint-xxxxx
├── config.json            # 模型配置
├── model.safetensors      # 模型权重
└── ema/model.safetensors
```

### 开环测试

不接机械臂，跑原生模型与 GT 对比。尚未获取功能包时，请先按数据准备章节下载并解压；已解压时，直接激活环境并进入已有目录执行开环测试：

```bash
#运行开环测试
conda activate rtpolicy
cd rtpolicy_deploy
python3 -m pc openloop  \
       --model   <model_path>   \
       --dataset <dataset_path>  \
       --episode <episode>
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-openloop-terminal-log.png" alt="原生模型开环测试终端运行日志" style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-openloop-action-comparison.png" alt="原生模型开环测试预测动作与真实动作对比图" style={{ width: '100%' }} />

### 实机测试

此处用于验证原生模型的实机效果，控制载体为松灵 PIPER 机械臂。

:::warning
此案例服务端（模型推理）在主机端，客户端（请求+控制）在 S600 板端，需保证两者通信延迟极低，建议两者在同一局域网下，或者自行迁移客户端到主机测试。
:::

**环境准备**

```bash
#把客户端代码传到S600板端
scp -r rtpolicy_deploy/client root@<S600_ip>:<path>

#PC端：获取rtpolicy_deploy功能包并解压（若已在数据准备章节解压则跳过）
wget https://archive.d-robotics.cc/downloads/rdk_demo/rdk_s600_demo/rtpolicy_deploy.tar.gz
tar zxvf rtpolicy_deploy.tar.gz
```

**相机与机械臂配置（该步骤都在 S600 侧操作）**

- **相机**


  ```bash
  #查询 Serial Number 前需先加载 ROS 2 环境
  source /opt/ros/jazzy/setup.bash
  
  #查询 Serial Number，该序列号在相机配置 -launch.yaml 中将会用到
  rs-enumerate-devices | grep Serial
  ```

  <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-camera-serial-numbers.png" alt="查询相机 Serial Number 的终端输出" style={{ width: '100%' }} />
- **机械臂**

  查看当前 CAN 设备，按实际左右臂情况重命名并配置波特率，然后启动 CAN 设备并查询状态：

  ```bash
  #查看当前存在的can设备
  ip link show
  
  #对 CAN 进行重命名，根据实际左右臂情况更改以下指令，机械臂名称为 can_left 和 can_right
  sudo ip link set canx name can_left
  sudo ip link set canx name can_right
  
  #完成 CAN 设备重命名后，配置 CAN 波特率
  sudo ip link set can_left type can bitrate 1000000
  sudo ip link set can_right type can bitrate 1000000
  
  #启动左右机械臂的 CAN 设备
  sudo ifconfig can_left up
  sudo ifconfig can_right up
  
  #查询 CAN 设备是否已启动
  ifconfig
  ```

  | 配置项 | 配置位置 / 操作 |
  |-|-|
  | 机械臂配置 | client/config/control.yaml 下的 arms.can_ports / 更换为真实 CAN 名称 |
  | 相机配置 | client/config/control.yaml 下的 serials.\* / 更换为真实相机序号 |

**运行功能**

先在 PC 端启动推理服务：

```bash
#PC端：启动推理服务
conda activate rtpolicy
cd rtpolicy_deploy
python3 -m pc serve \
        --host <S600_ip> \
        --port 30005 \
        --model <model_path> \
        --rtc \
        --rtc-mode guided
```

再在 S600 端侧启动客户端：

```bash
#S600端侧：启动客户端，ctrl+C结束后，机械臂会回到home位置
cd <client_path>

#设置环境会下载依赖，需联网
bash setup.sh

#启动客户端
bash start_client.sh
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-serve-inference-terminal.png" alt="实机测试推理服务终端启动与运行日志" style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-client-start-log.png" alt="S600 板端客户端启动日志" style={{ width: '100%' }} />



## 量化与编译

### 环境准备

下载 OELLM 工具链，创建 `oellm` conda 环境并安装 PyTorch 与 SDK 依赖：

```bash
#获取工具链
wget https://archive.d-robotics.cc/toolchain/llm/s100_s600_llm/llm_2.0.0/D-Robotics_LLM_2.0.0_S600_S100_SDK.tar.gz

#创建conda环境
conda create -n oellm python=3.10 -y
pip install torch==2.8.0+cu128 torchvision torchaudio==2.8.0 --index-url https://download.pytorch.org/whl/cu128
pip install D-Robotics_LLM_2.0.0_S600_S100_SDK/package/host/*.whl          # horizon / hbdk / hbm
pip install -r D-Robotics_LLM_2.0.0_S600_S100_SDK/llm_compression/requirements.txt
# pip install --force-reinstall setuptools==80.10.2
```

:::warning
参考版本组合：torch 2.8.0+cu128 + horizon_plugin_pytorch 3.3.5 + hbdk4 4.14.1a2
:::

### 校准数据提取

在 `rtpolicy` 环境中运行 `extract_calib.py`，从训练的数据集中抽帧，生成 `calib_data`：

```bash
conda activate rtpolicy
#提示词在本项目中不会用到，随意填写即可
cd rtpolicy_deploy
python scripts/extract_calib.py --ckpt <模型路径> \
  --dataset-root <lerobot 数据集路径> \
  --prompt <任务提示词> --output-dir <输出路径> --num-samples 30
```

产物：

- `calib_data/image/<sid>/image_{0..V-1}.jpg`
- `calib_data/action/<sid>/{state,action,x_t}.npy`
- `calib_data/prompt.json`
- `calib_data/norm_stats.json`

### 量化

```bash
#量化前，通过环境变量设置模型路径，校准数据路径、产物存放路径以及SDK路径
export RTPOLICY_CKPT=<checkpoint 路径>
export RTPOLICY_CALIB_DATA=<calib_data 路径>
export RTPOLICY_OUT_ROOT=<产物存放路径>
export OE_LLM_SDK=<D-Robotics_LLM_2.0.0_S600_S100_SDK 路径>
cd <rtpolicy_s600 路径>

#激活环境
conda activate oellm

#量化编译+验证
#环境自检（SDK 版本 / 工具链 / 数据 / 内存）
python rtp_quant.py doctor
#通过指定 vis/action 确定编译哪个模型，jobs 默认设置为 16，可根据自己机器情况更改 rtpolicy_deploy/pipeline/specs.py 下的 jobs
python rtp_quant.py build vis3_a16/action4                # calib → export → convert → compile
python rtp_quant.py check vis3_a16/action4                # 给出模型性能，BPU覆盖率，fake-quant精度（需要稍等一会）
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-vis3-a16-quant-check.png" alt="vis3_a16 量化校验结果" style={{ width: '100%' }} />

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-action4-quant-check.png" alt="action4 量化校验结果" style={{ width: '100%' }} />

**本方案的量化说明**：

量化设备：RTX 5090 + i9-14900KF

| 模块 | 图形态 | 核数 | 量化时间 | 说明 |
|-|-|-|-|-|
| `vis3_a16` | 视角融合视觉单图 | 3 | 58 min（jobs=16） | feature int16 / weight int8（A16） |
| `action4` | 动作塔单步图 | 4 | 65 min（jobs=16） | host 侧跑 Euler 去噪循环 |

**产物：**

```bash
$RTPOLICY_OUT_ROOT/<模块名称>/xxxx.hbm          # 编译产物
```

**板端部署包打包：**

```bash
#将模型，依赖库，配置文件等内容打包，产物放在 $RTPOLICY_OUT_ROOT/board 下
#可通过--episode-dataset <dataset_path> --with-episode x指定用于板端开环测试的数据集
python rtp_quant.py pack --with-episode x --episode-dataset <dataset_path>
```

内容如下：

| **文件名** | **内容** |
|-|-|
| model | 模型文件 |
| lib | SDK 动态库 |
| include | SDK 头文件 |
| src | 插件源码与配置 |
| demo | 预编译内容与动态库 |
| server | 服务脚本 |
| openloop | 板端开环测试脚本 |
| openloop_data | 打包的 xxx 数据集 |
| config | ckpt 配置与任务提示词 |
| tools | 工具脚本 |


## 板端部署与运行

### 环境搭建


```bash
# 将2.3量化流程中pack打包的内容放到板端，并解压
tar zxvf rtpolicy_s600_board.tar.gz
cd rtpolicy_s600_board

# 设置环境
source env.sh 4
bash setup.sh

# 首次需要编插件（已编过可跳过）
cd src && ./build.sh && cd ..
```

### runtime 配置（rtpolicy_runtime.json）

| 字段 | 说明 |
|-|-|
| runtime_type | 必须等于插件注册名 `RtpolicySdk` |
| model.denoise_num | 去噪步数 |
| model.model_runner.visual / action | 视觉 / 动作 HBM 名 |
| model.backends.\* | 核分配 + L2M（`HB_DNN_USER_DEFINED_L2M_SIZES=6:6:6:6`） |
| model.euler_step | true = 图外 Euler 由 host 侧做 |
| interface.action_horizon / raw\_\*\_size | chunk 长度 / 动作维度 |
| processing.use_absolute_action | 绝对动作，不做 delta 叠加 |

### 策略插件（rtpolicy_policy.cc）

继承 `oellm::vla::VlaPolicy`，`OELLM_REGISTER_VLA_POLICY("RtpolicySdk", ...)`。几何常量全部来自 `rtpolicy_config.h`（gen_config.py 生成）。

- **Init**：加载视觉 + 动作两个 HBM + norm_stats。
- **Run**：Vision 1 次 → state 归一化 → 噪声初始化 → Action N 步 Euler → 反归一化。

### 开环测试

不接机械臂，逐帧跑 HBM 与 GT 对比：

先指定 `openloop` 下用于开环测试的数据路径，再运行开环测试脚本：

```bash
#需指定openloop下用于开环测试的数据路径
python3 openloop/openloop.py --eval-data openloop_data/<eval_epxxxx> --samples 0
```

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/samples/s600/zh/rtpolicy-board-openloop-result.png" alt="板端 HBM 开环测试预测与真实动作对比图" style={{ width: '100%' }} />

### 实机测试

**环境准备**
环境准备主要需要配置相机序列号与机械臂 CAN 名称，请参考阶段一「实机测试」（原 1.7 节）中的相机与机械臂配置。


**运行功能**
控制端采集相机 + 臂状态，板端 runtime 作 TCP client 连回（`:30005`），控制端做轨迹拼接后驱动机械臂。

```bash
# 启动服务端（模型推理）
cd rtpolicy_s600_board
bash start_server.sh

# 另开终端，启动客户端（相机 + 机械臂）
cd rtpolicy_s600_board
bash start_client.sh              
```

**架构组成**
- 控制端：协议、异步推理、夹爪时序集成、轨迹拼接（C2 + piecewise-jerk QP）、定频线性插值执行、相机/臂后端、记录。
- 服务端：协议、数据处理、模型推理。

:::warning
关键参数见 `rtpolicy_s600_board/client/config/control.yaml`，默认提供叠毛巾任务参数，若更换其他任务请根据实际任务情况调整，包括推理帧率，控制帧率，后处理参数等。
:::

---

## 指标参考

| 模型 | cos | mae | 推理耗时 |
|-|-|-|-|
| visual | 0.99951 | 0.02541 | \~20.1ms |
| action | 0.99999 | 0.00258 | \~4.5ms |

| **推理帧率** | **BPU 平均值** | **BPU 峰值** |
|-|-|-|
| 2.5hz | 8.38% | 47.5% |
| 25hz | 29.64% | 63.25% |

:::warning
为降低量化过程所需设备门槛，本案例将模型拆分成 visual 与 action 两部分，且去噪会多次调用模型，所以性能会比论文的数据略低。论文原生方法则将整个模型一起导出，如需达到论文性能，请按照论文提供的方式操作。
:::

---

## 问题与解决方法

| 问题 | 原因 | 解决 |
|-|-|-|
| 4 核 action 无法推理 | 需显式 L2M | 设置 `HB_DNN_USER_DEFINED_L2M_SIZES=6:6:6:6` |
| 机械臂臂几乎不动 | postprocess 臂权重用了默认值 | 按机器人确定 w_acc / w_jerk |
| 动作异常 | 图像送模型顺序错误 | 训练/量化/部署三处相机顺序保持一致（= config.json rgb_key） |
| 板端 NormProcessor 崩溃 | norm_stats 缺 state 项 | 用 extract_calib.py 重新生成（已同时产出 state + actions） |
| 校准数据提取失败 | 数据集格式不匹配 | 准备 LeRobot v2.1 格式的数据 |
