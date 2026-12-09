---
slug: the-invisible-intruder-networking
id: 6y9uhwn9zyll
type: challenge
title: "<span id="assignment.100" lang="zh" hist="vertrex-bank">🕵️ 第五章：隐形入侵者</span>"
teaser: <span id="assignment.101" lang="zh" hist="vertrex-bank">凌晨两点的安全警报。公共 Web 服务器与银行最敏感的数据库处于同一个扁平网络中。构建一个软件定义保险库，并将数据库锁定在其中。</span>
tabs:
- id: 69jpoti7gjds
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: hssojxkhutjx
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: pg01vcvbyns3
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: intermediate
timelimit: 3000
enhanced_loading: null
---
<span id="assignment.102" lang="zh" hist="vertrex-bank">🕵️ 第五章：隐形入侵者
=====================================</span>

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

<img class="logos" alt="Welcome!" src="../assets/05-chapter-img.png"/>

<div id="501" class="story">

<span id="assignment.103" lang="zh" hist="vertrex-bank">现在是凌晨两点。数据中心里一片寂静，只有散热风扇发出有节奏的嗡鸣声。你一边喝着放凉的咖啡，一边审查每日遥测日志，突然，屏幕上红光闪烁。一条来自安全运营中心的高优先级紧急警报强行弹窗，覆盖了你的控制面板。

自动化漏洞扫描检测到了一个严重的架构缺陷：银行面向公众的营销**Web服务器**，竟然与高度机密的 insider-threat-db（内部威胁数据库）虚拟机处于完全相同的扁平网络层上。

如果威胁行为者攻破了这个公开网站，他们就能获得一条直接且畅通无阻的横向通路，长驱直入银行最敏感的内部安全数据库。在传统基础架构中，要修复这一问题，不仅得叫醒资深网络工程师团队，还得在漆黑的机房里重新插拔跳线调整交换机端口，甚至要冒着产生灾难性路由环路的巨大风险。

但你不需要物理线缆。**软件定义网络**的力量就在你的指尖。你必须在入侵发生前，构建一个坚不可摧的数字保险库，将数据库牢牢锁在其中。</span>

</div>

<span id="assignment.104" lang="zh" no>## 软件定义网络的两个层级

<span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 为您提供从经典 VLAN 划分到企业级 SDN 的全方位功能——而银行过去曾不得不为此单独购买闭源 SDN 许可证：

| 层级 | 技术 | 今晚用途 |
|-------|-----------|-------------|
| L2 / VLAN 桥接 | **<span id="assignment.2.14" lang="nolang" no>Multus</span>** | 用于隔离数据库的金库 VLAN |
| SDN / 隔离覆盖区 | **<span id="assignment.2.13" lang="nolang" no>Kube-OVN</span>** | 无外部路径的私有子网，甚至支持重叠的 CIDR |



## 🎯 你的任务目标

1. 为生产环境连接一个闭环物理网络
2. 为开发环境构建一个同样隔离的 SDN
3. 学习如何将虚拟机迁移至新网络



🔐 登录凭据
====================

<span id="assignment.69.1" lang="nolang" no>**SUSE Virtualization**</span> UI 与 <span id="assignment.2.12" lang="nolang" no>**Rancher Prime**</span> UI 使用相同的凭据。</span>

<span id="assignment.10" lang="nolang" no>Username</span>:

<div class="cred">

```txt
admin
```

</div>

<span id="assignment.105" lang="nolang" no>Password</span>:

<div class="cred">

```txt
[[ Instruqt-Var key="RANCHER_PASSWORD" hostname="kvm-host" ]]
```

</div>



<span id="assignment.106" lang="zh" no>🧱 任务 1：连接闭环物理网络
=================================================

我们的团队已为 <span id="ch1.intro1.2" lang="nolang" no>SUSE Virtualization</span> 节点配置了一个额外的专用网卡（NIC），该网卡以物理闭环的方式相连。让我们将其用于传输最重要的流量，并创建一个隔离的生产网络。

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.107" lang="zh" no>，在左侧菜单中导航至 <span id="assignment.107.1" lang="nolang" no>**Networks**</span>，然后选择 <span id="assignment.107.2" lang="nolang" no>**Cluster Network Configuration**</span>：

1. 点击 <span id="assignment.107.3" lang="nolang" no>**Create a Cluster Network**</span>
2. 将 <span id="assignment.19.4" lang="nolang" no>**Name**</span> 设置为：</span>

<div class="cred">

```txt
closed-loop
```

</div>

<span id="assignment.108" lang="zh" no>3. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>

新的集群网络会出现在列表中。现在为其分配一个物理接口：在闭环集群网络所在的同一行中点击 <span id="assignment.108.1" lang="nolang" no>**Create Network Configuration**</span>，然后填写以下详细信息：

