---
icon: material/frequently-asked-questions
---

# 常见问题 {#faq}

## 作业与调度 {#job-scheduling}

Q1.1：为什么使用 `sinfo` 命令查看对应的分区有空闲节点，但是我的作业却还在排队？

A1.1：在 Slurm 作业调度系统中，调度器会为高优先级作业预留资源，以确保其顺利运行，同时兼顾其他优先级作业的调度。

## 集群访问 {#cluster-access}

Q2.1：校外是否可以访问计算集群？

A2.1：计算集群仅对校园网开放。校外用户可先通过 [iWAN 校园隧道](https://mail.ustc.edu.cn/notice/iwan/)接入校园网，再按照[集群登录指南](guideline/login.md)连接计算集群。教师用户也可以使用[中国科学技术大学网络 OpenVPN 系统](https://openvpn.ustc.edu.cn/)在校外访问计算集群。
<del>无法使用学校 OpenVPN 系统的用户可以使用[中国科学技术大学 WebVPN 系统](https://wvpn.ustc.edu.cn/) 访问 SCOW 算力平台，
通过网页 Shell 功能实现集群的访问。</del>
其他用户可以使用<a href="https://vlab.ustc.edu.cn/" target="_blank" rel="noopener noreferrer"> Vlab 实验中心</a>的虚拟机，通过<a href="https://201.ustclug.org/dev/ssh/#port-forwarding" target="_blank" rel="noopener noreferrer"> SSH 端口转发</a>搭建跳板机，从而实现校外访问计算集群。

Q2.2：无法连接至集群时，应如何排查登录故障？

A2.2：请先确认是否处于校园网环境——集群仅限校园网内访问。尝试 ping 集群登录节点地址，若无法 ping 通，建议检查和切换网络环境后重试。
可通过 `ssh -vvv` 命令查看详细的连接调试信息，有助于定位具体错误原因。如问题仍未解决，请私信联系集群管理员并提供相关报错信息。

## 网络 {#networking}

Q3.1：在登录节点下载安装包时网络错误？如何访问互联网资源？

A3.1：执行 `ping sfd.org`，若 ping 通则说明已可访问校外互联网，可直接下载安装包。若无法访问校外网络，请参考 <a href="https://lug.ustc.edu.cn/wiki/scripts/wlt/#%E4%BD%BF%E7%94%A8-curl" target="_blank" rel="noopener noreferrer">USTCLUG 网络通脚本</a> 编写 shell 脚本登录自己的网络通账号，执行脚本后即可正常访问互联网资源。

Q3.2：计算节点如何访问互联网资源？

A3.2：在登录节点登录自己的网络通账号后，计算节点同登录节点均可访问互联网资源。

## 软件使用 {#software-usage}

Q4.1：可否安装 CUDA 12.8？

A4.1：用户可通过 conda 在个人环境中安装特定版本的 CUDA Toolkit。请参考 <a href="https://201.ustclug.org/advanced/cuda/#cuda-conda" target="_blank" rel="noopener noreferrer">使用 Conda 安装 CUDA</a>。

## 存储 {#storage}

Q5.1：登录集群时报错 "Disk quota exceeded"，导致无法登录，应如何解决？

A5.1：该错误表明家目录使用量已超过磁盘配额限制。<del>通过 SCOW 平台的“文件管理”功能手动删除家目录中不必要的文件以释放空间。</del>
请先私聊集群管理员说明当前情况，由管理员临时扩大你的存储配额以恢复登录。成功登录后，应尽快清理家目录中不必要的文件，使存储使用量恢复到原有配额限制范围内。
