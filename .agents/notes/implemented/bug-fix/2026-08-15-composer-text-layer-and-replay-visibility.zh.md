# Agent Note: composer 的 textarea 成为字形权威；重放期间的隐藏只作用于尚未有摘要的会话

Status: implemented

[English](2026-08-15-composer-text-layer-and-replay-visibility.md) | 中文

## 问题

两个展示缺陷让 composer 输入框在真实环境中不可用。

第一，可见字符并非来自 textarea。composer 把所有字形画在一个装饰 backdrop 层里，而它叠放在一个自身文本为 `color: transparent` 的 textarea **下方**——光标与选区属于 textarea，可读文本属于 backdrop。这一拆分恰好在最关键处脆弱：backdrop 层一旦失效——引擎怪癖、注入的扩展 CSS 或字体回退落空——字符就会消失，而草稿本身完好无损。报告的现象：输入时只显示一个字符（草稿其余部分仍会发出，因为状态机里的草稿没有被触碰）。

第二，会话重放历史期间（`openState: 'loading'`、`composerPhase: 'blank'`）composer 会被隐藏——`settling` 阶段把座位设为 `visibility: hidden`，以免在 hero/停靠的选择确定之前，布局在居中的 hero 与停靠的输入条之间闪跳。该隐藏作用于所有「列表摘要尚未证明其空白」的会话（`summaryBlank !== true`），包括列表已经知道非空白的会话。因此一个长会话在重新加载或重连后，会在整个历史重放期间都看不到输入框——报告的现象：agent 回复之后，文本框在整个重放往返期间消失。

## 决策

textarea 现在是字形权威。`.input` 绘制自己的文本（`color` 与 `-webkit-text-fill-color` 都解析为 `--dsw-alias-label-primary`），DOM 顺序把 textarea 放在滚动容器内**最前**（textarea → backdrop → mirror），其上方的 backdrop 文本透明，只画 textarea 画不了的东西：chip 单元、高亮区间与提示影子文本。装饰偏移仍然骑在同一张折行网格上，因为三层共享字体、内边距与折行度量。原生文本控件不会因为装饰层失效而丢失字符；placeholder 与 disabled 填充通过 `-webkit-text-fill-color` 重复声明，保持各自的 caption/tertiary 颜色。

settling 隐藏现在只在结果确实不可知时触发：`summaryBlank === undefined`（列表还没有该会话的行，或列表仍在加载）。摘要已证明非空白的会话只会落在停靠形态，隐藏它只会让整个历史重放期间都没有输入框可用——这与既有的「摘要证明空白 → hero」豁免是同一套推理，只是镜像到停靠这一侧。

## 备选方案

**保留 backdrop 作为字形层，并在其上方强制显示 textarea 文本。** 之前的现场尝试：隐藏 backdrop（`display: none`）并绘制 textarea 的文本。被否决：隐藏 backdrop 会删掉 chip 单元、高亮区间与提示影子文本——这两层存在的全部理由——而且可见层依然同样脆弱。翻转方案保留单一滚动容器的耦合（[composer 的两层文本共用同一个滚动容器](2026-07-31-composer-text-layers-share-one-scrollport.md)），只是把可见字形移到 textarea。

**把可读文本放进单一普通层（例如 `contentEditable` div）。** 这会在根上消除两层问题，但等于用一个可编辑 div 替换原生文本控件，必须重新实现光标、选区、输入法、撤销、粘贴与拼写检查语义。翻转方案保留 textarea 与原生语义。

**对所有非空白会话保留重放隐藏（`summaryBlank !== true`）。** 即现状。被否决：摘要已经决定了停靠这一结果；长会话整个重放期间没有输入框可用才是更大的缺陷，而它所防止的 hero↔停靠闪跳对一个已知会停靠的会话根本不会发生。

**完全去掉 settling 隐藏。** 被否决：对列表尚未给出摘要的会话，重放期间 hero/停靠的选择确实不可知，居中的 hero 跳到停靠输入条正是该隐藏要防止的闪跳。

## 后果

- 用户读到的字形是 textarea 自己的文本；装饰颜色（claim token 警示色、文本引用蓝、提示 caption、chip 标签）画在 textarea 字形之上，仍然正常渲染，因为 backdrop 在绘制顺序上先于 textarea。
- 选区高亮现在位于 backdrop 字形像素之下（色调显示在字形周围），而不是盖在字形上——这是标准 textarea 外观，不是回归。
- 摘要证明非空白的会话在重放全程显示停靠的、可用的 composer。剩余的闪跳风险是摘要过期（列表说非空白而会话实际空白）——这与摘要证明空白豁免已经接受的风险相同。
- 本次改动同时覆盖 CSS 与 DOM 顺序，因此 HMR 热替换会用新分层重新渲染 composer；页面刷新总是拿到新 rev。

## 测试

`input-bar.client.spec.tsx` 在既有的单滚动容器覆盖之外，断言滚动容器内各层的顺序（textarea 在前、backdrop 次之、mirror 最后），从而用单元用例钉住「textarea 是字形权威」这一绘制顺序不变量。`skeleton.client.spec.tsx` 覆盖重放可见性矩阵：摘要证明非空白的会话在 `loading` 中保持 `active` 相位且文本框可见；列表没有该会话的行时仍保守地进入 settling；摘要证明空白的豁免仍直接进入 hero。

浏览器验证（针对线上 GUI 的无头 Chrome）端到端确认了两个行为：输入时整份草稿由 textarea 自己的字形绘制、装饰层叠于其上；重新加载一个非运行的有内容会话直接进入 `active` 且 composer 可见——没有 settling 隐藏，也没有 hero 闪跳。
