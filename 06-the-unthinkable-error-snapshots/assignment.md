---
slug: the-unthinkable-error-snapshots
id: nkrkc4vyyywt
type: challenge
title: '<span id="assignment.116" lang="zh" hist="vertrex-bank">⏪ 第六章：难以想象的错误</span>'
teaser: <span id="assignment.117" lang="zh" hist="vertrex-bank">鼠标一滑，刚刚删除了价值 1 亿美元的结算记录。利用虚拟机快照回溯时光，在安全的预发布克隆环境中验证恢复，再通过定期的集群外备份实现持久保护。</span>
tabs:
- id: lygpkmkmyndn
  title: SUSE Virtualization UI
  type: service
  hostname: kvm-host
  path: /
  port: 8443
  protocol: https
- id: gofsbdvdnoyj
  title: Cluster Terminal
  type: terminal
  hostname: kvm-host
- id: 4accqnqjfweo
  title: Rancher Prime UI
  type: service
  hostname: kvm-host
  port: 30002
  protocol: https
difficulty: intermediate
timelimit: 3600
enhanced_loading: null
---
<span id="assignment.118" lang="zh" hist="vertrex-bank">⏪ 第6章：<span id="assignment.118.1" lang="zh" no>难以想象的错误</span>
===================================</span>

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

<img class="logos" alt="Welcome!" src="../assets/06-chapter-img.png"/>

<div id="601" class="story">

<span id="assignment.119" lang="zh" hist="vertrex-bank">第二天清晨，初级数据库管理员办公桌前传来的一阵压抑的抽泣声，骤然打破了夜班后那疲惫的沉寂。

你和莎拉立刻快步走上前去。那名初级管理员正满脸惊恐地死死盯着屏幕，悬在键盘上的双手止不住地颤抖。刚才在尝试清理核心交易账本服务器上的陈旧临时文件时，他的光标滑了一下，不慎在错误的目录下执行了递归删除命令。

一笔就在几分钟前才刚完成的、金额高达一亿美元的企业交易结算记录，已被彻底从磁盘上抹去。

“我把它给毁了，”管理员颤抖着低语道，“磁带备份要到午夜才会运行。数据彻底没了。”

莎拉闭上双眼，揉了揉太阳穴，准备迎接这件事对银行股价和声誉带来的毁灭性打击。然而，你稳稳地将一只手搭在管理员的肩膀上。

“数据并没有丢，”你平静地说道，“我们的新存储架构依赖于分布式块级快照。就在早班开始前，我刚做了一次基准状态捕获。”

你走到他的终端前。是时候让时光倒流了。但你必须万分小心：**在覆盖生产环境之前，你需要在安全的沙箱中验证恢复的数据**。</span>

</div>

<span id="assignment.120" lang="zh" no>## 🎯 你的任务目标

1. 模拟记录的创建与销毁
2. 从快照克隆暂存环境
3. 验证暂存沙箱中的数据
4. 恢复生产系统
5. 连接 <span id="assignment.120.1" lang="nolang" hist="vertrex-bank">bank's off-cluster backup vault</span>
6. 设置定时备份



🔐 登录凭据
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



<span id="assignment.121" lang="zh" no>💥 任务 1：模拟记录的创建与销毁
==============================================================




你将亲自重现今天早上的事件，从而确切理解快照所保护的内容。

在</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.122" lang="zh" no>，登录虚拟机（虚拟机启动可能需要几分钟）：

```bash,wrap,run
while [[ "${IPA}" ==  "" ]]; do IPA=`kubectl --kubeconfig .rodeo/harvester-kubeconfig get vmi core-services -n prod -o jsonpath='{.status.interfaces[0].ipAddress}'|grep -v ':'`; sleep 5; echo -n '.'; done ; while [[ "$?" != "0" ]] ; do ssh -T -o StrictHostKeyChecking=accept-new sles@${IPA} 2>/dev/null ; sleep 5; done ; ssh -o StrictHostKeyChecking=accept-new sles@${IPA}

```

准确输入以下内容，将高度敏感的交易记录生成到磁盘：

```bash,wrap,run
echo "CLIENT: BRUCE WAYNE | AMOUNT: 100,000,000 | STATUS: CLEARED" > /home/sles/ledger.txt
```

**现在捕获基线。**切换到</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.123" lang="zh" no>1. 导航至 <span id="assignment.40.2" lang="nolang" no>**Virtual Machines**</span>，然后找到以下虚拟机并点击其旁边的  按钮：</span>

<div class="cred">

```txt
core-services
```

</div>
<span id="assignment.124" lang="zh" no>2. 点击 <span id="assignment.124.1" lang="nolang" no>**Take Virtual Machine Snapshot**</span>
3. 将其命名为：</span>

<div class="cred">

```txt
pre-disaster-backup
```

