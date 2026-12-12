# DSH 网拓插件 · DSH Netdraw

**“把备线改接到核心二，主线别动。”** 在 DSH 拓扑面板里选中一条线，把它带入对话。即使两条线连着同一对设备，也能指明这次要改哪一条。

[查看一页介绍 PDF](DSH-Netdraw.pdf) · [交流查线需求](https://github.com/liu203569820-cpu/dsh-netdraw-showcase/issues/new?title=%E6%83%B3%E7%9C%8B%E4%B8%80%E6%AC%A1%E5%A4%87%E7%BA%BF%E6%A0%B8%E5%AF%B9%E6%BC%94%E7%A4%BA) · [English](#english)

| 改接前 · 两条线都接核心一 | 改接后 · 只有备线接核心二 |
| :---: | :---: |
| ![DSH 拓扑面板中，汇聚 A 的主备线都连到核心一](case.png) | ![DSH 历史修订中，绿色备线连到核心二，主线仍接核心一](demo.png) |

左图的两条上联挨在一起。右图选中了备线，沿着绿色折线就能找到新对端。两图取自 DSH 同一合成园区的两个版本，右图展示改接后的历史修订。改动仅发生在图纸上。

## 在对话里指定一条线

![DSH 演示对话截图。用户引用了选中的备线，要求保留汇聚侧和记录，回复确认主线未动](conversation.png)

对话开头的蓝色引用来自「带入对话」。工程师选好了线，只需说清哪一端要换、哪些信息要保留。再打开改接后的修订，点选绿色备线，核对两端。

![DSH 备线详情截图，显示汇聚 A 和核心二的 GE1/0/2、链路标识、带入对话和核对所选按钮，以及演示记录](ports.png)

**汇聚 A GE1/0/2 ↔ 核心二 GE1/0/2**。这条备线沿用了原来的链路 ID，所以名称中仍有 `CORE1`。看实际对端要读端口栏，不能只看旧名字。

## 交班后，接线表和邻居记录对不上怎么办？

另一个合成案例里，接班工程师在新会话中查询已发布的备线，找到两份不同的记录。

| 汇聚 A 的同一个端口 | 记录里的对端 | 可回查的出处 |
| --- | --- | --- |
| GE1/0/2 | 核心一 GE1/0/2 | Excel 接线表「园区」第 14 行 |
| GE1/0/2 | 核心二 GE1/0/2 | LLDP 邻居记录第 2–5 行 |

LLDP 采集时间未知。插件保留两份出处和冲突提示，交给现场人员核对跳线和采集时间。新会话查到的是审核发布时保存的版本，后续草稿修改不会覆盖它。

## 哪种记录最容易对不上？

[在 Issues 里描述一个查线难题](https://github.com/liu203569820-cpu/dsh-netdraw-showcase/issues/new?title=%E6%88%91%E7%9A%84%E6%9F%A5%E7%BA%BF%E5%9C%BA%E6%99%AF)，例如「主备两条线接同一对交换机，如何分别交接？」公开留言请用虚构设备名，省略客户、地址、配置和原始表格。

插件需配合兼容的 DSH 环境和网拓工作台使用，草稿面板另行接入。要独立绘图、审图或让 AI 读图，请看 [网拓工程图工作台](https://github.com/liu203569820-cpu/netdraw-showcase)。本页仅展示真实软件界面和合成案例。

## English

**DSH Netdraw brings topology into DSH conversations.** Select one of two parallel links, ask AI to change its peer on the diagram and verify the endpoints in the revision history. Compare Excel cabling records with LLDP neighbors and look up published evidence in a new session. These DSH screenshots use synthetic data. A compatible DSH host and Netdraw workbench are required. This showcase contains no installer or application source.
