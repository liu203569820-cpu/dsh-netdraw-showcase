# DSH 网拓插件 · DSH Netdraw

**交班后，换个会话也能查到一条线的来历。** 在 DSH 项目中建图，按端口核对 Excel 接线表和 LLDP 邻居记录。审核并发布后，新会话可以查到当时保存的接线和出处。

[查看一页介绍 PDF](DSH-Netdraw.pdf) · [交流查线需求](https://github.com/liu203569820-cpu/dsh-netdraw-showcase/issues/new?title=%E6%83%B3%E7%9C%8B%E4%B8%80%E6%AC%A1%E5%A4%87%E7%BA%BF%E6%A0%B8%E5%AF%B9%E6%BC%94%E7%A4%BA) · [English](#english)

![汇聚 A 的 GE1/0/2 在设计接线表中指向核心一，邻居记录中指向核心二，现场对端待核](case.png)

## 接班第一问，汇聚 A 的备线接到哪？

在这个合成园区里，交付人员把拓扑和来源发布到工作区。接班工程师新开会话，只问了这一句。没有附表格，也没有先选中图上的线。

| 汇聚 A 的同一个端口 | 记录里的对端 | 交接时可以回查的位置 |
| --- | --- | --- |
| GE1/0/2 | 核心一 GE1/0/2 | 设计接线表「园区」第 14 行 |
| GE1/0/2 | 核心二 GE1/0/2 | LLDP 邻居记录第 2–5 行 |

**两份记录有冲突。** LLDP 采集时间未知，无法断定哪份资料更新。插件在这次查询中保留了两个对端和两处引用，下一班可以直接核对跳线和采集时间。

## 一条备线，从读表到交接

1. **先整理线索。** 可选的草稿面板把同版 Excel 分段读到的接线放回同一份草稿。仅有单侧记录时，保留待核状态。
2. **再核对图纸。** 在会话面板点选一条链路，核对端口和来源。即使主备线连着同一对设备，也能各自记录待办。
3. **最后交班。** 审核后发布到指定工作区。换会话后查到的是发布时保存的版本，修改草稿不会改写已发布记录。

<img src="demo.png" width="380" alt="另一个合成双上联示例，选中备用上联后，面板显示两端端口和待核事项">

*在另一张合成双上联图中，工程师选中备用上联，留下了核对链路两端计数的待办。*

## 哪种记录最容易对不上？

[在 Issues 里描述一个查线难题](https://github.com/liu203569820-cpu/dsh-netdraw-showcase/issues/new?title=%E6%88%91%E7%9A%84%E6%9F%A5%E7%BA%BF%E5%9C%BA%E6%99%AF)，例如「主备两条线接同一对交换机，如何分别交接？」公开留言请用虚构设备名，省略客户、地址、配置和原始表格。

插件需配合兼容的 DSH 环境和网拓工作台使用，草稿面板另行接入。只想绘图、审图或让 AI 读图，请看 [独立的网拓工程图](https://github.com/liu203569820-cpu/netdraw-showcase)。本页仅展示产品和合成示例。

## English

**DSH Netdraw brings network topology and evidence into DSH project conversations.** Compare Excel cabling records with LLDP neighbors, flag conflicting peers and look up a published link from a new session. The examples use synthetic data. The plugin requires a compatible DSH host and Netdraw workbench. This showcase contains no installer or application source.