</div>

<span id="assignment.125" lang="zh" no>4. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>

5. 导航至 <span id="assignment.125.1" lang="nolang" no>**Backup and Snapshots**</span>，然后点击 <span id="assignment.125.2" lang="nolang" no>**Virtual Machine Snapshots**</span> 并等待我们刚刚创建的那一项状态变为 <span id="assignment.125.3" lang="nolang" no>**Ready**</span>：回滚点已设置


返回到</span> [button label="Cluster Terminal" variant="success"](tab-1) <span id="assignment.126" lang="zh" no>并模拟初级管理员犯下的严重错误：

```bash,run
rm -f /home/sles/ledger.txt
```

一亿美元，就这样从磁盘上消失了。退出虚拟机控制台：

```bash,run
exit
```


🧪 任务 2：从快照克隆暂存环境
========================================================


  


与其立即恢复生产环境，你将先构建一个**克隆**来验证数据，始终建议采用非破坏性恢复方式。

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.127" lang="zh" no>.

1. 导航至 <span id="assignment.125.1" lang="nolang" no>**Backup and Snapshots**</span>，然后点击 <span id="assignment.125.2" lang="nolang" no>**Virtual Machine Snapshots**</span>

2. 点击 <span id="assignment.127.1" lang="nolang" no>**pre-disaster-backup**</span> 快照：

3. 点击其旁边的  并选择 <span id="assignment.127.2" lang="nolang" no>**Restore New**</span>

4. 为新虚拟机命名：</span>


<div class="cred">

```txt
core-services-staging-verify
```

</div>


<span id="assignment.128" lang="zh" no>5. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>


> [!Note]
> 在本实验的硬件上，恢复需要几分钟。请等到 **Virtual Machines** 中的 **core-services-staging-verify** 显示为 **Running** 后，再开始任务 3：虚拟机仍在恢复时，无法更改备份目标。



🏦 任务 3：连接集群外备份库
======================================================


  


快照今天上午挽救了我们，但快照与工作负载位于**同一个集群**上。它们可以防止误操作，但无法防范物理损坏或网络攻击。为了实现真正的灾难恢复，我们运行着一个集群外的**备份库**：即独立存储系统上的 NFS 共享。现在是时候将其接入了。

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.129" lang="zh" no>：

1. 前往 <span id="assignment.129.1" lang="nolang" no>**Advanced > Settings**</span> 并找到：</span>

<div class="cred">

```txt
backup-target
```

</div>
<span id="assignment.130" lang="zh" no>2. 点击其所在行上的 并选择 <span id="assignment.130.1" lang="nolang" no>**Edit Setting**</span>，添加以下内容：

- <span id="assignment.110.2" lang="nolang" no>**Type**</span>：<span id="assignment.130.2" lang="nolang" no><b class="highlightcopy">NFS</b></span>
- <span id="assignment.130.3" lang="nolang" no>**Endpoint**</span>：</span>

<div class="cred">

```txt
192.168.122.1:/srv/backups/
```

</div>

<span id="assignment.131" lang="zh" no>3. 点击 <span id="assignment.114.7" lang="nolang" no>**Save**</span>

集群现在可以将完整的虚拟机备份传输出集群，这相当于现代版的午夜磁带备份，只是去掉了“午夜”。**S3** 存储桶同样可以作为端点使用；在生产部署中，它通常会指向物理上隔离的设施。


⏰ 任务 4：设置定时备份
====================================</span>

<div id="602" class="story">
<span id="assignment.132" lang="zh" hist="vertrex-bank">临时快照能解一时之急，策略方保银行日日平安。</span>
</div>

<span id="assignment.133" lang="zh" no>将 core-services 本身纳入自动备份计划，这样就再也不需要有人记着手动执行此操作了。


在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.134" lang="zh" no>:

1. 前往 <span id="assignment.134.1" lang="nolang" no>**Backup & Snapshot > Virtual Machine Schedules**</span> 并点击 <span id="assignment.134.2" lang="nolang" no>**Create schedule**</span>
2. 设置以下详情：

  - <span id="assignment.39.3" lang="nolang" no>**Namespace**</span>: <span id="assignment.55.2" lang="nolang" no><b class="highlightcopy">prod</b></span>
  - <span id="assignment.134.3" lang="nolang" no>**Virtual Machine Name**</span>: <span id="assignment.134.4" lang="nolang" no><b class="highlightcopy">core-services</b></span>
  - <span id="assignment.134.5" lang="nolang" no>**Basics**</span>:
    - <span id="assignment.134.6" lang="nolang" no>**Retain:**</span> 5
    - <span id="assignment.134.7" lang="nolang" no>**Max Failure:**</span> 2
    - <span id="assignment.134.8" lang="nolang" no>**Cron Schedule:**</span>（在第 00 分钟，每 5 小时）</span>

