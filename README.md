# 玄机阁 · Xuanji Ge

> 从一张四柱盘、十二宫星盘，到一支从 3D 签筒里抽出的灵签。玄机阁把传统命理文化做成一个可动手体验的网页。

**[打开在线 Demo](https://jingjingtu.github.io/xuanji-ge/)** · [Surge 镜像](https://xuanji-ge.surge.sh/)

无需注册。可以先用一组虚构出生信息体验排盘，也可以直接去摇签。项目由 AI 辅助开发，核心计算在浏览器中完成，不调用大模型。

## 从哪里开始

1. **[排一张八字盘](https://jingjingtu.github.io/xuanji-ge/#bazi)**：填写出生日期和时辰，查看四柱、五行分布与大运。
2. **[点开十二宫](https://jingjingtu.github.io/xuanji-ge/#ziwei)**：在紫微盘里点击宫位，查看宫位与星曜说明。
3. **[摇一支灵签](https://jingjingtu.github.io/xuanji-ge/#qian)**：点击 3D 签筒看抽签过程；也可以体验 [塔罗翻牌](https://jingjingtu.github.io/xuanji-ge/#tarot) 和 [铜钱起卦](https://jingjingtu.github.io/xuanji-ge/#meihua)。

## 哪些结果是算出来的？

| 模块 | 当前实现 |
| --- | --- |
| 八字 | 用 [lunar-javascript](https://github.com/6tail/lunar-javascript) 做历法换算，计算四柱、纳音与大运。五行图是按盘面计数，不代表完整的旺衰判断。 |
| 紫微斗数 | 先换算农历，再按项目内的规则排列宫位与星曜；目前是演示实现，安星和身宫等规则待校验。 |
| 塔罗、铜钱起卦、灵签 | 在浏览器内随机抽取或掷币，再按内置牌义、卦象规则或签文展示解读。 |

## 项目怎么做的

这是一个原生 HTML / CSS / JavaScript 单页站点，不需要后端、数据库或构建步骤。`index.html` 组织页面，`css/style.css` 管理样式，`js/main.js` 负责计算和交互。GSAP 驱动页面动效，Three.js 用于 3D 签筒。当前版本的部分依赖与字体从 CDN 加载。

```bash
git clone https://github.com/jingjingtu/xuanji-ge.git
cd xuanji-ge
python3 -m http.server 8080
```

浏览器打开 `http://localhost:8080/`。

## 下一步：让人看懂一张盘为什么这么排

当前版本以时辰为输入，节气交界附近可能算偏；出生城市暂未参与换算，时辰未知时会以午时示例。下一步优先验证**分钟级输入、换日边界和时辰未知**，再把「原始输入 → 历法换算 → 四柱结果」做成可展开的说明，并提供可复现的示例。这些是计划，不是当前已实现的功能。

如果对排盘交互或规则解释感兴趣，欢迎 Star；发现差异也欢迎到 [Issues](https://github.com/jingjingtu/xuanji-ge/issues) 留下所用规则和可复现的虚构样例，请勿贴真实生辰。

> 本站用于传统文化与交互体验，不提供预测或决策依据。
