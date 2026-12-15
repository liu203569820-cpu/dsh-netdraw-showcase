# DSH 网拓插件 · DSH Netdraw

**同一个端口，怎么连了两台交换机？** 早班记录里的对端是 ACCESS-03，晚班读到的却是 ACCESS-04。DSH 网拓把两条记录都标红。沿着红线往上看，交班后要先查的就是 **CORE-01 的 GE0/0/3**。

[一页介绍 PDF](DSH-Netdraw.pdf) · [看两班人怎么核对同一张图](#换个会话接着查同一张图) · [申请查线演示](https://github.com/liu203569820-cpu/dsh-netdraw-showcase/issues/new?title=%E6%83%B3%E7%9C%8B%E4%B8%80%E6%AC%A1%20DSH%20%E8%B7%A8%E4%BC%9A%E8%AF%9D%E6%9F%A5%E7%BA%BF%E6%BC%94%E7%A4%BA) · [English](#english)

![DSH 项目拓扑面板实图。CORE-01 的 GE0/0/3 同时指向 ACCESS-03 和 ACCESS-04，两条冲突记录都标为红色](project-evidence.png)

## 三个端口，三种处理方式

| CORE-01 端口 | 记录中的对端 | 图上怎么读 | 下一步 |
| --- | --- | --- | --- |
| GE0/0/3 | ACCESS-03 和 ACCESS-04 | 两条红线，记录冲突 | 先核对采集时间和现场跳线 |
| GE0/0/2 | ACCESS-02 | 黄色虚线，只有单侧记录 | 补读对端的 LLDP 邻居记录 |
| GE0/0/1 | ACCESS-01 | 绿色实线，双方记录吻合 | 保留两端记录，交接时可回查 |

## 换个会话，接着查同一张图

| 早班 · 只读到核心交换机的记录 | 晚班 · 补读了接入交换机的记录 |
| :---: | :---: |
| ![早班看到的三条链路都为黄色虚线，只有核心侧记录](project-start.png) | ![晚班补读 ACCESS-01 后，中间一条变为绿色实线，链路总数仍是三条](project-check.png) |

看两张图中间的 **ACCESS-01**。晚班在同一项目的新会话里补读了它的 LLDP 邻居记录。两端端口吻合，原来的黄虚线变成绿实线。再读一次相同资料，仍是三条线，图纸也没有多出一个版本。

后来，一份新记录把左侧的 **GE0/0/3** 指向了另一台设备。这才有了页首的两条红线。交班时可以复制整图，把待查端口和两份记录一起交给下一班。

[放大早班图](project-start.png) · [放大晚班图](project-check.png) · [查看冲突图](project-evidence.png) · [看手工改接前后对比](#只改一条备线主线别动)

以上实图来自 DSH 项目面板的隔离演示，设备和端口均为合成数据。线条反映资料之间的关系，现场接线仍需人工核实。

## 把评审过的拓扑放进 Word

![DSH 新版会话面板实图。双核心双汇聚间的绿色备线 A 跨过另一条线，两端端口在下方，右上角提供 PNG 和引用此图](campus.png)

1. **核对备线。** 选中绿色的备线 A，从核心交换机 A 的 **GE1/0/3** 到汇聚交换机 B 的 **GE1/0/2**。中间的小弧桥表示两条线在这里交叉，彼此不相连。
2. **沿用正式图。** 可以点「引用此图」，也可以直接说「按刚才的内容写一份园区网络实施方案」。识别到这类请求且当前项目有可引用的图时，插件会提示 AI 用原图。明确说只要文字就跳过。
3. **交付前核图。** 保存 Word 后，插件核对正文里引用的 PNG。图纸版本或画面变化时，需要重新引用。不会从其他项目借图。

[打开这张图的完整 PNG · 3200 × 2781](campus-export.png)　导出图保留设备、文字和跨线桥，去掉了面板工具栏和绿色选中高亮。

### 四份 Word 样例，哪些能通过？

| 正文里实际放了什么 | 本次核对结果 |
| --- | --- |
| 当前正式图导出的原始 PNG | 通过 |
| 带工具栏的界面截图 | 未通过 |
| 正文缺图 | 未通过 |
| 只在页眉放了原图 | 未通过 |

这里检查的是原图是否在正文中被引用。方案内容、排版和工程结论仍由交付人员审核。以上画面来自新版插件面板的隔离演示，8 台设备、11 条链路均为合成数据。

## 只改一条备线，主线别动

| 改接前 · 两条线都接核心一 | 改接后 · 只有备线接核心二 |
| :---: | :---: |
| ![DSH 拓扑面板中，汇聚 A 的主备线都连到核心一](case.png) | ![DSH 历史修订中，绿色备线连到核心二，主线仍接核心一](demo.png) |

左图的两条上联挨在一起。右图选中了备线，沿着绿色折线就能找到新对端。两图取自 DSH 同一合成园区的两个版本，右图展示改接后的历史修订。改动仅发生在图纸上。

### 在对话里指定一条线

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

## 使用前需要准备什么？

项目共图需要配套的 DSH 桌面端工程扩展和网拓工作台。两个会话要绑定同一个项目，普通会话仍各自保留图纸。12 月 15 日的扩展更新增加了对 DeepSeek Harness `0.3.0-rc.2` 的兼容声明，保留 `0.3.0-rc.1` 和 `0.2.2-rc.5`。

要独立绘图、审图或让 AI 读图，请看 [网拓工程图工作台](https://github.com/liu203569820-cpu/netdraw-showcase)。本页仅展示真实软件界面和合成案例。

## English

**Two shifts, one diagram.** Two LLDP records point the same core port to different switches. DSH Netdraw keeps both links in red so the next engineer knows which port to check. Open another session in the same bound project, add the reverse observation and see matching links turn green. You can also reference the diagram in a Word proposal and check that the DOCX body uses the original PNG.

The screenshots show the actual DSH panel with synthetic data. Project sharing requires a compatible DSH desktop extension and Netdraw workbench. The extension now lists DeepSeek Harness `0.3.0-rc.2` alongside `0.3.0-rc.1` and `0.2.2-rc.5`. [Explore the standalone editor](https://github.com/liu203569820-cpu/netdraw-showcase).
