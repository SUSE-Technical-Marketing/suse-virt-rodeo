---
slug: the-arrival-welcome
id: ermykdy1tbse
type: challenge
title: "<span id="assignment.7" lang="zh" hist="vertrex-bank">🏦 第一章：抵达</span>"
teaser: <span id="assignment.8" lang="zh" hist="vertrex-bank">Vertex 信托银行正深陷遗留<span id="ch1.intro1.1" lang="nolang" no>hypervisor</span>成本的泥潭。步入董事会会议室，掌控 SUSE Virtualization，视察您的全新指挥中心。</span>
notes:
- type: text
  contents: |
    <span id="assignment.1" lang="zh" no># 欢迎来到 <span id="assignment.1.1"  lang="nolang" no>SUSE Virtualization Rodeo!</span>

    请稍候，我们正在为您准备实验环境。</span><span lang="zh" id="ch1.waiting1" hist="vertrex-bank">雨水猛烈地拍打着顶点信托银行总部的窗户……
    首席技术官莎拉正在董事会会议室等你。</span>
    <img class="logos" src="../assets/logos/suse_logo.svg"/>
tabs:
- id: 3veafppy6ial
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: ljaolp3q406m
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: ihjqc1cl533q
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: basic
timelimit: 2400
enhanced_loading: null
---

<span id="assignment.9" lang="zh" hist="vertrex-bank">🏦 第一章：抵达</span>
==========================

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
    border-left: 1px solid white;
    border-radius: 0;
    display: flex;
    align-items: center;
    background-color: #30ba78;   /* new: green copy-bar background */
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

<img class="logos" alt="Welcome!" src="../assets/01-chapter-img.png"/>


<div id="101" class="story">
<span lang="zh" id="ch1.intro1" hist="vertrex-bank">暴雨猛烈拍打着顶点信托银行（Vertex Trust Bank）总部的落地窗，将城市的天际线扭曲成一片灰蒙蒙的水雾虚影。而在玻璃幕墙环绕的高管会议室内，气氛同样动荡不安。首席技术官莎拉在房间里来回踱步，目光紧盯着悬挂在头顶上方的巨型显示屏，屏幕上正投射出一片刺眼的红色警报和性能预警。

她转向你，声音因极度疲惫而紧绷。*“我们在每一笔市场交易中都在损失宝贵的毫秒级时间。我们传统的 <span id="ch1.intro1.1" lang="nolang" no>hypervisor</span> 正被现代数字银行业务庞大的流量压垮。基础设施脆弱不堪，存储阵列频繁脱离同步，而软件许可费用正把我们的工程预算彻底榨干。如果继续受制于这些庞大而陈旧的单体系统，我们根本撑不过下一年。”*

你静静地坐在红木长桌的尽头，审视着她提供的架构原理图。作为一名顶尖的**基础设施架构师**，你被请来只有一个明确的目的：拯救顶点信托银行免于彻底的运营瘫痪。他们需要一座通往云原生世界的桥梁，且无需从零开始重构整个应用技术栈。

*“我们有解决方案，莎拉，”* 你终于开口，合上笔记本电脑，发出一声令人心安的脆响。*“我们将把整个数据中心迁移至 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>。我们会让你们的传统系统步入现代时代，而且整个过程将平稳顺畅、分毫不乱。”*</span>
</div>


<span id="assignment.2" lang=zh no>你的旅程现在开始。在开始瓦解旧世界之前，你需要在新世界立足并深入了解该环境。



## 什么是 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>？

<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>（也称为 **<span id="assignment.2.1" lang="nolang" no>Harvester</span>**）是基于 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 构建的现代化开源超融合基础架构（HCI）平台。它直接运行在裸机上，并在云原生基础上为银行提供企业级**虚拟机**，<span id="ch1.intro2"  lang="zh" hist="vertrex-bank">正是顶点信托银行所需要的桥梁</span>：

