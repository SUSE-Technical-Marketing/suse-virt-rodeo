---
slug: the-rising-tide-live-migration
id: xjv2r0tfyztq
type: challenge
title: "<span id="assignment.65" lang="zh" hist="vertrex-bank">🌊 第四章：涨潮</span>"
teaser: <span id="assignment.66" lang="zh" hist="vertrex-bank">冷却液泄漏正在淹没承载支付网关的机柜。在硬件短路之前执行零停机热迁移，同时保持交易持续进行。</span>
tabs:
- id: fpgxlmifoynn
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: dltxk4yfrhwa
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: js6k1cai9uqc
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: intermediate
timelimit: 2400
enhanced_loading: null
---
<span id="assignment.67" lang="zh" hist="vertrex-bank">🌊 第四章：涨潮
==============================</span>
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
    padding: 4px 8px;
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
    max-height: 3vh;
    max-width: 3vh;
    margin: 0;
    padding: 0;
    display: inline-block;
  }

</style>

<img class="logos" alt="Welcome!" src="../assets/04-chapter-img.png"/>

<div id="401" class="story">

<span id="assignment.68" lang="zh" hist="vertrex-bank">交易大厅突发事件带来的肾上腺素尚未从你的体内消退，数据中心的墙体间便回荡起一声低沉的金属呻吟。你和萨拉同时转头看向**4号机柜**。头顶上方的主冷却液阀门破裂了，一股经过化学处理的冰冷水流正源源不断地倾泻而下，直接浇在承载银行主**支付网关**的物理服务器机箱上。

*“如果那台服务器短路，网关就会瘫痪，”*萨拉看着地面的积水，声音中难掩真实的恐慌，*“如果网关瘫痪，顶点信托银行（Vertex Trust Bank）的每一笔信用卡交易都会失败。到了明天早上，我们将面临联邦监管机构的调查。”*

*“我们绝不会让它瘫痪，”*你回答道，十指在键盘上飞速敲击。</span>

</div>

<span id="assignment.69" lang="zh" no>你无法通过关机来迁移该机器；交易流至关重要，每秒都在处理成千上万个请求。你必须执行**热迁移**，在**零停机时间**的前提下，将运行中的虚拟机连同内存及所有状态移动到另一台物理节点上。

但在此之前，为了确保有最大带宽可用于紧急迁移，你决定暂停附近一台非关键的批处理服务器。



## 🎯 任务目标

1. 暂停非关键工作负载以释放资源
2. 建立服务心跳
3. 执行热迁移
4. 监控无缝转移过程
5. 恢复正常运行
6. 将损坏的机架移交给维修团队



🔐 登录凭据
====================

<span id="assignment.69.1" lang="nolang" no>**SUSE Virtualization**</span> 界面与 **Rancher Prime** 界面使用相同的凭据。</span>

<span id="assignment.70" lang="nolang" no>Username:</span>

<div class="cred">

```txt
admin
```

</div>

<span id="assignment.71" lang="nolang" no>Password:</span>

<div class="cred">

```txt
[[ Instruqt-Var key="RANCHER_PASSWORD" hostname="kvm-host" ]]
```

</div>



<span id="assignment.72" lang="zh" no>⏸️ 任务 1：暂停非关键工作负载以释放资源
===========================================================


  



在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.73" lang="zh" no>，转到 <span id="assignment.40.2" lang="nolang" no>**Virtual Machines**</span>：

1. 找到名为以下名称的虚拟机：</span>

<div class="cred">

```txt
daily-batch-processor
```

</div>

<span id="assignment.74" lang="zh" no>2. 点击其所在行右侧的 
3. 选择 <span id="assignment.74.1" lang="nolang" no>**Pause**</span>，然后在提示确认后点击 <span id="assignment.74.2" lang="nolang" no>**Apply**</span>。
4. 等待其状态变为 <span id="assignment.74.3" lang="nolang" no>**Paused**</span>

这将暂停其 CPU 周期，为您的紧急操作分配最大化的硬件资源。

> [!NOTE]
> 这并非绝对必要：我们已经为热迁移流量配置了专用网络。此处包含该内容仅用于教学目的。</span>



<span id="assignment.75" lang="zh" no>📡 任务 2：建立服务心跳
========================================


  


切换到</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.76" lang="zh" no>. 您需要一个持续的心跳监控，以证明在疏散过程中网络连接保持不中断。

