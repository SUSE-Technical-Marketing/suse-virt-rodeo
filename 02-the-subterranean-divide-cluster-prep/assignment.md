---
slug: the-subterranean-divide-cluster-prep
id: tmmoesxdhg4b
type: challenge
title: "<span id="assignment.12" lang="zh" hist="vertrex-bank">🛗 第二章：地下鸿沟</span>"
teaser: <span lang="zh" hist="vertrex-bank" id="ts2">两个硬件孤岛，两个几乎不相往来的团队。深入数据中心，梳理节点拓扑，并为架构中的每一块硬盘定出一个银行能接受的价格。</span>
tabs:
- id: gix6w5fqkxd6
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: duhbmh2ml3qo
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: zgpgmllqoznu
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: basic
timelimit: 2400
enhanced_loading: null
---
<span lang="zh" hist="vertrex-bank" id="ts2">两个硬件孤岛，两个几乎不相往来的团队。深入数据中心，梳理节点拓扑，并为架构中的每一块硬盘定出一个银行能接受的价格。</span>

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
  .cred-sparkle {
    animation: cred-sparkle 0.8s ease-out;
  }
  @keyframes cred-sparkle {
    0%   { text-shadow: 0 0 2px #fff, 0 0 10px #30ba78, 0 0 20px #ffd700; }
    100% { text-shadow: none; }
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
<script>
document.querySelectorAll('.cred .my-3 > div:first-child button').forEach(function(btn){
  if (btn.dataset.sparkleBound) return;
  btn.dataset.sparkleBound = '1';
  btn.addEventListener('click', function(){
    var pre = btn.closest('.my-3').querySelector('pre');
    if (!pre) return;
    pre.classList.remove('cred-sparkle');
    void pre.offsetWidth;
    pre.classList.add('cred-sparkle');
    setTimeout(function(){ pre.classList.remove('cred-sparkle'); }, 800);
  });
});
</script>
<img class="logos" alt="Welcome!" src="../assets/02-chapter-img.png"/>

<div id="201" class="story">

<span id="assignment.13" lang="zh" hist="vertrex-bank">莎拉领着你走出安静的高管套房，走入一部安保电梯，下行来到银行的地下数据中心。随着身后沉重的钢制生物识别门落锁，周围的温度骤降。整个房间回荡着工业冷却系统震耳欲聋、永不停歇的轰鸣声。

她指了指房间左侧，那里整齐密集地排列着数排线条流畅的服务器机箱，闪烁着急促的蓝光。“那些运行着我们的手机银行API，”她顶着风扇的噪音大声喊道，“纯微服务，完全容器化，高度敏捷。”

随后她又指向房间右侧，那里伫立着庞大而陈旧的服务器机柜，散发着令人不适的滚滚热浪。“而那些则是承载着核心交易账本的传统单体虚拟机。两个截然不同的世界，两座互不相通的硬件孤岛，以及两个平时几乎老死不相往来的工程团队。”

你走在这两排机柜之间，感受着明显的温差。“这种鸿沟今天就将终结，”你对她说。</span>

</div>

<span id="assignment.14" lang="zh" no>## 面向两个世界的统一架构

你阐释了 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 的精妙架构：通过在 **<span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 基础**之上采用先进的开源技术，该平台不仅仅是*容纳*虚拟机：更是将它们视作**容器生态系统中的原生公民**。重量级的虚拟机将与敏捷的容器并肩运行，由完全相同的编排引擎统一管理：

| 虚拟化世界 | <span id="assignment.14.1" lang="nolang" no>Container</span> 世界 | 在 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 上实现统一 |
|---------------------|----------------|-------------------------------|
| Hypervisor 宿主机 | <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 节点 | **一套节点同时运行两者** |
| Hypervisor 管理控制台 | 容器工具 | **底层统一平台**。<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 运行虚拟机，Rancher Prime 指挥集群与容器 |
| SAN 存储阵列 | <span id="assignment.2.9" lang="nolang" no>CSI</span> 卷 | **<span id="assignment.2.8" lang="nolang" no>Longhorn</span> 同时服务虚拟机和 Pod** |

最后一行正是你的起点。每个虚拟机磁盘、每个容器的持久卷，全部都承载在同一个分布式存储架构之上，而并非所有工作负载都需要相同的成本标价。



## 🎯 你的任务目标

1. 检查物理节点拓扑
2. 准备专用工作空间
3. 了解 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 如何复制数据
4. 为开发团队构建成本分层的存储类



🔐 登录凭据
====================

**<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>** UI 和 <span id="assignment.2.12" lang="nolang" no>**Rancher Prime**</span> UI 使用相同的凭据。</span>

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


<span id="assignment.15" lang="zh" no>☁️ 什么是 <span id="assignment.2.8" lang="nolang" no>Longhorn</span>？
====================

<span id="assignment.2.8" lang="nolang" no>Longhorn</span> 是内置于 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 中可供您使用的分布式存储系统。它将位于每个节点上的原始磁盘进行池化，转化为统一的共享存储架构。

默认情况下，它创建的每个卷都会跨多个节点进行多副本复制，因此磁盘故障或节点重启绝不会导致数据丢失。无需 SAN，无需独立的存储团队，一套系统即可同时满足虚拟机和容器的需求。

它已开箱即用，但您也可以自由换用任何其他 <span id="assignment.2.9" lang="nolang" no>CSI</span> 驱动程序：绝无供应商锁定。


🖥️ 任务 1：检查物理节点拓扑
=============================================



  



前往</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.16" lang="zh" no>，导航至左侧菜单，并点击 **<span id="assignment.6.1" lang="nolang" no>Hosts</span>**。

1. 点击列表中**其中一台主机**的名称
2. 浏览界面并查看不同的选项，以更好地了解其运作方式。观察如何为虚拟机磁盘配置原始块设备。您在此处看到的每个磁盘都会成为 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 分布式存储池 <span id="assignment.16.1" lang="zh" hist="vertrex-bank">将用于存放银行账簿</span> 的一部分。</span>


<div id="203" class="story">
<span id="assignment.17" lang="zh" hist="vertrex-bank">银行在扩张，该架构也是如此。存储空间不足不再意味着复杂的升级工程。只需上架一个新节点，将其裸盘加入存储池，<span id="assignment.2.8" lang="nolang" no>Longhorn</span> 就会在扩展后的架构中自动重新平衡副本，零停机时间，也无需占用周末进行数据迁移。存储容量的扩展方式与计算资源完全相同：按需、渐进式扩展。</span>
</div>


<span id="assignment.18" lang="zh" no>🏗️ 任务 2：准备专用工作区
========================================



  


平台将工作负载隔离在**命名空间**中，即同一集群内独立、可治理的工作空间。

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.19" lang="zh" no>，从左侧菜单中选择 <span id="assignment.19.1" lang="nolang" no>**Namespaces**</span>。您会注意到 prod 已经在列表中。<span id="assignment.19.2" lang="zh" hist="vertrex-bank">平台团队在你到来之前就已经完成了预配，这里将承载该银行的生产工作负载。</span>

现在创建用于开发的对应项：

1. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>
2. 将 <span id="assignment.19.4" lang="nolang" no>**Name**</span> 设置为：</span>

<div class="cred">

```txt
dev
```

</div>

<span id="assignment.20" lang="zh" no>3. 将 <span id="assignment.20.1" lang="nolang" no>**Description**</span> 设置为：</span>

<div class="cred">

```txt
VMs from dev
```

</div>


<span id="assignment.21" lang="zh" no>4. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>

开发人员的工作空间现已准备就绪；将来我们可以为其分配配额、策略和访问控制。

💾 任务 3：了解 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 如何复制您的数据
========================================================



  


让我们看看存储后端是*如何*保持健康状态的。<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 提供给虚拟机或 Pod 的每个磁盘都是一个 **<span id="assignment.2.8" lang="nolang" no>Longhorn</span> 卷**，并且每个 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 卷都是通过一个 <span id="assignment.21.1" lang="nolang" no>**StorageClass**</span> 创建的：该策略决定了（除其他事项外）在任何给定时间您的数据存在多少个副本。

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.22" lang="zh" no>，前往 <span id="assignment.22.1" lang="nolang" no>**Advanced > Storage Classes**</span> 并点击 harvester-longhorn。

请注意 <span id="assignment.22.2" lang="nolang" no>**Number Of Replicas**</span> 字段：它被设置为 **3**。从该类创建的每个卷都会获得三个完整副本，分布在三个不同的节点上。</span>

<div id="204" class="story">
<span id="assignment.23" lang="zh" hist="vertrex-bank">交易账本正是如此——损失一个节点，甚至在写入中途损坏一块磁盘，数据依然完好无损。</span>
</div>

<span id="assignment.24" lang="zh" no>让我们深入底层，看看 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 是如何存储数据的：

1. 前往</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.25" lang="zh" no>并通过 SSH 登录到其中一台 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 主机：
```bash,run
rodeo ssh harvester1
```
2. 检查 <span id="assignment.25.1" lang="nolang" no>harvester1</span> 节点上的 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 文件夹：你将看到一些文件夹和文件：
```bash,run
ls /var/lib/harvester/defaultdisk
```
3. 在 replicas 文件夹内，该节点持有的每个卷副本都有一个对应的文件夹：
```bash,wrap,run
ls /var/lib/harvester/defaultdisk/replicas/
```
4. 输入 exit 退出主机：
```bash,run
exit
```

> [!NOTE]
> 三个副本意味着三倍的磁盘占用空间。对于生产环境的花费来说，这是合理的权衡。但对于开发人员在周五就会删除的一次性测试虚拟机而言，这是一种浪费。副本数量是一项**策略**，而不是不可改变的物理定律，策略可以按工作负载进行调整。

🧅 任务 4：为开发团队构建成本层级的存储类
=====================================================================



  



开发团队的沙箱不需要生产级别的复制机制，他们需要的是廉价、快速的迭代。<span id="assignment.25.2" lang="zh" hist="vertrex-bank">你将为他们提供专属的存储层，并按其本质来定价：用完即弃。</span>

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.26" lang="zh" no>，在 <span id="assignment.22.1" lang="nolang" no>**Advanced > Storage Classes**</span> 下：

1. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>
2. 将 <span id="assignment.19.4" lang="nolang" no>**Name**</span> 设置为：</span>

<div class="cred">

```txt
harvester-longhorn-1rep
```

</div>


3. Set <span id="assignment.22.2" lang="nolang" no>**Number Of Replicas**</span> to:


<div class="cred">

```txt
1
```

</div>

4. Set <span id="assignment.27" lang="nolang" no>**Node Selector**</span> to: <span id="assignment.28" lang="nolang" no>**dev**</span> so that it is only scheduled on dev nodes.


5. Click <span id="assignment.19.3" lang="nolang" no>**Create**</span>

Two StorageClasses sit side by side in the list: `harvester-longhorn` (3 replicas, production) and <b class="highlightcopy">harvester-longhorn-1rep</b> (1 replica for dev sandboxes, at a third of the disk cost). <span id="assignment.29" lang="zh" hist="vertrex-bank">在接下来的章节中，开发团队每次启动一次性虚拟机时都会选用这一层级。</span>

> [!NOTE]
> One replica means **zero redundancy**, lose that single node and the volume is gone. That is an acceptable risk for a sandbox nobody depends on overnight, and a very deliberate trade-off you are making on the record, not an accident. Storage classes can also encode disk tags to steer workloads to specific hardware, production on fast NVMe, development on cheaper spindles.

🏋️ Bonus Drills: for the command-line curious (optional)
==========================================================

<div style='align: middle; margin: 15px;'>
  <img class="animatedgif" src="../assets/chapter2_video5.gif"/>
</div>


New to <span id="assignment.2.2" lang="nolang" no>Kubernetes</span>? **Skip ahead freely.** If you are curious, everything you just did in the UI is also visible through the <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> API, open the </span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.30" lang="zh" no>- **将 UI 存储类视为 API 对象**：工作区以及两个存储层：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get namespace dev -o wide; kubectl --kubeconfig .rodeo/harvester-kubeconfig get storageclasses;
```

- **为新工作区打上标签**，以便未来的自动化流程轻松定位它：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig label namespace dev stage=dev
```

💼 为什么这很重要？
==============================================

- **孤岛彻底消除。** 虚拟机和容器共享节点、存储以及同一支运维团队。数据中心内部的“冷热鸿沟”不复存在。
- **无需面临陡峭的再培训门槛。** 容器团队掌握的 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 技能现在同样可以管理虚拟机资产；而虚拟机团队则可以使用由 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> API 支撑的、熟悉的图形化点击界面。
- **命名空间带来治理能力。** 金融工作负载运行在独立的 `prod` 中，拥有专属的配额、策略和访问控制。审计人员定会对此青睐有加。
- **存储现在有了明确的成本考量。** 副本数是一个可调节的选项，而非固定不变的默认配置。生产数据保留三份是因为必须确保可靠；一次性沙箱环境只保留一份，因为它们本就不该产生超出预期的成本。</span>

<div id="202" class="story">

<span id="assignment.31" lang="zh" hist="vertrex-bank">莎拉从你肩头旁看着新的工作区和两个存储层相继出现在仪表盘上。她的脸上浮现出一抹淡淡的微笑。*“基础很扎实。我们开始工作吧。”*</span>

</div>

<span id="assignment.32" lang="zh" no>点击 <span id="assignment.32.1" lang="nolang" no>**Check**</span> 继续。⚡


📚 更多信息
===================</span>

- [<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>: Overview](https://documentation.suse.com/cloudnative/virtualization/latest/en/introduction/overview.html)
- [Storage: Overview](https://documentation.suse.com/cloudnative/virtualization/latest/en/storage/overview.html)