<div class="cred">

```txt
0 */5 * * *
```

</div>


<span id="assignment.135" lang="zh" no>3. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>

从现在起，平台将每五小时将虚拟机备份到 NFS 保管库，保留最近的五个副本，并在连续两次运行失败时暂停计划。一次设置，永久保护。



🔍 任务 5：验证暂存沙箱中的数据
=================================================


  


既然 core-services-staging-verify 已启动并运行，让我们验证该文件是否存在。

由于该虚拟机没有网络，这次我们将使用图形控制台。

在</span> [button label="SUSE Virtualization UI" variant="success"](tab-0) <span id="assignment.136" lang="zh" no>:

1. 前往 <span id="assignment.40.2" lang="nolang" no>**Virtual Machines**</span>
2. 点击 <span id="assignment.61.1" lang="nolang" no>**Console**</span> 下拉菜单并选择 <span id="assignment.136.1" lang="nolang" no>**Open in WebVNC**</span>，将弹出一个带有终端的新窗口，您可以根据需要调整其大小。
3. 使用以下凭据登录：
   - <span id="assignment.136.2" lang="nolang" no>**username**</span>: 'sles'
   - <span id="assignment.136.3" lang="nolang" no>**password**</span>: '1234'

4. 进入后运行以下命令：</span>


<div class="cred">

```txt
cat /home/sles/ledger.txt
```

</div>

<span id="assignment.137" lang="zh" no>5. 它应该返回：

**CLIENT: BRUCE WAYNE | AMOUNT: 100,000,000 | STATUS: CLEARED**


文本打印无误。<span id="assignment.137.1" lang="zh" hist="vertrex-bank">**数据是安全的。**</span>


现在让我们删除不再需要的克隆。

1. 关闭控制台窗口。
2. 点击 **core-services-staging-verify** 行中的 ，并选择 <span id="assignment.137.2" lang="nolang" no>**Delete**</span>，然后再次选择 <span id="assignment.137.2" lang="nolang" no>**Delete**</span>。



♻️ 任务 6：恢复生产系统
=========================================


  


现在您已经验证了快照的完整性，请继续恢复生产系统：

1. 前往 **<span id="assignment.6.2" lang="nolang" no>Virtual Machines</span>**
2. 点击 **core-services** 行中的 ，并选择 <span id="assignment.137.3" lang="nolang" no>**Stop**</span>，然后再次选择 <span id="assignment.74.2" lang="nolang" no>**Apply**</span>。
3. 完全停止后，导航至 <span id="assignment.125.1" lang="nolang" no>**Backup and Snapshots**</span>，然后点击 <span id="assignment.125.2" lang="nolang" no>**Virtual Machine Snapshots**</span>

4. 点击 **pre-disaster-backup** 快照：

5. 点击其旁边的 ，并选择 <span id="assignment.137.4" lang="nolang" no>**Replace Existing**</span>

6. 点击 <span id="assignment.19.3" lang="nolang" no>**Create**</span>

虚拟机将自行重新开机，因为这是运行策略所定义的。

（可选）重新通过 SSH 连接并最后一次 `cat` 该文件，然后退出虚拟机。<span id="assignment.137.5" lang="zh" hist="vertrex-bank">纪录回到了属于它的地方。</span>


🏋️ 附加演练：探究安全网背后的运行机制（可选）
======================================================================

- **致对命令行充满好奇的用户：**每个虚拟机快照都是基于卷级快照构建的，并且它们中的每一个都是 API 对象，您新建的备份计划也是如此：

```bash,wrap,run
kubectl --kubeconfig .rodeo/harvester-kubeconfig get VirtualMachineBackup -A; kubectl --kubeconfig .rodeo/harvester-kubeconfig get volumesnapshots -A; kubectl --kubeconfig .rodeo/harvester-kubeconfig get schedulevmbackups -A
```

> [!NOTE]
> 运行这些命令之前，请确保已退出虚拟机。


💼 为什么这很重要？
==============================================

- **人为失误不再具有灾难性。** 恢复过程从“等待午夜磁带并祈祷”变成了 5 分钟的自助回滚。
- **覆盖前先验证。** 恢复到克隆意味着您绝不会用未经检验的备份在生产环境中冒险，这种模式能让审计员和初级管理员都睡个好觉。
- **保护现已成为策略，而非个人英雄主义。** 集群外的 NFS 备份库和每 5 小时一次的备份计划，意味着从现在起安全网将自动运转。

点击 <span id="assignment.32.1" lang="nolang" no>**Check**</span> 继续。🤠

📚 更多信息
===================</span>

- [Virtual Machine Backup and Restore](https://documentation.suse.com/cloudnative/virtualization/latest/en/virtual-machines/backup-restore.html)
