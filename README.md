# 玄机阁 · Xuanji Ge

> **点亮十二宫，翻开三张塔罗，再从 3D 签筒里摇出一支签。**

玄机阁把传统命理文化做成了一间可以亲手探索的数字展馆：星盘可以点开看，塔罗可以一张张翻，签筒里的签会随着操作摇动。这是一个从视觉设计、交互原型走到网页上线的 AI 辅助开发项目。

**[立即体验玄机阁 →](https://jingjingtu.github.io/xuanji-ge/)** · [Surge 镜像](https://xuanji-ge.surge.sh/)

无需注册。第一次来，可以先摇一支签，不用填写出生信息。

## 三个值得点开的体验

| 体验 | 可以怎么玩 |
| --- | --- |
| **[探索一张命盘](https://jingjingtu.github.io/xuanji-ge/#bazi)** | 用一组虚构生辰生成四柱，查看干支与五行分布，再切到 [紫微十二宫](https://jingjingtu.github.io/xuanji-ge/#ziwei)，点开不同宫位。 |
| **[亲手翻三张塔罗](https://jingjingtu.github.io/xuanji-ge/#tarot)** | 从牌堆中选出三张，依次揭晓牌面与解读。 |
| **[摇动 3D 签筒](https://jingjingtu.github.io/xuanji-ge/#qian)** | 看签筒摇动、竹签跃出，再翻开签文；也可以试试 [掷铜钱成卦](https://jingjingtu.github.io/xuanji-ge/#meihua)。 |

## 设计亮点

**把复杂内容拆成能点开的层次。** 首页以「立即排盘」带用户进入主要操作，十二宫通过点选展开说明。用户可以先看盘面，再读自己感兴趣的内容。

**让动效回应操作。** 黑金星盘建立整体氛围，翻牌和摇签则把「选择、等待、揭晓」做成看得见的过程。Three.js 用于 3D 签筒，GSAP 用于页面动效。

**做成一个点开就能玩的网页。** 项目用原生 HTML、CSS 和 JavaScript 实现，计算和交互在浏览器端完成，不需要后端，也不调用大模型。

<details>
<summary>实现方式、本地运行与版本说明</summary>

- 八字通过 [lunar-javascript](https://github.com/6tail/lunar-javascript) 做历法换算并计算四柱、纳音和大运，五行图展示盘面计数。
- 紫微为项目内的规则演示；塔罗、铜钱和灵签基于随机抽取或掷币，再匹配内置内容。
- 当前八字按时辰而非精确分钟输入，节气交界附近的结果需复核；时辰未知时页面以午时示例，出生城市暂不参与换算。紫微部分规则也待校验。
- 源码入口为 `index.html`、`css/style.css` 和 `js/main.js`。部分依赖和字体通过 CDN 加载。

```bash
git clone https://github.com/jingjingtu/xuanji-ge.git
cd xuanji-ge
python3 -m http.server 8080
```

浏览器打开 `http://localhost:8080/`。

</details>

如果喜欢这套交互，欢迎点一颗 **Star**。也欢迎在 [Issues](https://github.com/jingjingtu/xuanji-ge/issues) 分享体验建议；反馈排盘差异时请使用虚构样例。

> 传统文化与交互体验项目，仅供娱乐与学习参考。