- **<span id="assignment.2.3" lang="nolang" no>KubeVirt</span> + <span id="assignment.2.4" lang="nolang" no>KVM</span>/<span id="assignment.2.5" lang="nolang" no>QEMU</span>**：作为原生 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 工作负载的企业级虚拟化。其底层依托历经实战检验的 **<span id="assignment.2.4" lang="nolang" no>KVM</span>/<span id="assignment.2.5" lang="nolang" no>QEMU</span>** 组合，这套技术数十年来一直是 <span id="assignment.2.6" lang="nolang" no>Linux</span> 虚拟化的基石，这也是该平台能够运行各种客户机操作系统的原因，<span id="ch1.intro3"  lang="zh" hist="vertrex-bank">包括那些仍在银行积灰最深的遗留角落中服役、耐心等待迁移的极其老旧的系统</span>
- **<span id="assignment.2.7" lang="nolang" no>SUSE Storage</span> (<span id="assignment.2.8" lang="nolang" no>Longhorn</span>)**：跨每个节点的分布式、多副本块存储，开箱即用。<span id="ch1.intro4"  lang="zh" hist="vertrex-bank">而如果银行日后更倾向于不同的存储方式</span>，**任何兼容 <span id="assignment.2.9" lang="nolang" no>CSI</span> 的存储驱动程序均可直接接入**，自由选择，绝无锁定
- **<span id="assignment.2.10" lang="nolang" no>Software-defined networking</span>**：无需碰任何线缆即可实现 VLAN 和隔离的覆盖网络
- **单张开源账单**：无按插槽收取的 <span id="ch1.intro1.1" lang="nolang" no>hypervisor</span> 税
- **真正倾听的 <span id="assignment.2.11" lang="nolang" no>Support</span>**：SUSE 客户一直将 **SUSE <span id="assignment.2.11" lang="nolang" no>Support</span>** 评为业内最佳之一，他们的反馈直接决定了产品的未来发展方向。试着向闭源厂商要求一张参与决策的座席吧

由于该平台运行*在* <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 之上，容器化工作负载可以运行在完全相同的集群中。从第一天起就要分清分工：<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> UI 负责管理**虚拟机**；而管理容器（以及管理整个集群舰队）则是 <span id="assignment.2.12" lang="nolang" no>**Rancher Prime**</span> 的职责，你稍后就会见到它。

<span id="ch1.intro5"  lang="zh" hist="vertrex-bank">每一个榨干银行预算的专有组件，都有现代化的开源替代品：</span>

| 旧世界（按插槽许可） | <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> |
|--------------------------------------|---------------------|
| ISAware 专有 <span id="ch1.intro1.1" lang="nolang" no>hypervisor</span> | <span id="assignment.2.3" lang="nolang" no>KubeVirt</span> + <span id="assignment.2.4" lang="nolang" no>KVM</span> |
| 专有存储阵列 |  SUSE 存储，或任何 <span id="assignment.2.9" lang="nolang" no>CSI</span> 驱动程序 <span id="ch1.intro6"  lang="zh" hist="vertrex-bank">银行选择</span> |
| 闭源 SDN | <span id="assignment.2.13" lang="nolang" no>Kube-OVN</span> + <span id="assignment.2.14" lang="nolang" no>Multus</span> |
| ISAware 指挥王座 | <span id="assignment.2.15" lang="nolang" no>SUSE Rancher Prime</span> |

无厂商锁定。无虚拟化税。无专有内核。**单一平台，单张账单**，<span id="ch1.intro7"  lang="zh" hist="vertrex-bank">正是你在会议室里答应莎拉的</span>。



## 🎯 你的任务目标

1. 登录并查看统一仪表板
2. 认识指挥中心 Rancher Prime！
3. 验证分布式存储架构
4. 测试你的管理终端访问权限




<span id="ch1.intro8"  lang="zh" hist="vertrex-bank">> [!NOTE]
> 免责声明：本实验旨在用于教学目的，而非提供关于如何为“银行”配置生产环境的指导，所做出的大多数决策均是结合了本环境的局限性和目的。</span>




🔐 登录凭据
=============================

供你备查，你的架构师凭据如下：</span>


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


<span id="assignment.3" lang=zh> [!NOTE]
> UI 使用自签名证书。出现浏览器安全警告时请选择接受。如果页面未能立即加载，可能是实验环境仍在启动中。请等待一分钟并刷新标签页。

