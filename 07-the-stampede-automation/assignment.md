---
slug: the-stampede-automation
id: euwnv5ojhvfl
type: challenge
title: "<span id="assignment.138" lang="zh" no>🤠 第七章：兽群狂奔</span>"
teaser: <span id="assignment.139" lang="zh" hist="vertrex-bank">市场正在暴跌，量化团队需要立刻将计算集群从三个节点扩容至五个。打造一个黄金虚拟机模板，并按需快速复制出完全相同的机器。</span>
tabs:
- id: xxc2ymjtxzih
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: uclhjzflraeo
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: inaridrpaxka
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: intermediate
timelimit: 3000
enhanced_loading: null
---
<span id="assignment.140" lang="zh" no>🤠 第七章：惊群
===========================</span>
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

<img class="logos" alt="Welcome!" src="../assets/07-chapter-img.png"/>

<div id="701" class="story">

<span id="assignment.141" lang="zh" hist="vertrex-bank">全球利率骤然且剧烈的变动，让整个金融市场陷入一片极度的混乱与狂暴之中。Vertex Trust 银行的风险分析算法正在疯狂告警，极度渴求更多算力来处理如潮水般涌入的高波动市场数据。

*“一台计算引擎已经不够用了！”***量化主管**挥舞着一份打印报告，隔着办公室大声喊道。*“我马上需要五台完全相同的引擎，否则在这场市场崩溃面前我们就是在盲飞！”*

手动一台接一台、一个界面接一个界面地配置五台机器，只会招致你眼下最无法承受的后果：这里输错一个内存大小，那里遗漏一项网络设置。压力之下的配置漂移——而此时此刻，人为失误**每秒**都会造成数百万美元的损失。

你活动了一下指关节，发出咔咔的响声。银行现在需要的是一份**黄金蓝图**：只需一次性定义出完美的机器配置，随后即可按需批量复刻出完全相同的副本。</span>

</div>

<span id="assignment.142" lang="zh" no><span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 恰好具备这一功能：**虚拟机模板**。模板将 CPU、内存、磁盘、网络和 cloud-init 整合至单个版本化对象中。结合**多实例创建**，只需一次点击，一份蓝图即可化身为整个机群。



## 🎯 你的任务目标

1. 打造黄金模板
2. 在高压下扩展机群
3. 关停机群



🔐 登录凭据
====================

<span id="assignment.69.1" lang="nolang" no>**SUSE Virtualization**</span> UI 与 **Rancher Prime** UI 使用相同的登录凭据。</span>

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



<span id="assignment.143" lang="zh" no>📜 任务 1：打造黄金模板
====================================


  


您需要一个能够加快虚拟机部署并使其标准化的模板。
在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.144" lang="zh" no>导航至 <span id="assignment.144.1" lang="nolang" no>**Advanced > Templates**</span> 并点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>，然后填写以下详细信息：

- <span id="assignment.39.3" lang="nolang" no>**Namespace**</span>：prod
- <span id="assignment.144.2" lang="nolang" no>**Template Name**</span>：</span>

<div class="cred">

```txt
prod-basic
```

</div>

<span id="assignment.145" lang="zh" no>我们需要最大程度减少资源使用，并且所有虚拟机都应该能通过妥善保管的生产环境 SSH 密钥进行访问。

- 基础配置：
  - <span id="assignment.42.1" lang="nolang" no>**CPU**</span>: 1
  - <span id="assignment.145.1" lang="nolang" no>**Memory**</span>: 1
  - <span id="assignment.45.1" lang="nolang" no>**SSHKey**</span>: prod/default

我们的默认基础操作系统是 SLES 16。

- <span id="assignment.6.4" lang="nolang" no>Volumes</span>:
  - <span id="assignment.45.2" lang="nolang" no>**Image**</span>: official-images/SLES-16.0-Minimal-VM.x86_64-Cloud-GM.qcow2
  - <span id="assignment.45.3" lang="nolang" no>**Size**</span>: 5

我们希望生产服务器在生产服务网络上提供其服务。

- <span id="assignment.49.1" lang="nolang" no>Networks</span>:
  - <span id="assignment.49.2" lang="nolang" no>**Network**</span>: prod/service

所有生产虚拟机都应仅在生产就绪的主机上运行。

- <span id="assignment.51.1" lang="nolang" no>Node Scheduling</span>:
  1. 选择 <span id="assignment.51.5" lang="nolang" no>**Run virtual machine on node(s) matching scheduling rules**</span>
  2. 点击 <span id="assignment.51.6" lang="nolang" no>**Add Node Selector**</span>，然后点击 <span id="assignment.51.7" lang="nolang" no>**Add Rule**</span>：


- <span id="assignment.51.8" lang="nolang" no>**Key**</span>:</span>

<div class="cred">

```txt
stage
```

</div>

<span id="assignment.52" lang="zh" no>- **值**：</span>

<div class="cred">

```txt
prod
```

</div>


<span id="assignment.146" lang="zh" no>我们希望虚拟机被正确标记：

- <span id="assignment.53.1" lang="nolang" no>Labels</span>:
  - 点击 <span id="assignment.53.3" lang="nolang" no>**Add Label**</span>:


- <span id="assignment.51.8" lang="nolang" no>**Key**</span>:</span>
<div class="cred">

```txt
stage
```

</div>

<span id="assignment.52" lang="zh" no>- **值**：</span>
<div class="cred">

```txt
prod
```

</div>


