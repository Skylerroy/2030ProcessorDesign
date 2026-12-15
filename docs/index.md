---
layout: home

hero:
  name: 2030处理器设计
  text: 从基础到超标量
  tagline: 作者的 CPU 架构学习笔记
  image:
    src: /cover.svg
    alt: 2030处理器设计封面
  actions:
    - theme: brand
      text: 开始阅读
      link: /part1/ch01
    - theme: alt
      text: 关于本书
      link: /about
    - theme: alt
      text: GitHub
      link: https://github.com/Skylerroy/2030ProcessorDesign

features:
  - icon: 🧩
    title: 统一视角
    details: 用"投机 + 并行 + 工艺约束"三维框架贯穿全书，帮助读者建立处理器设计的整体直觉。
  - icon: 🏗️
    title: 实现案例
    details: 整理 Intel Golden/Lion Cove、AMD Zen 4/5、Apple M 系列、香山昆明湖等处理器的相关资料与学习心得。
  - icon: 🔬
    title: 前沿覆盖
    details: TAGE-SC 分支预测、CXL 内存扩展、UCIe Chiplet、处理器安全、AI 加速器集成等 2020 年代的关键进展。
  - icon: 🎓
    title: 设计权衡导向
    details: 记录不同方案的设计取舍，帮助作者梳理和补充对 CPU 架构的理解。
---

## 全书结构

| 篇 | 主题 | 章节 |
|----|------|------|
| 一 | 超标量处理器基础 | 1–4 |
| 二 | Cache 与存储层次 | 5–12 |
| 三 | 分支预测 | 13–17 |
| 四 | 指令集与解码 | 18–23 |
| 五 | 乱序执行引擎 | 24–39 |
| 六 | 真实世界的处理器 | 40–44 |
| 七 | 多核与存储系统 | 45–48 |
| 八 | 先进处理器发展 | 49–55 |

## 阅读说明

作者自用，仅供参考。

- **查阅特定主题**：用右上角的搜索框，本书支持全文中文搜索。
- **查看参考文献**：每章末尾引用的文献会汇总在 [参考文献](/bibliography) 页。
- **勘误反馈**：发现错别字或事实错误，欢迎到 GitHub Issues 反馈。

## 更新日志

本书采用"持续演进"的方式维护：每当有重要工业进展（新一代 CPU 发布、新的工艺节点、重要学术论文）或读者反馈的勘误达到一定数量时，会合并发布一个新版本。

| 版本 | 日期 | 主要变更 |
|------|------|----------|
| v0.2 (Phase 2) | 2026-04 | GitBook 站点上线；补齐参考文献、勘误与附录；章节粒度细化 |
| v0.1 (Phase 1) | 2026-01 | LaTeX PDF 初稿完成，八篇 55 章主体内容 |

更详细的变更明细（精确到章节改动）请见仓库的 [CHANGELOG.md](https://github.com/Skylerroy/2030ProcessorDesign/blob/main/CHANGELOG.md)；
如果发现新的错误或希望补充某一项工业动态，欢迎在 GitHub 上提 Issue。

## 许可与贡献

本书正文使用 **CC BY-NC-SA 4.0**，欢迎阅读、转载、衍生创作；不得用于
商业用途；衍生作品须以相同协议发布。本仓库里少量站点配置代码使用 **MIT**。

本仓库公开的是书的**可读副本（Markdown）**——原始 LaTeX 源由作者独立维护、
**不开源**。发现错别字或事实错误，请到 GitHub Issues 反馈，作者会在下一个版本
合并修正。

更完整的署名、引用 BibTeX、致谢详见 [关于本书](/about)。
