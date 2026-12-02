# 圆头手账小人

一个画圆头、小身、线条四肢的 Codex 技能。给它一句生活片段，就能画单幅插画、表情练习或连续分镜。默认先交付同一构图的 **A 手绘线条** 和 **B 平滑线条**，看过两张图再决定用哪种笔触继续。

## 安装和使用

把本仓库克隆到个人 Codex 技能目录。macOS 和 Linux 默认路径的安装命令如下。

```sh
git clone https://github.com/eonpaper123/roundhead-journal-doodle.git ~/.codex/skills/roundhead-journal-doodle
```

Windows 可将仓库克隆到个人 Codex 技能目录下同名文件夹。已自定义 `CODEX_HOME` 时，使用它下面的 `skills/roundhead-journal-doodle`。开启新对话后输入：

> 用 $roundhead-journal-doodle 画同一个人等公交的三格手账：起初很期待，看着公交开过时有点尴尬，最后拔腿追车。

看到两张图后，可以回复「选 A，把最后一格的步子画大一点」。也可以在一开始就指定「只出平滑线条版」。生成图像需要当前 Codex 会话提供图像生成能力。

## 从草图到成图

这组生成示例画的是「边走边闻刚出炉的面包」。从初稿到修订稿，除了调整笔触，还把弯钩手改成了托住纸袋的圆手。日常使用技能做 A/B 选择时，两稿固定手形、动作和构图，方便比较笔触。

| 初稿 | 修订稿 |
| --- | --- |
| ![干笔线条的小人抬脚闻面包](references/bread-walk-study.png) | ![圆圈手托着纸袋，面包靠近脸](references/bread-walk.png) |

作画步骤见 [SKILL.md](SKILL.md)，分镜、表情和动作的具体练习见[绘画笔记](references/drawing-notes.md)。绘画练习受到 dudu噜 的手账简笔画教程启发。

本项目采用 [MIT 许可证](LICENSE)。
