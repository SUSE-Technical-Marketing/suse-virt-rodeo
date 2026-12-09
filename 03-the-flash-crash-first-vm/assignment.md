---
slug: the-flash-crash-first-vm
id: 09d4eiczcvaw
type: challenge
title: '<span id="assignment.33" lang="zh" hist="vertrex-bank">⚡ 第三章：闪电崩盘</span>'
teaser: <span id="assignment.34" lang="zh" hist="vertrex-bank">亚洲市场正在崩盘，量化分析师们现在立刻就需要计算引擎。只需几分钟而非数天，即可部署一台配置完备、带有存储与凭据的虚拟机。</span>
tabs:
- id: 6byxu4pxkfpm
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: 381amyptjwzi
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: wxzurljjianr
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: basic
timelimit: 3000
enhanced_loading: null
---
<span id="assignment.35" lang="zh" hist="vertrex-bank">⚡ 第三章：闪崩
=============================</span>

<style type="text/css">
  * {
    font-family: suse;
    src: url('https://fonts.google.com/specimen/SUSE');
  }
  .suse { color: #30ba78; }
  .virt { color: #30ba78; }
  .bank { color: #d4af37; }
  .danger { color: #ff4d4d; font-weight: bold; }
  .hovereffect {
    border-radius: 25px 25px 25px 25px;
    background: linear-gradient(#30ba78 0 0) var(--hundredpercent, 0) / var(--hundredpercent, 0) no-repeat;
    transition: 0.5s, background-position 0s;
    padding: 5px;
  }
  .hovereffect:hover {
    --hundredpercent: 100%;
    color: white;
    border-radius: 10px 25px 10px 25px;
  }
  .story {
    border-left: 5px solid #d4af37;
    border-radius: 0 15px 15px 0;
    background: linear-gradient(135deg, rgba(48,186,120,.10), rgba(212,175,55,.10));
    padding: 15px 20px;
    margin: 15px 0;
  }
  .story em { color: #d4af37; }
  .missionbox {
    border: 2px dashed #30ba78;
    border-radius: 15px;
    padding: 12px 18px;
    margin: 15px 0;
  }
  .highlightcopy { color: white; font-weight: bold; padding: 0 10px; }
  img.logos { border-radius: 10px; }
  img.animatedgif {
    --borderthickness: 5pt;
    --colors: #0000 25%,#30ba78 0;
    padding: 10px;
    background:
      conic-gradient(from 90deg  at top    var(--borderthickness) left  var(--borderthickness),var(--colors)) 0    0,
      conic-gradient(from 180deg at top    var(--borderthickness) right var(--borderthickness),var(--colors)) 100% 0,
      conic-gradient(from 0deg   at bottom var(--borderthickness) left  var(--borderthickness),var(--colors)) 0    100%,
      conic-gradient(from -90deg at bottom var(--borderthickness) right var(--borderthickness),var(--colors)) 100% 100%;
    background-size: 50px 50px;
    background-repeat: no-repeat;
    transition: 1s;
  }
  img.animatedgif:hover {
    background-size: 51% 51%;
  }
  /* compact credential boxes (scoped: only code blocks inside <div class="cred">) */
  .cred > div { margin: 0; }
  .cred .my-3 {
    display: flex;
    flex-direction: row-reverse;   /* put the copy bar on the right */
    align-items: stretch;
    width: fit-content;
    min-width: 14em;
    margin: 4px 0;
    overflow: hidden;
  }
  .cred .my-3 > div:first-child {  /* the bar holding the copy button */
    height: auto;
    padding: 2px 8px;
    border-bottom: none;
    border-left: 1px solid rgba(255,255,255,.25);
    border-radius: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #30ba78;
  }
  .cred .my-3 > div:first-child,
  .cred .my-3 > div:first-child * {
    color: #fff !important;
  }
  .cred .my-3 > div:first-child:hover,
  .cred .my-3 > div:first-child:hover * {
    font-weight: bold;
  }
  .cred .my-3 > pre {
    flex: 1 1 auto;
    margin: 0 !important;
    padding: 2px !important;
    border-radius: 0 !important;
    display: flex;
    align-items: center;
  }

  img.animatedgif {
    --borderthickness: 5pt;
    --colors: #0000 25%,#30ba78 0;
    padding: 10px;
    background:
      conic-gradient(from 90deg  at top    var(--borderthickness) left  var(--borderthickness),var(--colors)) 0    0,
      conic-gradient(from 180deg at top    var(--borderthickness) right var(--borderthickness),var(--colors)) 100% 0,
      conic-gradient(from 0deg   at bottom var(--borderthickness) left  var(--borderthickness),var(--colors)) 0    100%,
      conic-gradient(from -90deg at bottom var(--borderthickness) right var(--borderthickness),var(--colors)) 100% 100%;
    background-size: 50px 50px;
    background-repeat: no-repeat;
    transition: 1s;
  }

  img.animatedgif:hover {
    background-size: 51% 51%;
  }

  .embedded_img {
    width: 100%;
    height: auto;
    max-height: 1.5vh;
    max-width: 1.5vh;
    margin: 0;
    padding: 0;
    display: inline-block;
  }

</style>

<img class="logos" alt="Welcome!" src="../assets/03-chapter-img.png"/>

<div id="301" class="story">

<span id="assignment.36" lang="zh" hist="vertrex-bank">你正坐在数据中心外的一间临时办公室里，网络拓扑图刚审查到一半，头顶的应急灯突然闪烁起刺眼的黄光。对讲机发出沙沙的杂音，随即传出声音。是**量化交易主管**，他的声音听起来惊慌失措。

“*亚洲市场出现重大异常！*”他在喧嚣狂乱的交易大厅背景音中嘶吼着。“*我们现有的算法模型解析传入数据流的速度不够快。我们需要立即部署一台全新的专用高性能计算引擎，并配备辅助高速数据卷，否则接下来的十分钟内我们将损失数百万！*”

在过去，要在 Vertex Trust 银行完成这种紧急请求，意味着需要提交高优先级工单，等待基础设施团队分配存储空间，然后手动安装操作系统。这是一个需要耗费**数天**的过程。

你没有数天时间。**你只有几分钟。**

你完全绕过了传统的工单系统，准备在短短几秒钟内完成一台配置齐全的 <span id="assignment.2.6" lang="nolang" no>Linux</span> 虚拟机（已注入安全凭证并挂载存储）的部署。</span>
</div>


<span id="assignment.37" lang="zh" no>## 🎯 您的任务目标

1. 验证操作系统镜像
2. 置备 <span id="assignment.37.1" lang="zh" hist="vertrex-bank">计算引擎</span>
3. 访问 Web 控制台



🔐 登录凭据
====================

**<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>** UI 和 **Rancher Prime** UI 使用相同的凭据。</span>

<span id="assignment.10" lang="nolang" no>Username</span>:

<div class="cred">

```txt
admin
```

</div>

<span id="assignment.11" lang="nolang" no>Password</span>:

<div class="cred">

```txt
[[ Instruqt-Var key="RANCHER_PASSWORD" hostname="kvm-host" ]]
```

</div>




<span id="assignment.38" lang="zh" no>📀 任务 1：验证操作系统镜像
============================================

前往</span> [button label="<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> UI" variant="success"](tab-0) <span id="assignment.39" lang="zh" no>，导航到左侧面板中的 **<span id="assignment.6.3" lang="nolang" no>Images</span>**，并确认基础 <span id="assignment.39.1" lang="nolang" no>**SLES-16.0-Minimal-VM.x86_64-Cloud-GM.qcow2**</span> 操作系统镜像存在且被标记为 **<span id="assignment.6.17" lang="nolang" no>Active</span>**。

> [!NOTE]
> <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 中的 <span id="assignment.6.3" lang="nolang" no>Images</span> 是全集群范围的黄金母盘。从该镜像启动的每个虚拟机都会获得其专属的写时复制（copy-on-write）磁盘。镜像本身绝不会被修改。

**如果镜像缺失**，您可以在几秒钟内自行添加，无需等待存储管理员。

镜像可以通过 URL 创建、从您的工作站上传，或者通过 <span id="assignment.39.2" lang="nolang" no>**Images > Create**</span> 从现有卷导出：


  


例如，我们来添加一个新镜像：

1. 转到左侧面板上的 **<span id="assignment.6.3" lang="nolang" no>Images</span>** 并点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>，然后填写以下详细信息：
   - <span id="assignment.39.3" lang="nolang" no>**Namespace**</span>: official-images
   - <span id="assignment.19.4" lang="nolang" no>**Name**</span>: 自动填充
   - 基本信息:
     - <span id="assignment.39.4" lang="nolang" no>**URL**</span>:</span>

<div class="cred">

```txt
http://192.168.122.1:8889/SLES15-SP7-Minimal-VM.x86_64-Cloud-GM.qcow2
```

</div>


<span id="assignment.40" lang="zh" no>2. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>

您刚刚创建的镜像将以 <span id="assignment.40.1" lang="nolang" no>**Downloading**</span> 状态显示在列表中。您可以在进度列中关注其进度。

继续进行下一个任务；下载完成后，屏幕右上角的**通知铃铛**中会显示一条提醒。


> [!NOTE]
> 下载在服务器端运行，来自该实验自身网络上的本地镜像源，因此只需几秒钟即可完成。一旦 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 完成复制，该镜像将变为 **<span id="assignment.6.17" lang="nolang" no>Active</span>**。


🚀 任务 2：配置计算引擎
===========================================


在此任务中，我们将创建我们的第一台虚拟机。


> [!NOTE]
> 在收到指示之前，请勿点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>。


  



导航至 <span id="assignment.40.2" lang="nolang" no>**Virtual Machines**</span> 并点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span> 按钮。

<span id="assignment.40.3" lang="zh" hist="vertrex-bank">完全按照量化人员的需求配置引擎：</span>

- <span id="assignment.19.4" lang="nolang" no>**Name**</span>:</span>
<div class="cred">

```txt
the-engine-01
```

</div>

<span id="assignment.41" lang="nolang" no>
- **Namespace**:
</span>
<div class="cred">

```txt
prod
```

</div>


<span id="assignment.42" lang="zh" no>如果命名空间不存在，则创建它。

- <span id="assignment.42.1" lang="nolang" no>**CPU**</span>:</span>
<div class="cred">

```txt
2
```

</div>


<span id="assignment.43" lang="nolang" no>
- **Memory**:
</span>
<div class="cred">

```txt
2
```

</div>


<span id="assignment.44" lang="zh" hist="vertrex-bank">注意极低的资源占用：我们未来的量化团队技术精湛，其应用程序针对低延迟和低资源消耗进行了极致优化。</span>

<span id="assignment.45" lang="zh" no>- <span id="assignment.45.1" lang="nolang" no>**SSHKey**</span>: prod/default




在 <span id="assignment.6.4" lang="nolang" no>Volumes</span> 选项卡（绿色的，不要与黑色的混淆）下，填写以下详细信息：

- <span id="assignment.45.2" lang="nolang" no>**Image**</span>: official-images/SLES-16.0-Minimal-VM.x86_64-Cloud-GM.qcow2
- <span id="assignment.45.3" lang="nolang" no>**Size**</span>:</span>
<div class="cred">

```txt
5
```

</div>

<span id="assignment.46" lang="zh" no>然后点击 <span id="assignment.46.1" lang="nolang" no>**Add Volume**</span> 添加新卷，并填写以下详细信息：

- <span id="assignment.19.4" lang="nolang" no>**Name**</span>:</span>
<div class="cred">

```txt
market-data-vol
```

</div>

<span id="assignment.47" lang="nolang" no>
- **Size**:
</span>
<div class="cred">

```txt
1
```

</div>

<span id="assignment.48" lang="zh" hist="vertrex-bank">现在将引擎接入银行网络。</span><span id="assignment.49" lang="zh" no>在 <span id="assignment.49.1" lang="nolang" no><b style="color:#30ba78;">Networks</b></span> 选项卡下（绿色，请勿与黑色的混淆）：

- <span id="assignment.49.2" lang="nolang" no>**Network**</span>：<span id="assignment.49.3" lang="nolang" no><b class="highlightcopy">prod/service</b></span></span>
<div id="302" class="story">


<span id="assignment.50" lang="zh" hist="vertrex-bank">这满足了交易员对辅助高速数据盘的需求。在后台，两个磁盘都会变成复制<span id="assignment.2.8" lang="nolang" no>Longhorn</span>卷，即使物理磁盘在交易途中损坏，市场数据也依然得以保存。</span>

</div>


<span id="assignment.51" lang="zh" no>由于这是一个混合环境集群，让我们确保该虚拟机仅在生产节点上运行。

点击 <span id="assignment.51.1" lang="nolang" no><b style="color:#30ba78;">Node Scheduling</b></span>：<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 提供了三个选项：

- <span id="assignment.51.2" lang="nolang" no>**Any available node**</span>：由 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 调度器选择放置虚拟机的位置，且**实时迁移保持启用**
- <span id="assignment.51.3" lang="nolang" no>**Specific node**</span>：将虚拟机固定到一个节点（无法迁移）
- <span id="assignment.51.4" lang="nolang" no>**Scheduling rules**</span>：基于节点标签的亲和性规则（GPU 功能、NUMA 拓扑、网络区域……）

配置生产规则：

1. 选择 <span id="assignment.51.5" lang="nolang" no>**Run virtual machine on node(s) matching scheduling rules**</span>
2. 点击 <span id="assignment.51.6" lang="nolang" no>**Add Node Selector**</span>，然后点击 <span id="assignment.51.7" lang="nolang" no>**Add Rule**</span>：

- <span id="assignment.51.8" lang="nolang" no>**Key**</span>：</span>
<div class="cred">

```txt
stage
```

</div>

<span id="assignment.52" lang="nolang" no>
- **Value**:
</span>
<div class="cred">

```txt
prod
```

</div>


<span id="assignment.53" lang="zh" no>现在为其分配一个标签：

转到 <span id="assignment.53.1" lang="nolang" no><b style="color:#30ba78;">Labels</b></span> 选项卡（不要与 <span id="assignment.53.2" lang="nolang" no>"Instance Labels"</span> 混淆）并点击 <span id="assignment.53.3" lang="nolang" no>**Add Label**</span>：

- <span id="assignment.51.8" lang="nolang" no>**Key**</span>：</span>
<div class="cred">

```txt
stage
```

</div>

<span id="assignment.52" lang="nolang" no>
- **Value**:
</span>
<div class="cred">

```txt
prod
```

</div>

<span id="assignment.54" lang="zh" no>这将有助于我们在未来通过自动化管理该虚拟机。


导航至 <span id="assignment.54.1" lang="nolang" no><b style="color:#30ba78;">Advanced Options</b></span>（不要与左侧列中的 <span id="assignment.54.2" lang="nolang" no>'Advanced'</span> 混淆），然后选择 <span id="assignment.54.3" lang="nolang" no>**Cloud Configuration**</span>，以确保系统启动时应用了所有必需的设置并安装了相关软件包。

点击 <span id="assignment.54.4" lang="nolang" no>**User Data Template**</span> 并选择 <span id="assignment.54.5" lang="nolang" no>**Create New**</span> 以定义标准模板。将其命名为：

- <span id="assignment.19.4" lang="nolang" no>**Name**</span>：</span>
<div class="cred">

```txt
prod
```

</div>


<span id="assignment.55" lang="zh" no>对于 <span id="assignment.55.1" lang="nolang" no>**User Data**</span>，请输入：

```yaml
#cloud-config
packages:
  - qemu-guest-agent
runcmd:
  - - systemctl
    - enable
    - --now
    - qemu-guest-agent.service
write_files:
  - path: /etc/issue
    content: |
      \e{red}Production\e{reset}
    append: true
ssh_authorized_keys:
  - ssh-ed25519
    AAAAC3NzaC1lZDI1NTE5AAAAIFdt8wX4G0WGg/l4uDq/LntBO7WiNyqh0+pNUzF/NfMa
```

通过点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>（模板框内）以保存模板

由于该模板位于 <span id="assignment.55.2" lang="nolang" no><b class="highlightcopy">prod</b></span> 命名空间中，且本身也被命名为 <span id="assignment.55.2" lang="nolang" no><b class="highlightcopy">prod</b></span>，因此它变成了 prod/prod：生产标准，可直接供每台虚拟机使用。</span>
<div id="303" class="story">
<span id="assignment.56" lang="zh" hist="vertrex-bank">交易台的防火墙团队还有一个要求：</span>
</div>

<span id="assignment.57" lang="zh" no>引擎必须在**可预测的地址**上启动，而不是使用 DHCP 分配的任意地址。在 <span id="assignment.57.1" lang="nolang" no>**Network Data**</span> 字段中输入：

```yaml
version: 2
ethernets:
  enp1s0:
    addresses:
      - 192.168.122.50/24
    gateway4: 192.168.122.1
    nameservers:
      addresses:
        - 192.168.122.1
```

Cloud-init 会在首次启动时应用这两项配置：<span id="assignment.57.2" lang="nolang" no><b class="highlightcopy">the-engine-01</b></span> 将在 `192.168.122.50` 上线，完全无需任何部署后的手动设置。

> [!NOTE]
> 这就是 **cloud-init**，各大主流公有云都在使用的同款行业标准机制。
> 在实际场景中，针对该服务器的用途会有更完善的自动化流程和专用模板。


现在我们已经完成了配置，请点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span> 初始化虚拟机的部署。

无需等待其完成启动，请继续进行下一个任务。</span>

<div id="304" class="story">
<span id="assignment.58" lang="zh" hist="vertrex-bank">调度规则使您能够将关键系统与其他工作负载隔离开来，例如，将交易引擎固定在低延迟节点上，而批处理作业则共享其余节点。此处保留“任何可用节点”至关重要：正是它使下一章中的零停机疏散成为可能。</span>

</div>

<span id="assignment.59" lang="zh" hist="vertrex-bank">> [!NOTE]
> **当微秒关乎金钱：** 高频交易业务所要求的远不止放置规则和专用硬件。<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 可以将**专用 CPU 核心绑定**到虚拟机、实现硬件直通、利用 **SR-IOV**（同时支持网卡和 GPU）进行硬件虚拟化，并将数据中心 GPU 切分为硬件隔离的 **MIG 分区**，使多个虚拟机在共享一块 GPU 的同时免受“嘈杂邻居”干扰。为虚拟机分配专用物理资源能够换取**可预测且一致的延迟**。本练习仅用于教学目的，不构成搭建高频交易应用的推荐配置方案。</span>

<span id="assignment.60" lang="zh" no>> [!IMPORTANT]
> 由于本实验运行在**嵌套配置**上，I/O 性能会比平时略慢，置备过程需要几分钟时间。在虚拟机启动期间，我们为您准备了一些活动！请前往“附加演练”（Bonus Drills），了解如何使用 CLI 与 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> API 进行交互。<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 中的一切都是 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 对象，这意味着您可以通过底层 RKE2 集群，借助 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> API 对其进行管理。
> 完成后，请返回任务 3。

🖥️ 任务 3：访问 Web 控制台
=================================

监控</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.61" lang="zh" no>直到虚拟机进入 **Running** 状态。


  



1. 点击虚拟机所在行的 <span id="assignment.61.1" lang="nolang" no>**Console**</span> 按钮以打开 VNC Web 控制台
2. 观察此方法即使在没有网络连接的情况下也能让您访问系统。**无需等待安装完成，直接进入下一个任务即可**。
3. 关闭控制台窗口



🏋️ 进阶演练：透过抽象看本质（可选，供对命令行好奇的用户参考）
========================================================================================

刚接触 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span>？**请随意跳过。** 否则，回到</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.62" lang="zh" no>，来看看平台实际上为你创建了什么：

- **黄金镜像也是 API 对象：**

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get virtualmachineimages -A
```

- **该虚拟机是一个 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 资源：**

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get virtualmachines -n prod
```

- **运行中的实例及其所在节点和 IP**（即你用于 SSH 的同一个 IP）：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get vmi -n prod -o wide
```

- **磁盘是由 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 支持的普通 <span id="assignment.62.1" lang="nolang" no>PersistentVolumeClaims</span>：**

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get pvc -n prod
```

你应该能在列表中看到 `market-data-vol`：<span id="assignment.62.2" lang="zh" hist="vertrex-bank">表现为云原生存储的银行数据盘</span>。

💼 为什么这很重要？
========================

- **数天缩短至数分钟。** 原本依赖工单、跨多团队的资源配置流程缩减为了两分钟的自助服务工作流，<span id="assignment.62.3" lang="zh" hist="vertrex-bank">在实时市场危机期间。</span>
- **由构建保证的一致性。** 黄金镜像加上 cloud-init 意味着量化分析人员请求的每个引擎在启动时都完全一致、配置完备且即开即用。
- **无闲置存储。** <span id="assignment.6.4" lang="nolang" no>Volumes</span> 会按需从共享的 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 池中划分分配。</span>

<div id="305" class="story">

<span id="assignment.63" lang="zh" hist="vertrex-bank">你通过无线电向交易大厅回复。*“你们的引擎已上线，数据卷已挂载。”*危机得以化解——但这一天还远未结束。</span>

</div>

<span id="assignment.64" lang="zh" no>点击 <span id="assignment.32.1" lang="nolang" no>**Check**</span> 继续。 🌊

📚 更多信息
===================</span>

- [Creating <span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/create-vm.html)
- [<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>: Overview](https://documentation.suse.com/cloudnative/virtualization/latest/en/introduction/overview.html)
