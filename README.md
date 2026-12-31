[![EasyAI · 把踩过的坑，写成好用的工具。](assets/workbench.png)](https://easypaper.top/)

## 嘉立创 EDA · 个人画板 Skill

[![播放 7 分 42 秒参赛视频。AI 选了 B，我为什么改选 A？图中插头与支架在模拟拔出途中重叠 1 毫米。](assets/film.png)](https://easyaigo.github.io/pcb-style-transfer/film/)

**[完整演示](https://easyaigo.github.io/pcb-style-transfer/film/)** · **[项目源码](https://github.com/easyaigo/pcb-style-transfer)** · [十轮实录](https://easyaigo.github.io/pcb-style-transfer/rounds/) · [19 例](https://easyaigo.github.io/pcb-style-transfer/film/cases.html)

我让 AI 按我的 6 条画板偏好选方案，B 得了满分。可在模拟拔插时，插头却卡在了半路。把整段行程也算进去，AI 就改选了 A。

**[拖动插头，把支架抬高 2 毫米试试 →](https://easyaigo.github.io/pcb-style-transfer/film/#decision)**

在[原速录像](https://easyaigo.github.io/pcb-style-transfer/film/#t=116.667)里，我用嘉立创 EDA CLI 从原理图开始，完成布局、布线、铺铜和复查。想看细节，可以从这三处开始。

- [01:26　对比两版布线](https://easyaigo.github.io/pcb-style-transfer/film/#t=86.583)　电容到晶体的走线短了 1.016 毫米，为什么总线长没变？
- [02:27　故意接错一根线](https://easyaigo.github.io/pcb-style-transfer/film/#t=147.333)　看 DRC 怎样报错，助手又怎样撤销、重铺和复查。
- [03:38　复盘编码器模拟器 RevC](https://easyaigo.github.io/pcb-style-transfer/film/#t=218.417)　从电源、接口到六路独立浮地，拆开看 8 个画板判断。

<!-- easyai:projects:start -->

<!-- easyai:projects:end -->

---

[易AI 入门课](https://easypaper.top/work/install/) · [全部仓库](https://github.com/easyaigo?tab=repositories) · [easypaper.top](https://easypaper.top/)