从 <span id="assignment.76.1" lang="nolang" no><b class="highlightcopy">webserver-prod</b></span> 启动心跳监控：

```bash,run
ssh -o StrictHostKeyChecking=accept-new  sles@[[ Instruqt-Var key="PAYMENT_GATEWAY_IP" hostname="kvm-host" ]] 'ping 192.168.122.1'

```

> [!IMPORTANT]
> 让 ping 在终端中保持持续运行。**请勿停止。**不断滚动的回复信息流是实现零停机时间的证明。将焦点切回到 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> UI。</span>

<span id="assignment.77" lang="zh" no>🚚 任务 3：执行热迁移
=====================================


  


在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.78" lang="zh" no>，前往 **<span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>** 并找到以下实例：</span>

<div class="cred">

```txt
webserver-prod
```

</div>

<span id="assignment.79" lang="zh" no>1. 查看 <span id="assignment.79.1" lang="nolang" no>**Node**</span> 列并**记下**网关运行在哪个节点上：您需要以此证明它确实发生了迁移
2. 点击其所在行最右侧的 
3. 从上下文菜单中选择 <span id="assignment.79.2" lang="nolang" no>**Migrate**</span>
4. 从下拉列表中选择一个不同的、安全的目标节点
5. 点击 <span id="assignment.74.2" lang="nolang" no>**Apply**</span>

在后台，<span id="assignment.2.3" lang="nolang" no>KubeVirt</span> 会通过网络将虚拟机的实时内存页复制到目标节点，同时跟踪并重新复制繁忙网关在传输过程中修改的任何内存页，直到能够在零点几秒内完成冻结、切换并在新节点上恢复执行。</span>

<span id="assignment.80" lang="zh" no>👀 任务 4：监控无缝传输
========================================


  


立即切换回</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.81" lang="zh" no>选项卡并观察 ping 序列。</span>

<div id="402" class="story">

<span id="assignment.82" lang="zh" hist="vertrex-bank">你屏住呼吸，看着 <span id="ch1.intro1.1" lang="nolang" no>hypervisor</span> 协调通过网络进行的海量内存传输。屏幕上的 Ping 响应持续向下滚动，**完全没有中断**。正当 4 号机柜中进水受损的机箱开始火花四溅时，虚拟机已在新的物理节点上无缝显现。</span>

</div>

<span id="assignment.83" lang="zh" no>按 `Ctrl+C` 终止 ping。</span>

<div id="403" class="story">
<span id="assignment.84" lang="zh" hist="vertrex-bank">你猛地呼出一口气。交易流挺过来了。</span>
</div>


<span id="assignment.85" lang="zh" no>严格来说，确实*存在*一个交接时刻：一旦内存复制收敛，在执行切换到新节点的最后那一瞬间，虚拟机会冻结片刻，即一次微中断。在规格合理的基础设施上，它完全不会被察觉；即便在这个运行着虚拟化*套*虚拟化*套*虚拟化的实验室里，你最多能察觉到的也只是 ping 延迟略微偏高。

回到</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.86" lang="zh" no>，webserver-prod 的 <span id="assignment.79.1" lang="nolang" no>**Node**</span> 列现在显示了一个与您写下的**不同的节点**。</span><span id="assignment.87" lang="zh" hist="vertrex-bank">网关在物理上发生了迁移，而其客户却毫无察觉。</span>

<div id="404" class="story">
<span id="assignment.88" lang="zh" hist="vertrex-bank">现在提供莎拉将提交给监管机构的证据——客户机的运行时间计数器从未重置，这意味着操作系统从未停止运行：</span>
</div>

```bash,wrap,run
ssh -o StrictHostKeyChecking=accept-new  sles@[[ Instruqt-Var key="PAYMENT_GATEWAY_IP" hostname="kvm-host" ]] "hostname && uptime"
```

<span id="assignment.89" lang="zh" no>▶️ 任务 5：恢复正常运行
===================================


  


返回到</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.90" lang="zh" no>. 找到您之前暂停的虚拟机：</span>

<div class="cred">

```txt
daily-batch-processor
```

</div>

<span id="assignment.91" lang="zh" no>1. 点击其所在行上的 
2. 选择 <span id="assignment.91.1" lang="nolang" no>**Unpause**</span> 以允许非关键作业恢复

🛠️ 任务 6：将损坏的机架移交给维修人员
====================================================</span>