<span id="assignment.147" lang="zh" no>最后，我们希望所有生产机器在一套软件包和设置上实现标准化：

- <span id="assignment.54.1" lang="nolang" no>Advanced Options</span>:
  - <span id="assignment.54.4" lang="nolang" no>**User Data Template**</span>: prod/prod

若要完成，请点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>。

你能想象每次都要填写所有这些详细信息吗？大家都会放弃，环境中也会充斥着不一致性，而不一致性会让进一步的自动化变得更加困难。


> [!NOTE]
> 模板支持**版本控制**。如果您之后编辑模板，系统会创建一个新版本，而基于旧版本构建的机器仍会保留其溯源关系：提供一份完整的审计追踪，记录从哪个蓝图部署了什么内容，您的监管机构会对此非常看重。


📈 任务 2：在压力下扩展机群
=========================================

由于模板已经存在，只需点击几下即可部署多台服务器。


  


在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.148" lang="zh" no>前往 **<span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>** 并点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>，然后填写以下详细信息：

1. 选择 <span id="assignment.148.1" lang="nolang" no>**Multiple Instance**</span>
2. 将 <span id="assignment.39.3" lang="nolang" no>**Namespace**</span> 设置为 prod
3. 将 <span id="assignment.148.2" lang="nolang" no>**Name Prefix**</span> 设置为：</span>

<div class="cred">

```txt
appcluster
```

</div>


<span id="assignment.149" lang="zh" no>4. 将 <span id="assignment.149.1" lang="nolang" no>**Count**</span> 设置为 2
5. 勾选 <span id="assignment.149.2" lang="nolang" no>**Use VM Template**</span> 并将 <span id="assignment.149.3" lang="nolang" no>**Template**</span> 设置为 prod/prod-basic
6. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span></span>




<div id="702" class="story">

<span id="assignment.150" lang="zh" hist="vertrex-bank">风险分析团队开始将数据输入扩充后的机群，及时稳定了该银行的市场地位。</span>

</div>


<span id="assignment.151" lang="zh" no>🧹 任务 3：解除舰队戒备
===============================</span>

<div id="703" class="story">

<span id="assignment.152" lang="zh" hist="vertrex-bank">市场热潮逐渐平息。虚拟机陷入闲置，等待着下一波浪潮——但它会在今天到来吗？明天？还是下个月？对于这些高贵的服务器来说，等待比进行繁重的数据运算更为痛苦。</span>

</div>

<span id="assignment.153" lang="zh" no>您不再需要这么多虚拟机了，请一次性将它们全部删除（即使它们仍在启动也不用担心）。

  

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.154" lang="zh" no>导航至 <span id="assignment.40.2" lang="nolang" no>**Virtual Machines**</span> 部分：

1. 勾选您创建的所有新虚拟机旁边的 <span id="assignment.154.1" lang="nolang" no>**checkboxes**</span>
2. 点击 <span id="assignment.137.2" lang="nolang" no>**Delete**</span>，勾选 <span id="assignment.154.2" lang="nolang" no>**Delete All**</span>，然后点击 <span id="assignment.154.3" lang="nolang" no>**Delete**
</span></span>

<div id="704" class="story">

<span id="assignment.155" lang="zh" hist="vertrex-bank">这些高贵的虚拟机的苦难已经终结。你看到那烈火了吗，我的孩子？现在它们在英灵殿安息了。</span>

</div>




<span id="assignment.156" lang="zh" no>🏋️ 附加练习：面向对命令行感兴趣的人（可选）
==========================================================

刚接触 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span>？**请随意跳过。**否则，请在</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.157" lang="zh" no>，UI、主机群和 API 都保持一致：

- **将模板作为 API 对象进行检查**：模板及其版本也是资源：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get virtualmachinetemplates,virtualmachinetemplateversions -n prod
```

- **以 yaml 格式获取模板定义**：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get virtualmachinetemplates -n prod prod-basic -o yaml > template_prod-basic.yaml
template_version_name=`kubectl --kubeconfig .rodeo/harvester-kubeconfig get virtualmachinetemplateversions -n prod -o name |grep '/prod-basic-'`
kubectl --kubeconfig .rodeo/harvester-kubeconfig get -n prod ${template_version_name} -o yaml >> template_prod-basic.yaml
```

您可以查看文件 `template_prod-basic.yaml`：


```bash,wrap,run
less template_prod-basic.yaml
```


它包含的定义与您在任务 1 中用于创建模板的定义类似。



💼 为什么这很重要？
==============================================

- **自有硬件上的弹性。** <span id="assignment.157.1" lang="zh" hist="vertrex-bank">在银行自有数据中心实现云式横向扩展（与缩容）：无数据驻留问题，无出站流量账单。</span>
- **从工程层面消除人为错误。** 机器源自带有版本控制的黄金蓝图，而非凭记忆和肌肉反应：配置漂移绝不会在凌晨 2 点发生。
- **全生命周期经济性。** 资源下线只需勾选并点击一下，因此临时容量绝不会变成永久成本，这与以往的 <span id="ch1.intro1.1" lang="nolang" no>hypervisor</span> 无序蔓延截然相反。

点击 <span id="assignment.32.1" lang="nolang" no>**Check**</span> 继续。⚔️

📚 更多信息
===================</span>

- [<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>: Overview](https://documentation.suse.com/cloudnative/virtualization/latest/en/introduction/overview.html)
- [Creating <span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/create-vm.html)