> [!NOTE]
> 如果您更喜欢在自己的浏览器中操作，而不是使用内嵌标签页，可以直接访问实验主机：
> https://kvm-host.[[ Instruqt-Var key="_SANDBOX_ID" hostname="kvm-host" ]].instruqt.io:8443




📊 任务 1：登录并检查统一仪表板
===================================================

导航至</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.4" lang=zh选项卡，并使用您的凭据登录。

![01-connect_to_cluster.gif](../assets/chapter1-connect_to_cluster.gif)

花点时间查看主</span>  <span id="assignment.5" lang="nolang" no>**Dashboard**</span><span id="assignment.6" lang=zh：这是您整个任务的指挥中心。


> [!NOTE]
> 请先不要进行任何更改。我们目前只是先熟悉环境。


- 第一部分包含整体数据指标：
  - 集群由 **<span id="assignment.6.1" lang="nolang" no>Hosts</span>** 组成
  - **<span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>**（运行中和已停止）
  - 可用于部署新虚拟机的 **<span id="assignment.6.3" lang="nolang" no>Images</span>**
  - 使用中的 **<span id="assignment.6.4" lang="nolang" no>Volumes</span>**
  - 可用的 **<span id="assignment.6.5" lang="nolang" no>Disks</span>**

点击其中的每一项都会进入包含更多信息的专用部分。点击 **<span id="assignment.6.1" lang="nolang" no>Hosts</span>**：

您将看到每个主机的预留和已用资源的详细视图，以及主机的 IP 地址和其他详细信息。

请注意每行末尾的图标：点击它们会打开一个菜单，其中包含针对该主机的不同操作。

返回 **<span id="assignment.6.6" lang="nolang" no>Dashboard</span>**，看看还有什么内容：

- 第二部分 **<span id="assignment.6.7" lang="nolang" no>Capacity</span>** 列出了集群中当前预留和可用的资源。

- 其下方是一个包含两个标签页的部分：

  - **<span id="assignment.6.8" lang="nolang" no>Cluster Metrics</span>**：集群的实时指标；在排查性能问题时非常有用。

  - **<span id="assignment.6.9" lang="nolang" no>Virtual Machine Metrics</span>**：虚拟机的实时指标；请注意，如果没有虚拟机正在运行，则没有数据显示。

- 位于底部的最后一部分 **<span id="assignment.6.10" lang="nolang" no>Events</span>** 显示了集群中正在发生的最新事件。

现在进一步查看界面周围。右上角有一个下拉菜单，当前已选中 **All Namespaces**。它允许您聚焦于特定的命名空间。这里的命名空间是 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 命名空间：一种组织资源并为其内部的所有内容分配专用权限的方式，其概念类似于“组”。在本章底部，您将找到包含更多信息的链接；您在 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 中学到的许多概念都直接适用于 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>。

**铃铛图标**包含通知和告警，再往右的**用户图标**可引导您前往用户设置以及用于自动化访问的密钥。

左侧有一列不同的功能分区。我们现在不会逐一浏览所有内容。您将在接下来的章节中查看其中的许多部分。请注意，这些部分会根据启用或禁用的插件而发生变化。

最后，在左下角点击 **<span id="assignment.2.11" lang="nolang" no>Support</span>**。
它将带您进入一个页面，其中包含指向文档和其他支持资源的链接，以及两个重要部分：

- **<span id="assignment.6.11" lang="nolang" no>Generate a <span id="assignment.2.11" lang="nolang" no>Support</span> Bundle</span>**：生成一个文件，帮助 SUSE <span id="assignment.2.11" lang="nolang" no>Support</span> 在无需直接访问您环境的情况下排查问题。
- **<span id="assignment.6.12" lang="nolang" no>Download KubeConfig</span>**：为您提供 kubeconfig 文件，您可以使用它通过控制台中的 kubectl 和其他工具来管理此集群。

如果您还有时间，请在继续进行下一个任务之前先熟悉这些部分。


> [!NOTE]
> 您在此仪表板中看到的所有内容（虚拟机、卷、网络）底层都是 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 资源。界面是您执行此任务的主要工具；如果您对底层机制感到好奇，终端已准备就绪，可供进行可选的附加演练。



🐮 任务 2：了解指挥中心 Rancher Prime
=================================================