<div id="405" class="story">
<span id="assignment.92" lang="zh" hist="vertrex-bank">网关安然无恙——但进水的节点还在滴水，上面可能仍在运行着较小的工作负载。地上的积水正在蔓延，你总不可能去逐一迁移它们。交给平台来处理吧。</span>
</div>


<span id="assignment.93" lang="zh" no>在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.94" lang="zh" no>，前往 <span id="assignment.94.1" lang="nolang" no>**Hosts**</span>：

1. 找到迁移**之前**运行 webserver-prod 的节点，即你记录下来的那个节点。</span>

<i id="406" class="story"><span id="assignment.95" lang="zh" hist="vertrex-bank">那是进水的机器。</span></i>

<span id="assignment.96" lang="zh" no>2. 点击其所在行中的 ，选择 <span id="assignment.96.1" lang="nolang" no>**Enable Maintenance Mode**</span>，然后选择 <span id="assignment.96.2" lang="nolang" no>confirm</span>

现在查看 **<span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>** 页面：受损节点上存留的每个虚拟机都会**自动**热迁移出去。平台会挑选健康的目标节点，逐个迁移工作负载，最终清空该节点。无需电子表格，无需手动选择目标，也不会遗漏任何虚拟机。

> [!NOTE]
> 在此实验环境中，这可能需要一些时间。

一旦节点显示 <span id="assignment.96.3" lang="nolang" no>**Maintenance**</span> 且其虚拟机数量归零，（虚拟）维修人员便会更换（虚拟）冷却液阀门。接下来让该节点重新恢复服务：

3. 再次点击其所在行中的 ，选择 <span id="assignment.96.4" lang="nolang" no>**Uncordon**</span>，然后选择 <span id="assignment.96.5" lang="nolang" no>**Disable Maintenance Mode**</span>

该节点重新加入 Fabric，准备好再次接收工作负载。

> [!NOTE]
> 同样的智能机制在反向流程中也同样生效：每次创建新的虚拟机时，调度器都会将其放置在负载最低的合适节点上，使集群自然保持均衡，无需人工玩“俄罗斯方块”。在迁入时的自动放置与迁出时的自动撤离之间，人类只需决定运行*什么*，平台则负责决定在*哪里*运行。</span>

<span id="assignment.97" lang="zh" no>🏋️ 拓展演练：迁移留痕追踪（可选，供对命令行感兴趣者参考）
======================================================================================


  


初次接触 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span>？**请随意跳过。** 否则：每次迁移本身都是一个 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 对象，这意味着它是可审计的。在</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.98" lang="zh" no>- **查看迁移记录**（谁被迁移、何时迁移、从何处迁至何处）：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get virtualmachineinstancemigrations -A
```

- **检查已完成迁移的详细信息：**

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig describe virtualmachineinstancemigrations -A | grep -A 10 "Status"
```

- **未雨绸缪：** 如果某个*节点*在来得及迁移之前毫无预警地发生故障，会发生什么？检查每个虚拟机的运行策略（run strategy）：<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 可以自动将虚拟机从故障主机重新调度：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get vm -A -o custom-columns=NAME:.metadata.name,RUNSTRATEGY:.spec.runStrategy
```

> [!NOTE]
> **不仅限于计算：** 同样的零停机理念也适用于*磁盘*。<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 支持**就地存储热迁移**（在无需停止虚拟机的情况下，在不同存储后端之间移动正在运行的虚拟机卷，例如从 <span id="assignment.2.8" lang="nolang" no>Longhorn</span> 迁移到外部 <span id="assignment.2.9" lang="nolang" no>CSI</span> 阵列）。今晚疏散计算资源，下个季度疏散存储资源，而网关对这两者都毫无察觉。</span>

<span id="assignment.99" lang="zh" no>💼 这为什么重要？
==============================================

- **硬件故障不再导致停机中断。** 冷却液泄漏、固件更新、主机重启：在您的服务正常运行的同时，工作负载只需顺畅迁移至健康节点。
- **计划内维护无需熬夜窗口期。** 一键开启**维护模式**即可自动排空整个节点。日常打补丁可以在下午 2 点进行，而不是凌晨 2 点，也再没人需要用电子表格记录哪台虚拟机运行在哪里。
- **监管机构一目了然的审计轨迹。** 每一次迁移都是一个记录在案的 API 对象，再也无需通过控制台截图来拼凑还原事件经过。

点击 **Check** 继续。🕵️

📚 更多信息
===================</span>

- [Live Migration](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/live-migration.html)