1. 将 <span id="assignment.19.4" lang="nolang" no>**Name**</span> 设置为：</span>

<div class="cred">

```txt
closed-loop
```

</div>

<span id="assignment.109" lang="zh" no>注意 <span id="assignment.27" lang="nolang" no>**Node Selector**</span> 部分，在这里我们可以指定网络在何处可用。

2. 在 <span id="assignment.109.1" lang="nolang" no>**Uplink**</span> 下，将 <span id="assignment.109.2" lang="nolang" no>**NICs**</span> 设置为 ens5

3. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>



  


现在在其之上定义面向 VM 的网络。选择 <span id="assignment.109.3" lang="nolang" no>**Virtual Machine Networks**</span> 并点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span> 来定义一个新的安全边界：

- <span id="assignment.39.3" lang="nolang" no>**Namespace**</span>: prod
- <span id="assignment.19.4" lang="nolang" no>**Name**</span>:</span>

<div class="cred">

```txt
secure-loop-prod
```

</div>

<span id="assignment.110" lang="zh" no>- <span id="assignment.110.1" lang="nolang" no>Basics</span>:
  - <span id="assignment.110.2" lang="nolang" no>**Type**</span>: UntaggedNetwork
  - <span id="assignment.110.3" lang="nolang" no>**Cluster Network**</span>: closed-loop

点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>。


  


返回 <span id="assignment.109.3" lang="nolang" no>**Virtual Machine Networks**</span> 列表，secure-loop-prod 会显示为 <span id="assignment.110.4" lang="nolang" no>**Active**</span> 状态。



🔒 任务 2：创建闭环 SDN
===================================

现在为开发环境创建相同类型的隔离。<span id="assignment.110.5" lang="zh" hist="vertrex-bank">添加新的网卡和布线成本高昂，开发环境不需要那么多专用资源，因此这次你将使用**软件定义网络**。</span>


  


前往 <span id="assignment.110.6" lang="nolang" no>**Networks > Virtual Machine Networks**</span> 并点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>，然后填写以下详细信息：

- <span id="assignment.39.3" lang="nolang" no>**Namespace**</span>: prod
- <span id="assignment.19.4" lang="nolang" no>**Name**</span>:</span>

<div class="cred">

```txt
secure-loop-dev
```

</div>

<span id="assignment.111" lang="zh" no>- <span id="assignment.110.1" lang="nolang" no>Basics</span>:
  - <span id="assignment.110.2" lang="nolang" no>**Type**</span>: OverlayNetwork

点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>。


  


现在创建 SDN 子网。前往 <span id="assignment.111.1" lang="nolang" no>**Virtual Private Cloud**</span>，在 ovn-cluster 虚拟私有云的选项卡上点击 <span id="assignment.111.2" lang="nolang" no>**Create Subnet**</span>，然后填写以下详细信息：

- <span id="assignment.19.4" lang="nolang" no>**Name**</span>:</span>

<div class="cred">

```txt
secure-vpc-dev
```

</div>

<span id="assignment.112" lang="zh" no>- <span id="assignment.112.1" lang="nolang" no>Basic</span>:
  - <span id="assignment.112.2" lang="nolang" no>**CIDR**</span>:</span>

<div class="cred">

```txt
192.168.32.0/24
```

</div>

<span id="assignment.113" lang="zh" no>- <span id="assignment.113.1" lang="nolang" no>**Provider**</span>: prod/secure-loop-dev
  - <span id="assignment.113.2" lang="nolang" no>**Gateway IP**</span>:</span>

<div class="cred">

```txt
192.168.32.1
```

</div>

<span id="assignment.114" lang="zh" no>- <span id="assignment.114.1" lang="nolang" no>**Dynamic Host Configuration Protocol (DHCP)**</span>: <span id="assignment.114.2" lang="nolang" no><b class="highlightcopy">Enabled</b></span>
  - <span id="assignment.114.3" lang="nolang" no>**Private Subnet**</span>: <span id="assignment.114.2" lang="nolang" no><b class="highlightcopy">Enabled</b></span>

点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>。

现在您可以将网络 prod/secure-loop-dev 分配给任何虚拟机，并且它只能与同一网络上的虚拟机通信。


如果您想查看 ovn-cluster 虚拟私有云标签页上的拓扑结构，请点击 <span id="assignment.114.4" lang="nolang" no>**Topology**</span>，这在您拥有多个子网时特别有用。


🎯 任务 3：为虚拟机配置新网络
=====================================================


您已经拥有了两个新的隔离网络。现在该向您的同行演示如何将它们挂载到虚拟机上了。


  


<span id="assignment.114.5" lang="zh" hist="vertrex-bank">您不需要亲自进行更改，只是演示一下具体是如何操作的，为此我们将选择生产服务器：</span>

返回 <span id="assignment.40.2" lang="nolang" no>**Virtual Machines**</span> 仪表板并找到目标虚拟机（ **webserver-prod** ）：

