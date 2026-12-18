# Qingming Studio · 汴河片场

**让画中人，讲自己的故事。**　《清明上河图 · 第三声》v0.6

[下载完整复现工程](https://github.com/InfronAI/Qingming-Studio/archive/refs/heads/main.zip)　·　[观看 17 秒样片](Qingming-0.6-Skills/watch/first-call.mp4)　·　[中文操作指南](Qingming-0.6-Skills/README.md)　·　[九场分镜](Qingming-0.6-Skills/watch/story.jpg)

![《清明上河图 · 第三声》两声鼓，一声哨](media/Third-Note-Cover.jpg)

阿梨头一回进城卖鼓，只敢对着哥哥吆喝。兄妹俩在柳树下约好，万一走散了，妹妹敲两下鼓，哥哥吹一声口哨。等到虹桥边人声鼎沸，阿梨听见的第三声，真是哥哥吗？

这套工程把一段原创动画拆成三个可以单独练习的部分。你可以从五句对白开始，也可以直接在 Blender 里打开自己生成的三维场景。人物关系与对白为原创虚构，普通话由 AI 合成。

## 先看一声鼓怎么落下

下载并解压仓库，双击 `Qingming-0.6-Skills/index.html`。在离线练习页上点“第一声”，逐帧看鼓槌落下和弹起。再跳到第 225 帧，看阿川准备吹哨的口型。无需安装软件即可用浏览器查看练习页。

| Skill | 动手做什么 | 需要什么 |
| --- | --- | --- |
| [分镜与对白](Qingming-0.6-Skills/skills/qingming-story/SKILL.md) | 导出两版剧本、机位、台词和音效时间表 | Python 3.9+ |
| [声画剪辑](Qingming-0.6-Skills/skills/qingming-cut/SKILL.md) | 合成 17 秒片段，单独调低哥哥的一句对白 | Python，视频合成另需 FFmpeg 和 ffprobe |
| [三维表演](Qingming-0.6-Skills/skills/qingming-stage/SKILL.md) | 重建九场戏，检查落槌、拍肩和小鼓换手 | Python 和 Blender 4.5 LTS |

## 在本地复现

已下载 ZIP 的读者请在解压后的仓库根目录打开终端，跳过前两行。下列命令会写入新目录。重复练习时换一个 `--out` 名称。

```sh
git clone https://github.com/InfronAI/Qingming-Studio.git
cd Qingming-Studio
cd Qingming-0.6-Skills
python3 run.py check ../Reels
python3 run.py plan --out my-plan
python3 run.py demo --audio-only --out my-mix
```

先听 `my-mix/dialogue.wav`，再听 `my-mix/mix.wav`。下面两条命令使用 FFmpeg 输出 2160 × 1080 的练习片。对比第 9 到 12 秒，第二版只把“第三声，归我”调低了 6 dB。

```sh
python3 run.py demo --out original
python3 run.py demo --gain three=-6 --out quieter
```

装好 Blender 后，试渲第一声鼓，或生成全部九场原生场景。打开 `willow/scenes/pact.blend`，看第 184、195 和 225 帧。工程里有动画关键帧，音轨单独合成。

```sh
python3 run.py stage pact --still 184 --out willow
python3 run.py stage all --out nine-scenes
```

## 剪出两版全片

仓库已包含 [Reels 素材](Reels/README.md)，无需另行下载。仍在 `Qingming-0.6-Skills` 目录执行。

```sh
python3 run.py story --reels ../Reels --out my-story
python3 run.py scroll --reels ../Reels --out my-scroll
```

| 版本 | 时长 | 场次 | 对白 | 输出 |
| --- | --- | --- | --- | --- |
| 故事版 | 4 分钟 | 26 | 65 句 | `my-story/story.mp4` |
| 长卷版 | 7 分 30 秒 | 63 | 98 句 | `my-scroll/scroll.mp4` |

全片使用 1280 × 640 的分场画面和压缩音轨，每秒 24 帧。两个版本均提供中文字幕、英文字幕和含人物与音效的中文字幕。建场源码覆盖 v0.6 新增的九场人物戏，共 3,600 帧。其余场次以已渲染素材提供。

## 使用 Codex（可选）

在 `Qingming-0.6-Skills` 目录运行 `python3 run.py install "已有项目目录"`，将路径替换为你自己的项目路径。脚本会校验文件并复制到目标项目的 `.agents/skills`，保留同名的现有技能。在目标项目新会话中尝试下面的请求。

> 请用 $qingming-stage 重建柳树下的约定，试渲第一声鼓，再告诉我兄妹两人约定的三声分别落在哪一帧。

## English

Qingming Studio is a hands-on animation project inspired by *Along the River During the Qingming Festival*. Open `Qingming-0.6-Skills/index.html` locally to explore a 17-second scene. Follow the commands above to export the screenplay, remix five dialogue clips, rebuild nine Blender scenes or assemble two edits from the included 1280 × 640 footage. The tools run offline. Codex is optional.

## 许可与素材

项目代码沿用仓库的 [MIT 许可证](LICENSE)。随附的字体子集按 [SIL Open Font License 1.1](Qingming-0.6-Skills/skills/qingming-stage/assets/studio/assets/OFL.txt) 分发，详见[字体来源说明](Qingming-0.6-Skills/skills/qingming-stage/assets/studio/assets/FONT-NOTICE.txt)。

[视频封面](media/Third-Note-Cover.jpg)　·　[社媒介绍文案](media/social-zh.txt)
