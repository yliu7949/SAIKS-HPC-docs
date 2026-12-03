---
icon: material/package
---

# 常用软件 {#software}

## PyTorch {#pytorch}

PyTorch 是一个基于 Python 的科学计算包，主要面向两类人群：

- 替代 NumPy 来使用 GPU 的强大计算能力
- 提供最大灵活性和速度的深度学习研究平台

作为当前最流行的深度学习框架之一，PyTorch 具有以下特点：

- **动态计算图**：更直观的调试和模型构建体验
- **强大的 GPU 加速**：完善的 CUDA 支持
- **丰富的生态系统**：torchvision、torchaudio 等扩展库
- **生产就绪**：通过 TorchScript 实现模型部署

### 基于 Conda 安装 PyTorch

```shell
# 加载 Anaconda 模块
ml Anaconda3/2025.06

# 创建名为 py312 的 conda 环境
conda create -n py312 python=3.12 -y

# 激活刚刚创建的名为 py312 的环境
conda activate py312
```

![安装 PyTorch](http://cdn.gleamoe.com/saids/pytorch.png%40same.webp)

图 1. [PyTorch 官网](https://pytorch.org/get-started/locally/)提供的安装命令
{: .caption }

```shell
# 使用官网提供的命令安装 pytorch
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu129
```

### 使用 PyTorch

这里给出一个简单的例子。

!!! note "示例代码文件：test.py"

    ```python
    import torch
    print(torch.cuda.is_available())
    print(torch.cuda.device_count())
    
    if torch.cuda.is_available():
        tensor_gpu = torch.rand(3, 3).cuda()
        print(tensor_gpu)
    ```

!!! note "作业提交脚本：submit_L40.sh"

    ```shell
    #!/bin/bash
    #SBATCH -J Pytorch_Test
    #SBATCH -p L40
    #SBATCH --gres=gpu:L40:7
    #SBATCH -o %j.out
    #SBATCH -e %j.err
    
    # 加载必要模块
    module purge
    module load Anaconda3
    
    source activate
    conda activate py312
    
    # 运行测试程序
    echo "开始 Pytorch 测试..."
    python test.py
    ```

使用 `sbatch submit_L40.sh` 命令提交作业后，可以在生成的 `.out` 文件中查看运行结果：

```shell
开始 Pytorch 测试...
True
7
tensor([[0.8080, 0.4660, 0.8196],
        [0.4500, 0.8270, 0.9302],
        [0.8101, 0.3835, 0.6736]], device='cuda:0')
```

## Apptainer {#apptainer}

本集群不向普通用户开放 Docker，可通过 Apptainer 运行容器。登录节点和计算节点均可使用 `ml apptainer/1.5.5` 加载模块。

### 制作 SIF 镜像文件

在能访问镜像仓库的环境中，使用 [crane](https://github.com/google/go-containerregistry/tree/main/cmd/crane) 下载 `linux/amd64` 镜像（只运行 Python 示例时，下载 `python-3.12.tar` 即可）：

```shell
crane pull --platform linux/amd64 mirror.gcr.io/library/python:3.12-slim python-3.12.tar
crane pull --platform linux/amd64 nvcr.io/nvidia/cuda:12.4.1-base-ubuntu22.04 cuda-12.4.1.tar
```

在登录节点创建镜像目录：

```shell
mkdir -p "$HOME/containers"
```

将镜像归档[通过 SFTP 上传](login.md)到该目录，再从登录节点通过 Slurm 申请计算节点会话：

```shell
srun -p L40 -N 1 -n 1 --mem=2G -t 00:10:00 --pty bash -l
```

进入计算节点后，加载模块，将 Python 镜像归档转换为 SIF 文件，并查看容器内的 Python 版本：

```shell
ml apptainer/1.5.5
apptainer --version
apptainer build "$HOME/containers/python-3.12.sif" "docker-archive:$HOME/containers/python-3.12.tar"
apptainer exec "$HOME/containers/python-3.12.sif" python --version
```

SIF 文件可重复使用，已有兼容镜像时也可直接上传到镜像目录。运行 `apptainer shell "$HOME/containers/python-3.12.sif"` 可进入容器的交互式 Shell，输入 `exit` 退出。

### 挂载宿主机目录

在同一个计算节点会话中，使用 `--bind 源目录:容器内目录` 将 `~/apptainer-demo` 挂载到容器内的 `/work`，再从宿主机读取容器写入的 `result.txt`：

```shell
mkdir -p "$HOME/apptainer-demo"
apptainer exec --bind "$HOME/apptainer-demo:/work" \
    "$HOME/containers/python-3.12.sif" \
    python -c 'from pathlib import Path; Path("/work/result.txt").write_text("Hello from Apptainer\n")'
cat "$HOME/apptainer-demo/result.txt"
```

预期输出为 `Hello from Apptainer`。

### 通过 Slurm 运行 GPU 容器

继续在该计算节点会话中将 CUDA 镜像归档转换为 SIF 文件，完成后输入 `exit` 返回登录节点：

```shell
apptainer build "$HOME/containers/cuda-12.4.1.sif" "docker-archive:$HOME/containers/cuda-12.4.1.tar"
exit
```

使用下方脚本在 L40 分区申请 1 张 GPU，并通过 `--nv` 让容器访问 GPU 和驱动库：

!!! note "作业提交脚本：apptainer-gpu.sh"

    ```shell
    #!/bin/bash -l
    #SBATCH -J apptainer-gpu
    #SBATCH -p L40
    #SBATCH -N 1
    #SBATCH -n 1
    #SBATCH --mem=2G
    #SBATCH --gres=gpu:1
    #SBATCH -t 00:05:00
    #SBATCH -o apptainer-gpu-%j.out

    set -e
    ml apptainer/1.5.5
    srun apptainer exec --nv "$HOME/containers/cuda-12.4.1.sif" nvidia-smi -L
    ```

在登录节点运行 `sbatch apptainer-gpu.sh` 提交作业，完成后在 `apptainer-gpu-<作业 ID>.out` 中查看 GPU 识别结果（如 `GPU 0: NVIDIA L40`）。
运行自己的程序时，将 `nvidia-smi -L` 替换为镜像内的程序命令。

更多用法请参阅 [Apptainer 用户指南](https://apptainer.org/docs/user/latest/)。