该平台还可以连接到 **Rancher Prime**，<span id="ch1.task2a"  lang="zh" hist="vertrex-bank">而且，了解在银行的新世界中谁负责什么至关重要：</span>

- <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 管理该集群上的**虚拟机**。
- **Rancher Prime** 则**同时管理多个集群**（每个分支数据中心中的每个 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 集群），加上集中式的**用户、角色和访问控制（<span id="assignment.6.13" lang="nolang" no>RBAC</span>）**，以及银行将与虚拟机一起运行的**容器工作负载**。

让我们看看 Rancher 内部有什么。

打开 [button label="Rancher Prime UI" variant="success"](tab-2)，使用相同的凭据登录，然后从左侧菜单中选择 **Virtualization Management**。


  


从这里您可以管理多个 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 集群。导入现有集群：

1. 点击 **Import Existing**
2. 将 **Cluster Name** 设置为


```txt
mysusevirt1
```



3. 点击 **Create**
4. 出现一个新屏幕。上面显示了一个 URL；复制该 URL 以用于后续步骤。
5. 在其下方可以看到注册说明。按照说明操作，在编辑 cluster-registration-url 设置时记得选择 **<span id="assignment.6.14" lang="nolang" no>Insecure Skip TLS Verify</span>**。这应该在 [button label="SUSE Virtualization UI" variant="success"](tab-0) 中完成。

6. 切换回 [button label="Rancher Prime UI" variant="success"](tab-2)，并点击界面左上角的“<span id="assignment.2.1" lang="nolang" no>Harvester</span> Clusters”。

注意集群名称旁边的状态：**<span id="assignment.6.15" lang="nolang" no>Pending</span>**。它正在等待集群完成注册流程。

留在 Rancher 界面中，观察状态从 **<span id="assignment.6.15" lang="nolang" no>Pending</span>** 变为 **<span id="assignment.6.16" lang="nolang" no>Waiting</span>**，最后变为 **<span id="assignment.6.17" lang="nolang" no>Active</span>**。

现在返回 **<span id="assignment.2.1" lang="nolang" no>Harvester</span> Clusters**：集群已显示在列表中。

让我们看看在这里还可以做些什么。点击集群行末尾的图标；将弹出一个包含若干选项的菜单：

- **<span id="assignment.6.18" lang="nolang" no>Kubectl Shell</span>**：打开一个连接到集群的 shell，您可以在其中针对集群运行 kubectl 命令。
- **<span id="assignment.6.12" lang="nolang" no>Download KubeConfig</span>**：与您在 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 界面中看到的相同。
- **<span id="assignment.6.19" lang="nolang" no>Download YAML</span>**：下载 YAML 格式的集群定义；您可以将其用作模板以自动化方式导入新集群（这在集群界面中还需要额外的一步）。

最后，点击集群名称本身
- 它将带您进入嵌入在 Rancher 界面中的 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 界面
- 注意在左侧列的菜单上出现了一个“<span id="assignment.6.13" lang="nolang" no>RBAC</span>”条目，我们可以控制谁可以对我们的集群执行什么操作。


借助 Rancher，您可以从一个地方轻松操作多个集群。



> [!NOTE]
> 有一个专门针对 SUSE Rancher Prime 的训练营（rodeo），欢迎随时参加！



⌨️ 任务 3：测试您的管理终端访问权限
===================================================

您将在此界面的 UI 中度过大部分任务时间，<span id="ch1.task3a"  lang="zh" hist="vertrex-bank">但架构师总是会验证自己的紧急访问权限</span>。点击 [button label="Cluster Terminal" variant="success"](tab-1) 标签页，并运行一条命令以检查与底层 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 引擎的连接是否处于活动状态：


```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get VirtualMachine -A
```

您应该会看到每个命名空间中存在的 <span id="assignment.6.2" lang="nolang" no>Virtual Machines</span> 列表。



💾 附加演练：验证分布式存储结构（可选）
====================================================================

<span id="ch1.bonus1a"  lang="zh" hist="vertrex-bank">健康的存储后端是银行业务的关键。</span>。<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 使用 **<span id="assignment.2.7" lang="nolang" no>SUSE Storage</span>** 在整个集群中复制每个存储卷。


  


