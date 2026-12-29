# dl-level-design · 跳舞的线关卡设计

一个面向 AI 助手的中文 Skill，用音乐、MV 或采音谱面设计和评审《跳舞的线》风格的三维节奏关卡。

它把转向节奏、地形和镜头放在一起设计，逐段生成概念图，校准玩家线宽，检查隐藏未来轨迹后能否读路。进入制作阶段后，可按段拆分模型、编排动画，并用[六维评审模板](assets/review-report.md)记录问题和修正结果。

## 安装

无需登录 GitHub。选择助手支持的用户级或项目级 Skills 目录。若该目录已有同名定制版，请保留原目录，另选安装位置。

**使用 Git**　进入选定的 Skills 目录，执行以下命令。

```sh
git clone https://github.com/Hatcat-debug/dl-level-design.git
```

**下载 ZIP**　[下载 main 分支的 ZIP 压缩包](https://github.com/Hatcat-debug/dl-level-design/archive/refs/heads/main.zip)，解压后将 `dl-level-design-main` 文件夹改名为 `dl-level-design`，移入选定的 Skills 目录。

安装完成后，确保 [SKILL.md](SKILL.md)、`references/` 和 `assets/` 直接位于 `dl-level-design` 目录下。

按助手的方式刷新技能列表或新开会话，显式调用 `dl-level-design`。若助手支持读取本地文件但不会自动发现 Skill，可直接让它读取 `SKILL.md`，并按任务打开相对路径下的参考文档。

## 使用示例

> 使用 dl-level-design 分析这段音乐的前 30 秒。让玩家从沙洲之间穿过，高潮时踏上悬桥。先给我分段方案和概念图，检查下一次转向是否清楚，暂不建模。

## 概念图工具

纯分析和评审可使用已有素材。需要生成概念图时，助手会先检查当前环境，缺少合适工具时再询问你的选择。

- **本地生图**　可从 [Kano 启动器与 ComfyUI 一键安装视频](https://www.bilibili.com/video/BV1TwS4zhEkp) 入手，再按 [ComfyUI 的 Krea 2 教程](https://docs.comfy.org/tutorials/image/krea/krea-2) 配置模型和工作流。也可参考 [Krea 2 官方部署说明](https://github.com/krea-ai/krea-2)。
- **云端生图**　可选择你认可的服务，按需提供参考素材或导回生成结果。

只有进入三维制作时才需要相应的建模与引擎工具。
