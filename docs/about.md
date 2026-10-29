# 关于本书

## 本书用途

本书主要用于作者学习和补充 CPU 架构相关知识，不建议作为教材使用。欢迎指出书中的错误，友好讨论，相互学习，共同进步。

## 署名

**著：swingingroi assisted by Claude Code**

swingingroi 在学习 CPU 架构的过程中整理本书；
Claude Code（Anthropic）在章节撰写、代码示例、交叉引用整理与 RTL 案例追踪中
提供协助，并为本 GitBook 版搭建了站点构建流程。

**公开的内容**：本仓库只公开书的 **Markdown 可读副本** 与自动生成的图。
原始 LaTeX 源（书稿文本、TikZ 绘图源码）由作者独立维护，不在此公开。

## 与《超标量处理器设计》的关系

本书以姚永斌先生所著的《超标量处理器设计》（国内处理器微架构领域的开创性
著作）作为框架起点，围绕处理器设计相关主题整理学习内容，主要方向
包括：

- **多架构视角**：同时覆盖 x86-64、AArch64、RISC-V 三大主流 ISA
- **实现案例**：深入 RTL 设计层的权衡分析与 PPA（性能-功耗-面积）量化
- **前沿覆盖**：TAGE-SC 预测器、CXL、UCIe Chiplet、处理器安全、AI 加速集成
- **设计权衡**：记录不同设计方案之间的比较与思考

向原书作者姚永斌先生致以最高敬意。

## 双许可证

| 内容 | 许可 | 说明 |
|------|------|------|
| 正文、图片 | CC BY-NC-SA 4.0 | 署名 + 非商业 + 相同方式共享 |
| 仓库内的站点配置代码（`.vitepress/`、CSS、CI） | MIT | 允许商业、闭源派生 |

详见仓库根目录的 `LICENSE` 与 `LICENSE-CODE`。

## 联系方式

- GitHub Issues：<https://github.com/Skylerroy/2030ProcessorDesign/issues>（错别字、内容建议、技术问题）
- GitHub Discussions：<https://github.com/Skylerroy/2030ProcessorDesign/discussions>（开放讨论）

## 引用

如需在论文或书籍中引用本书：

```bibtex
@book{swingingroi2030processor,
  title     = {2030处理器设计：从基础到超标量——面向未来的现代处理器微架构},
  author    = {swingingroi},
  year      = {2026},
  url       = {https://github.com/Skylerroy/2030ProcessorDesign},
  note      = {assisted by Claude Code}
}
```
