[![EasyAI · 把踩过的坑，写成好用的工具。](assets/workbench.png)](https://easypaper.top/)

## 嘉立创画板 · 打样前复查

**两版都没飞线，为什么我还要退回一版？** 在这组模拟方案中，插头装得进去，拔到一半却会撞支架。

这个 Skill 把旧板的返工经验写成检查规则，让 AI 在嘉立创 EDA 样板上按习惯布局、布线和分地铺铜。换成自己的板，你可以提供候选方案和结构尺寸，让它指出**哪里会卡、差多少、要补测什么**。

[![播放 7 分 42 秒参赛视频。AI 选了 B，我为什么改选 A？图中插头与支架在模拟拔出途中重叠 1 毫米。](assets/film.png)](https://easyaigo.github.io/pcb-style-transfer/film/)

**[完整演示](https://easyaigo.github.io/pcb-style-transfer/film/)** · **[项目源码](https://github.com/easyaigo/pcb-style-transfer)** · [十轮实录](https://easyaigo.github.io/pcb-style-transfer/rounds/) · [19 例](https://easyaigo.github.io/pcb-style-transfer/film/cases.html)

**[自己试一次，改个尺寸看选板结果 →](https://easyaigo.github.io/pcb-style-transfer/film/#decision)**

在模拟案例里，把 B 的支架底面设到 4.49 毫米，矩形包络之间已有缝隙，余量仍差 0.01 毫米。调到 4.50 毫米，才达到本例要求。想看两版都缺高度时如何处理，可以在仓库运行 `python3 -B scripts/try_board.py --both-unknown`。

[从原理图开始看画板实录](https://easyaigo.github.io/pcb-style-transfer/film/#t=116.667)，或直接看三个复查片段。

- [01:26　对比两版布线](https://easyaigo.github.io/pcb-style-transfer/film/#t=86.583)　电容到晶体的走线短了 1.016 毫米，为什么总线长没变？
- [02:27　故意接错一根线](https://easyaigo.github.io/pcb-style-transfer/film/#t=147.333)　看 DRC 怎样报错，助手又怎样撤销、重铺和复查。
- [03:38　复盘编码器模拟器 RevC](https://easyaigo.github.io/pcb-style-transfer/film/#t=218.417)　从电源、接口到六路独立浮地，拆开看 8 个画板判断。

<!-- easyai:projects:start -->

<!-- easyai:projects:end -->

---

[易AI 入门课](https://easypaper.top/work/install/) · [全部仓库](https://github.com/easyaigo?tab=repositories) · [easypaper.top](https://easypaper.top/)