1. 点击该行中的 ，然后选择 <span id="assignment.114.6" lang="nolang" no>**Edit Config**</span>
2. 转到 <span id="assignment.107.1" lang="nolang" no>**Networks**</span> 标签页
3. 为生产系统选择网络 prod/secure-loop-prod，或为开发系统选择 prod/secure-loop-dev
4. 点击 <span id="assignment.114.7" lang="nolang" no>**Save**</span>
5. 再次点击 ，然后选择 <span id="assignment.114.8" lang="nolang" no>**Restart**</span>

虚拟机启动并连接到新网络。无需等待其启动完成。



> [!IMPORTANT]
> 在大多数情况下，如果虚拟机当前正在运行，您必须**先将其停止**才能激活硬件修改。



🏋️ 额外演练：针对对命令行感兴趣的人（可选）
==========================================================

刚接触 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span>？**请随意跳过**：我们已经创建好了隔离网络。这些可选演练使用纯 <span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 工具添加了一个额外的隔离网络。

**QA 需要一个额外的隔离网络：<span id="assignment.2.2" lang="nolang" no>Kubernetes</span> 网络策略。** 我们需要在 QA 中复现此设置，以确保在进入生产环境时不会发生意外情况，并在 VLAN 隔离之下的 Pod 级别应用严格的策略来丢弃未授权的流量。在</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.115" lang="zh" no>，对安全命名空间应用默认全部拒绝的入站策略：

```bash,run
cat << EOF | kubectl --kubeconfig .rodeo/harvester-kubeconfig apply -f -
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: default-deny-all
  namespace: prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
EOF
```

确认策略已生效：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get networkpolicy -n prod
```


为取证团队创建一个完全独立的区域：

```bash,run
cat << EOF | kubectl --kubeconfig .rodeo/harvester-kubeconfig apply -f -
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: forensics-zone
  namespace: prod
  labels:
    network.harvesterhci.io/clusternetwork: secure-loop-prod
    network.harvesterhci.io/type: OverlayNetwork
spec:
  config: '{"cniVersion":"0.3.1","name":"forensics-zone","type":"kube-ovn","provider":"forensics-zone.prod.ovn","server_socket":"/run/openvswitch/kube-ovn-daemon.sock"}'
EOF
```

```bash,run
cat << EOF | kubectl --kubeconfig .rodeo/harvester-kubeconfig apply -f -
apiVersion: kubeovn.io/v1
kind: Subnet
metadata:
  name: forensics-zone
spec:
  cidrBlock: "172.16.1.0/24"
  gateway: "172.16.1.1"
  excludeIps:
    - "172.16.1.1"
  protocol: IPv4
  natOutgoing: false
  private: true
  provider: forensics-zone.prod.ovn
  vpc: ovn-cluster
EOF
```

> [!NOTE]
> 每个区域都会获得自己的专属网络（并因此获得各自隔离的逻辑交换机），这正是实现真正隔离的关键所在。<span id="assignment.2.13" lang="nolang" no>Kube-OVN</span> 仍然强制执行每个 VPC 的一条规则：同一 VPC（`ovn-cluster`）中的任意两个子网都不能共享 CIDR，即便位于不同网络中也是如此，这就是为什么 `forensics-zone` 使用了不同的网段。区域之间真正重叠的地址空间也是可行的，只是需要第二个自定义 VPC，这超出了本次演练的范围。

验证两个区域均已存在且配置了 `natOutgoing: false`：无出向路径，亦无入向路径：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get subnets.kubeovn.io -o custom-columns=NAME:.metadata.name,CIDR:.spec.cidrBlock,PRIVATE:.spec.private,NAT:.spec.natOutgoing
```

两个保险库，两个独立的私有网络，零共享数据包。挂载到任一区域的虚拟机只能与同一子网内的邻居通信，**无法与其它任何对象通信**：无需专有 SDN 许可证即可实现微隔离，完全在软件层面构建与销毁。

💼 为什么这很重要？
==============================================

- **凌晨 2 点，纯软件实现的隔离。** 曾经需要召开变更控制会议并重新拉线的繁琐工程，如今只需三分钟配置即可搞定，同时威胁窗口仍处于关闭状态。
- **默认纵深防御。** 第 2 层的 VLAN 隔离、Pod 层的网络策略以及私有 SDN 子网：单一平台构筑起三重独立防线。
- **内置合规证据。** 每个网络、策略和子网都是可版本控制的 YAML 对象：安全审计人员获得的是实打实的证据，而非空口承诺。

点击 <span id="assignment.32.1" lang="nolang" no>**Check**</span> 继续。⏪

📚 更多信息
===================</span>

- [Cluster Networking](https://documentation.suse.com/cloudnative/virtualization/latest/en/networking/cluster-network.html)