[button label="SUSE Virtualization UI" variant="success"](tab-0) 已经显示了有关存储健康状况的信息，但也可以通过启用**扩展开发者功能（Extension developer features）**来访问 <span id="assignment.2.7" lang="nolang" no>SUSE Storage</span>（<span id="assignment.2.8" lang="nolang" no>Longhorn</span>）仪表板：

1. 点击右上角的**用户图标**
2. 选择 **Preferences**
3. 勾选 **Enable Extension developer features**

返回 **Home**，并在左下角点击 **<span id="assignment.2.11" lang="nolang" no>Support</span>**。

您现在将看到两个新部分：

- **<span id="assignment.6.20" lang="nolang" no>Access Embedded</span> Rancher UI**
- **<span id="assignment.6.20" lang="nolang" no>Access Embedded</span> <span id="assignment.2.7" lang="nolang" no>SUSE Storage</span> (<span id="assignment.2.8" lang="nolang" no>Longhorn</span>) UI**

点击 **<span id="assignment.2.8" lang="nolang" no>Longhorn</span> UI** 部分。

它将带您进入 <span id="assignment.2.7" lang="nolang" no>SUSE Storage</span> <span id="assignment.6.6" lang="nolang" no>Dashboard</span>，所有状态应均为绿色。
如果有节点不可调度或卷降级，<span id="assignment.2.7" lang="nolang" no>SUSE Storage</span> 已经在其他地方重建副本，但您始终需要确认您的实际基准情况。


🏋️ 附加演练：供对命令行感兴趣的人员（可选）
==========================================================

刚接触 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span>？**随意跳过**：所有重要的内容都在 UI 中。如果您想窥探底层机制，可以在 [button label="Cluster Terminal" variant="success"](tab-1) 中运行这些额外的检查：

- **查看 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 控制平面和 CoreDNS 端点：**

```bash,wrap,run
kubectl cluster-info --kubeconfig .rodeo/harvester-kubeconfig
```

- **检查集群组件健康状况**：查询控制平面的健康端点；每项检查（etcd、informers、shutdown hooks）都应报告 `ok`：

```bash,wrap,run
kubectl get --raw='/readyz?verbose' --kubeconfig .rodeo/harvester-kubeconfig
```

- **确认架构中的每个节点都已就绪：**

```bash,wrap,run
kubectl get nodes --kubeconfig .rodeo/harvester-kubeconfig
```

  所有节点都应显示 `Ready`。

- **验证核心虚拟化服务是否正在运行：**

```bash,wrap,run
kubectl get pods -n harvester-system --kubeconfig .rodeo/harvester-kubeconfig | grep -v Completed
```

  所有 Pod 都应处于 `Running` 状态。

- **确认银行正在运行的确切平台版本：**

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get settings.harvesterhci.io server-version
```

💼 为什么这很重要？
==============================================

- **单一指挥中心。** 虚拟机、存储和网络均可通过单个仪表板查看，无需再同时应对三个具有三种独立许可证的独立管理控制台。
- **从一开始就具备 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 原生特性。** 仪表板中的所有内容在底层都是 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 资源。容器团队现有的技能可以直接迁移应用，同时虚拟机团队可以获得友好的点击式操作界面。
- **包含集群队列管理和 <span id="assignment.6.13" lang="nolang" no>RBAC</span>。** Rancher Prime 是 <span id="ch1.why1"  lang="zh" hist="vertrex-bank">准备好掌控该银行将要运行的每一个集群，只需一次登录和一套访问规则。</span>
- **开箱即用的分布式存储。** <span id="assignment.2.7" lang="nolang" no>SUSE Storage</span> 可自动跨节点复制数据。

一旦确认控制平面响应正常、存储健康状况良好且您的管理访问权限已得到保障，您就可以进一步深入设施内部了。

点击 **Check** 进入数据中心深处。🛗

📚 更多信息
===================</span>


- [<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>: Overview](https://documentation.suse.com/cloudnative/virtualization/latest/en/introduction/overview.html)
- [Hardware and Network Requirements](https://documentation.suse.com/cloudnative/virtualization/latest/en/installation-setup/requirements.html)
- [<span id="assignment.2.2" lang="nolang" no>Kubernetes</span> concepts](https://kubernetes.io/docs/concepts/overview/)
