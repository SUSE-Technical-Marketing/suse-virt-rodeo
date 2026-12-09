---
slug: a-new-horizon-whats-next
id: qzmycpm7jtwa
type: challenge
title: "<span id="assignment.158" lang="zh" no>🌅 第八章：新的地平线</span>"
teaser: <span id="assignment.159" lang="zh" hist="vertrex-bank">该银行完全运行在<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>之上。
  绕场庆祝一番，回顾你所掌握的一切，并规划你的新技能将引领你自己的数据中心走向何方。</span>
tabs:
- id: jw4tji5y1jbv
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: gjstzqppnxay
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: ohjx4w0pk1mb
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: basic
timelimit: 1800
enhanced_loading: null
---
<span id="assignment.160" lang="zh" no>🌅 第八章：新地平线
============================</span>
<style type="text/css">
  * {
    font-family: suse;
    src: url('https://fonts.google.com/specimen/SUSE');
  }
  .suse { color: #30ba78; }
  .virt { color: #30ba78; }
  .bank { color: #d4af37; }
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


</style>

<img class="logos" alt="Welcome!" src="../assets/chapter-img-a_new_horizon.png"/>

<div id="901" class="story">

<span id="assignment.161" lang="zh" hist="vertrex-bank">尘埃终于落定。数据中心一片静谧，笼罩在完美协同运转的 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 节点所散发的柔和绿光之中。

Vertex Trust 银行不再受过去的桎梏所束缚。如今，它完全运行在一套精简、高性能的云原生虚拟化技术栈之上。

莎拉站在你身旁，注视着主屏幕上的统一仪表盘。“我原本以为这根本不可能实现，”她难以置信地摇了摇头，坦言道，“我们在完全相同的底层架构上，同时运行着容器化微服务和单体账本。我们的存储实现了分布式，网络是软件定义的，而我们的软件授权成本更是断崖式下降。”

她转向你，伸出了手。“谢谢你。你拯救的不仅是我们的基础设施——你拯救了整家银行。”</span>

</div>

<span id="assignment.162" lang="zh" no>## 🏆 你的成就

在这里的时光里，你克服了重重险阻：

| 章节 | 危机 | 你掌握的技能 |
|:--------|:-------|:-------------------|
| 🏦 初来乍到 | 陷入泥潭的传统数据中心 | 检查平台仪表板、<span id="assignment.2.8" lang="nolang" no>Longhorn</span>存储以及 Rancher Prime |
| 🛗 地下鸿沟 | 两个相互割裂的硬件孤岛 | 在同一个 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 架构上统一虚拟机与容器 |
| ⚡ 闪电崩盘 | 市场崩溃 | 利用镜像、卷和 cloud-init 在数分钟内部署虚拟机 |
| 🌊 汹涌浪潮 | 被水淹没的服务器机柜 | 零停机热迁移与一键节点排空 |
| 🕵️ 隐形入侵者 | 横向攻击路径 | 软件定义 VLAN 与隔离的 SDN 子网 |
| ⏪ 难以置信的失误 | 被误删的 1 亿美元记录 | 快照、暂存克隆、存储分层以及定时集群外备份 |
| 🤠 奔腾狂潮 | 算力饥荒 | 金牌虚拟机模板，按需快速批量创建完全相同的集群 |</span>


<div id="902" class="story">

<span id="assignment.163" lang="zh" hist="vertrex-bank">您在 Vertex Trust Bank 的工作已经完成——但数字前沿广袤无垠，且在不断演进。总有新的架构需要去设计，新的系统需要进行现代化改造。</span>

</div>


<span id="assignment.164" lang="zh" no>🔐 登录凭据
====================

<span id="assignment.69.1" lang="nolang" no>**SUSE Virtualization**</span> UI 与 **Rancher Prime** UI 使用相同的凭据。</span>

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



<span id="assignment.165" lang="zh" no>🧭 胜利巡礼：实验室依然属于你
=======================================

实验环境在计时结束前将一直保持可用。欢迎随时深入探索仪表板，并在你所构建的基础设施上进行实验。以下是一些建议：

- **最后盘点一下你建立的帝国。** 巡视</span>[button label="SUSE Virtualization UI" variant="success"](tab-0)<span id="assignment.166" lang="zh" no>: <span id="assignment.40.2" lang="nolang" no>**Virtual Machines**</span> 页面、你定义的 **Networks**、**Templates** 蓝图，以及 **Backup & Snapshot** 历史：本周的每一次危机都在这里留下了印记。

- **设计你自己的危机。** 从零开始创建一台新 VM：挑选镜像、配置规格、配置 cloud-init、创建快照、执行热迁移。这次没有指导步骤。你已经知道该怎么做了。

- **面向命令行爱好者（可选）：** API 任你掌控：

```bash,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get vm -A && kubectl  --kubeconfig .rodeo/harvester-kubeconfig get network-attachment-definitions -A && kubectl --kubeconfig .rodeo/harvester-kubeconfig get VirtualMachineBackup -A
```</span>


<span id="assignment.167" lang="zh" no>🚀 展望未来，您的下一步是什么？
===============================

- 📖 深入研读 [SUSE 虚拟化文档](https://documentation.suse.com/cloudnative/virtualization/latest/en/introduction/overview.html) 中的深层技术架构，不断精进您的技能。

- 🐮 了解如何通过 [<span id="assignment.2.15" lang="nolang" no>SUSE Rancher Prime</span>](https://documentation.suse.com/cloudnative/rancher-manager/latest/en/rancher-manager.html) **大规模管理海量此类集群**（通过一个 Rancher Prime 管理每个分支数据中心中的每一个 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 集群）。

- 🧪 在家中自行搭建：<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 是开源的。获取 ISO 镜像，将其安装在任何闲置的 x86 设备上，即可运行您自己的虚拟机。

- 🤝 在这条探索之路上，您绝非孤军奋战：SUSE 客户始终将 <span id="assignment.167.1" lang="nolang" no>**SUSE Support**</span> 评为业内顶尖水平，而且客户的反馈会直接推动产品的演进。与 SUSE 合作意味着您拥有参与决策的席位，而不仅是工单队列中的一个编号。这就是开源的与众不同之处。

- 💬 与您的 SUSE 代表交流，探讨当面对**您**放置在机房最隐蔽角落的遗留集群时，这个故事又将如何书写。</span>

<div id="903" class="story">

<span id="assignment.168" lang="zh" hist="vertrex-bank">能与您并肩工作是我的莫大荣幸！

**祝迁移顺利！** 🎉</span>

</div>

<span id="assignment.169" lang="zh" no>📚 更多信息
===================

- [<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span>：概述](https://documentation.suse.com/cloudnative/virtualization/latest/en/introduction/overview.html)
- [创建 <span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/create-vm.html)
- [实时迁移](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/live-migration.html)
- [备份与恢复](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/backup-restore.html)
- [集群网络](https://documentation.suse.com/cloudnative/virtualization/latest/en/networking/cluster-network.html)</span>
