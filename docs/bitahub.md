---
icon: material/monitor-dashboard
---

# BitaHub 计算门户 {#bitahub}

使用 BitaHub，您可以在浏览器中[提交作业](#submit-job)、[打开终端](#shell)、[启动交互式应用](#apps)或[使用图形化桌面](#desktop)。

## 登录控制台 {#login}

!!! info "BitaHub 登录地址：<a href="http://bitahub.saids.hpc.gleamoe.com/heros/login" target="_blank" rel="noopener noreferrer">http://bitahub.saids.hpc.gleamoe.com/heros/login</a>"

校外访问请先按[集群访问说明](faq.md#cluster-access)接入校园网。

**主账号**可在默认页面使用账号名或邮箱登录。

!!! tip "提示"

    **子账号只能使用账号名登录**，请忽略输入框中的“或邮箱”提示。

1. 点击登录页底部“其他登录方式”下的**子账号**。

    [![默认登录页底部的“子账号”入口](https://cdn.gleamoe.com/saids/bitahub/login-switch.jpg){ width="390" }](https://cdn.gleamoe.com/saids/bitahub/login-switch.jpg)

2. 依次填写**租户名称**、**账号名**和登录密码。

    [![子账号登录页依次填写租户名称、账号名和密码，第二栏不支持邮箱](https://cdn.gleamoe.com/saids/bitahub/login.jpg){ width="460" }](https://cdn.gleamoe.com/saids/bitahub/login.jpg)

3. 点击**登录**。

## 提交 GPU 作业 {#submit-job}

下面以单卡作业 `gpu_check` 为例，查看计算节点的主机名和可见的 GPU 型号。

在左侧选择**超算服务 → 任务记录**，点击**创建**。

[![任务记录页的创建按钮、作业名称搜索框和任务筛选标签](https://cdn.gleamoe.com/saids/bitahub/jobs.jpg)](https://cdn.gleamoe.com/saids/bitahub/jobs.jpg)

### 选择计算资源 {#resources}

1. “资源分区”选择**科大集群**。点击“队列”右侧的箭头，选中 `RTX4090`，点击**确定**。队列列表中的数字依次表示资源总量和剩余量。

    [![队列列表中选中的 RTX4090 及节点总数和剩余数](https://cdn.gleamoe.com/saids/bitahub/queue.jpg){ width="640" }](https://cdn.gleamoe.com/saids/bitahub/queue.jpg)

2. QOS 保留当前账号的默认选项。节点数填 `1`，单节点 CPU 核心数填 `8`，单节点计算卡数填 `1`，单节点内存填 `64000` MB。其他队列的资源搭配可参考[分区设置](cluster.md#slurm-partition)。

    [![单节点单卡作业的队列、QOS、CPU 核心数、计算卡数和内存设置](https://cdn.gleamoe.com/saids/bitahub/resources.jpg)](https://cdn.gleamoe.com/saids/bitahub/resources.jpg)

### 填写运行命令 {#command}

将以下脚本粘贴到“命令”框中。

```bash
#!/bin/bash
hostname
nvidia-smi -L
```

[![在命令编辑框中填写查看主机名和 GPU 型号的 Shell 脚本](https://cdn.gleamoe.com/saids/bitahub/command.jpg){ width="540" }](https://cdn.gleamoe.com/saids/bitahub/command.jpg)

!!! warning "脚本中的参数优先"

    如果脚本里的 `#SBATCH` 参数与表单冲突，平台以脚本为准。右侧的费用预估只反映表单配置。复用已有的 [Slurm 脚本](guideline/slurm.md#sbatch)时，请先核对队列、资源数量和运行时限。

### 设置工作目录并提交 {#workdir}

1. “任务名称”填 `gpu_check`。点击“工作目录”右侧的箭头，选择可写目录。运行自己的程序时，可先[通过 SFTP 上传代码和数据](guideline/login.md#sftp)，再选择代码所在目录。
2. 保留默认输出文件名，将“运行时限”设为 `5` 分钟。超过时限，系统会终止作业。
3. 如需保留脚本，勾选“保存作业提交文件”。本例会在工作目录中生成 `gpu_check.sh`。
4. 核对资源和费用预估，点击**确认**，作业进入调度队列。

[![基础信息中的工作目录入口、输出文件名、运行时限和保存脚本选项](https://cdn.gleamoe.com/saids/bitahub/job-info.jpg)](https://cdn.gleamoe.com/saids/bitahub/job-info.jpg)

!!! tip "选择目录时提示“没有文件系统数据”"

    打开**存储管理 → 文件存储中心**，确认资源分区为“科大集群”。如果列表仍为空，请联系管理员确认账号的存储权限。选择交互式应用的日志路径时也可以这样排查。

## 查看作业与日志 {#job-status}

在**任务记录**中，选择**未结束任务**查看排队和运行中的作业。如果找不到 `gpu_check`，请切换到**全部任务**，按作业名称搜索。点击任务名称即可查看详情。

- 在**任务详情**中核对申请的资源、作业状态和运行时间。如需提前结束作业，点击右上角的电源图标。
- 在**资源监控**中查看作业运行期间的资源使用情况。
- 在**日志**中查看程序输出和报错。示例运行成功后，标准输出中应有计算节点名和 GPU 型号。

日志也保存在工作目录中。默认文件名里的 `%j` 会替换为**调度器任务 ID**。例如，作业号为 `12345` 时，标准输出写入 `job.12345.out`，报错写入 `job.12345.err`。

## 网页命令行 {#shell}

选择**超算服务 → 命令行**，选中**科大集群**，点击**打开 Shell**，即可连接登录节点。

[![选择科大集群后，点击打开 Shell](https://cdn.gleamoe.com/saids/bitahub/shell.jpg){ width="620" }](https://cdn.gleamoe.com/saids/bitahub/shell.jpg)

在终端中运行 `squeue -u "$USER"` 可查看自己排队和运行中的作业。登录节点只用于管理文件、编辑脚本和提交作业。训练或调试程序请先[申请计算资源](guideline/slurm.md#salloc-and-srun)。

## 交互式应用 {#apps}

需要在浏览器里运行 Notebook 或编辑代码时，可在**超算服务 → 交互式应用**中选择 JupyterLab、VS Code 或 MATLAB。

[![MATLAB、JupyterLab 和 VS Code 应用卡片右下角的创建按钮](https://cdn.gleamoe.com/saids/bitahub/apps.jpg)](https://cdn.gleamoe.com/saids/bitahub/apps.jpg)

1. 点击应用卡片右下角的**创建**，按需[选择队列和计算资源](#resources)。
2. 填写任务名称和运行时限，选择可写的**日志路径**，点击**确认**。
3. 在**任务记录**中等待任务进入运行状态，再打开对应的应用会话。用完后保存文件，在任务详情页停止任务，释放计算资源。

## 图形化桌面 {#desktop}

1. 选择**超算服务 → 图形化桌面**，点击**创建桌面**。
2. 选择**科大集群**，填写图形名称，例如 `xfce_demo`。桌面类型选 **Xfce**，按需设置运行时限，点击**确定**。
3. 状态变为“运行中”后，点击**进入**。使用完毕后保存文件，返回桌面列表点击**停止**。

[![创建名为 xfce_demo、运行时限为 60 分钟的 Xfce 桌面](https://cdn.gleamoe.com/saids/bitahub/desktop.jpg){ width="540" }](https://cdn.gleamoe.com/saids/bitahub/desktop.jpg)

同一登录节点上，每种类型的桌面最多创建一个，最长运行 7 天。**删除桌面不会取消已提交的作业**。如需结束作业，请到[任务记录](#job-status)中单独停止。

## 查询费用 {#billing}

点击控制台右上角的**费用**查看账户余额和可用额度。在**消费账单**中按扣费时间筛选，或用交易编号查询单笔费用。计费规则见[集群计费标准](cluster.md#billing-standards)。

[![消费账单中的交易编号搜索框和扣费时间筛选器](https://cdn.gleamoe.com/saids/bitahub/bill.jpg)](https://cdn.gleamoe.com/saids/bitahub/bill.jpg)

如需按作业号核对费用，可在飞书网页[查询历史作业费用](cluster.md#job-cost-history)。
