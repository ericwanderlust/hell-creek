# 地狱溪的清晨 · Dawn at Hell Creek

用 Three.js 做的霸王龙交互复原。从浅滩上的一步，看进鳞皮、肌肉和趾尖是怎样一起动的。

**打开网页，直接交互：** [简体中文](https://ericwanderlust.github.io/hell-creek/?lang=zh) · [English](https://ericwanderlust.github.io/hell-creek/?lang=en) · [魔搭 ModelScope（中国大陆入口）](https://modelscope.cn/studios/ericwanderlust/hell-creek)

**[试玩渡河预览](https://ericwanderlust.github.io/hell-creek/ford-preview/?lang=zh)** · [两段 8 秒对照视频](https://github.com/ericwanderlust/hell-creek/releases/tag/v4.8-ford.1) · [源码差异](./ford-preview/ford.patch)

打开四分之一速慢放，看脚趾入水、踩实和离地。贴趾短浪、浑沙和滴水是对浅水接触的模拟演绎。

**观看 V4.8 演示（25 秒，1080p60）：** [中文 MP4](https://github.com/ericwanderlust/hell-creek/releases/download/v4.8/Tyrannosaurus-V4.8-Chs.mp4) · [English MP4](https://github.com/ericwanderlust/hell-creek/releases/download/v4.8/Tyrannosaurus-V4.8-Eng.mp4)

[![点击封面打开 V4.8 中文演示视频](./cover.jpg)](https://github.com/ericwanderlust/hell-creek/releases/download/v4.8/Tyrannosaurus-V4.8-Chs.mp4)

[复原手记](https://ericwanderlust.github.io/hell-creek/field-notes.html?lang=zh) · [V4.8 下载与离线 HTML](https://github.com/ericwanderlust/hell-creek/releases/tag/v4.8) · [English README](./README.md)

## 打开后先试这三下

- 点一下霸王龙面前的水，看它怎样先转眼睛，再转头。
- 暂停步态，分别试试[张口](https://ericwanderlust.github.io/hell-creek/?lang=zh#jaw)、[转头](https://ericwanderlust.github.io/hell-creek/?lang=zh#neck)和[前爪屈指](https://ericwanderlust.github.io/hell-creek/?lang=zh#flexor)。
- 打开 [V4.8 小腿特写](https://ericwanderlust.github.io/hell-creek/?lang=zh#calf)，慢放一步，沿着踝后的两条肌腱找到第三趾。

## 我们怎么把化石做成一只会动的霸王龙

1. **先找依据。** 从[成年标本量测](https://doi.org/10.1371/journal.pone.0026037)、[公开骨骼网格](https://doi.org/10.6084/m9.figshare.2008977)和[地狱溪足迹](https://researchonline.ljmu.ac.uk/id/eprint/29394/)起步。肌肉附着参考比较解剖，鳞皮参考[皮肤化石印痕](https://doi.org/10.1098/rsbl.2017.0092)。这里用的是多件标本组成的复合骨架，不是一头完整霸王龙的扫描件。
2. **把骨骼、肌肉做成能动的结构。** 先对齐骨块、调整关节，再布置肌肉和肌腱的路径。网页用 Three.js 驱动 104 根控制骨骼和 51 个形变通道。即使暂停步态，也能单独张口、转头和屈指。
3. **把足迹变成一步。** 用化石足迹间距作参考，给步行动画选定 3.79 米步幅，再逐段做身体越过支撑脚、脚趾蹬离河床和水花响应。鳞片近看用随皮肤变形的几何，远看由着色器接手。制作中用 Codex 里的 GPT‑6.3 Astra，把参考和修改要求写成自然语言，渲染出来看动作，再迭代。
4. **用独立办法复核动画。** 每秒采样 1,000 次中趾位置，用独立的 Rust 程序从坐标和时间复算落脚；另检查 477 个采样姿势中，小腿外侧肌和深层屈趾肌有没有穿插。这个复核只能说明数字模型做到了什么，不能证明真霸王龙就是这样走、跑，或能输出多大肌力。

下文保留完整的步态参数、解剖依据和实现细节；[交互复原手记](https://ericwanderlust.github.io/hell-creek/field-notes.html?lang=zh)可以逐帧对照三种步态，也能切换骨骼、肌肉和表皮。

## 致谢：这只霸王龙背后的研究者

谢谢这些古生物学和生物力学研究者。他们公开的标本数据、化石记录和解剖研究，让我们知道哪些细节有依据，哪些只能推测。网页里霸王龙的动作是我们的复原演绎，未经过这些研究者审定。

- **Peter Falkingham 及其合作者**记录的[地狱溪足迹](https://researchonline.ljmu.ac.uk/id/eprint/29394/)，给了我们设计行走步幅的参考。
- **John R. Hutchinson 及其合作者**的[成年标本量测](https://doi.org/10.1371/journal.pone.0026037)帮助我们确定骨架比例。**William Sellers 和 Stu Pond** 分享的[骨骼网格](https://doi.org/10.6084/m9.figshare.2008977)是我们改建复合骨架的起点。
- **Matthew T. Carrano 和 John R. Hutchinson** 的[后肢肌肉复原](https://doi.org/10.1002/jmor.10018)帮助我们确定腿部肌肉和附着位置；颌肌参考了 **Casey M. Holliday** 的[研究](https://doi.org/10.1002/ar.20982)，颈肌参考了 **Eric Snively 和 Anthony P. Russell** 的[研究](https://doi.org/10.1002/ar.20563)。
- **Phil R. Bell 及其合作者**研究的[皮肤化石印痕](https://doi.org/10.1098/rsbl.2017.0092)为鳞皮设计提供了依据；全身鳞片的分布和颜色是我们的补全。

## 这一步从哪里来

我们从标本量测、肌肉复原和[地狱溪组的足迹研究](https://doi.org/10.1080/02724634.2026.2706201)入手。这段足迹很可能由成年霸王龙留下，同一只脚的两次落点相距约 4 米。演示中我们把这个距离设为 3.79 米，步行约 5.7 公里/时。变高度倒摆近似身体越过支撑脚的过程，脚趾先破水，再踩实河床。水花和脚印各有自己的时刻。

小跑和疾跑探索同一个问题。如果始终有脚着地，这头动物怎样提速？[骨应力分析](https://pubmed.ncbi.nlm.nih.gov/28740745/)提示高速时可能超载。[2023 年的一篇会议摘要](https://vertpaleo.org/wp-content/uploads/2023/10/2023_SVP_Program-Final-10032023.pdf#page=431)探讨了贴地跑的可能。我们给疾跑动画选定了每秒 5.4 米的速度。着地后，髋部下沉约 9 厘米。另一条腿折起，脚趾收拢，向前摆回。

| 步态 | 速度 | 同足步幅 | 每次双足交接 |
| --- | ---: | ---: | ---: |
| 步行 | 5.7 km/h | 3.79 m | 143 ms |
| 小跑 | 12.8 km/h | 3.79 m | 29 ms |
| 疾跑 | 19.4 km/h | 4.67 m | 8 ms |

## 实现

我们参考[成年标本的量测](https://doi.org/10.1371/journal.pone.0026037)校准复合骨架，在骨架外构建连续曲面。Three.js 驱动 104 根带权重的控制骨骼。肌肉跨度、关节角度和承重变化等因素驱动 51 个形变通道。近景下，42,111 个鳞片或鳞簇几何单元随皮肤运动。全身镜头中，[细鳞](https://pmc.ncbi.nlm.nih.gov/articles/PMC5493735/)小于一个像素时，着色器仍会保留局部倾角和光泽的差异。

我们把掌垫和三根承重趾分开控制。脚踩实时，接触范围逐渐扩大。离地时，两侧趾先抬起，中趾最后推离地面。进入足部视角，点击足印跟随左脚或右脚。金色表示动画中足底贴地的部分，无法据此推算压力。

我们每秒采样 1,000 次，记录两只脚中趾底部的皮肤位置。独立的 Rust 程序用坐标和时间复算足迹。小跑时，摆动脚的中趾抬高约 22 厘米，疾跑时约 32 厘米。两者都是动画中的量测值。网页用 JavaScript 和 GLSL 实时运行。

在[小腿特写](./index.html?lang=zh#calf)里，对比两条绕过踝后的腱，看看哪条一直连到第三趾。按 **U** 看全身 28 组双侧肌肉。进入[颌肌](./index.html?lang=zh#jaw)后点张口，看降下颌肌怎样缩短，再到[颈部](./index.html?lang=zh#neck)让它左右转头。暂停步伐也能操作。在[前臂特写](./index.html?lang=zh#flexor)点「屈指」，可沿腕部肌腱追到第二指。按 **5** 进入[尾股长肌](./index.html?lang=zh#tail)特写。

我们参考[恐龙颌肌的附着研究](https://doi.org/10.1002/ar.20982)、[暴龙科颈肌研究](https://doi.org/10.1002/ar.20563)和[霸王龙后肢肌肉复原](https://doi.org/10.1002/jmor.10018)选择附着区。76 条肌肉路径共用一个网格，肌纤维由着色器生成。百分比以含肌腱的中立路径长度为基准。「缩短」和「拉长」比较相邻动作帧。模型读数无法衡量肌力。

我们根据 [BHI 6230 的腕掌关节图](https://zenodo.org/records/3942835)补建远端腕骨，将退化的第三掌骨藏在掌内。用[前爪特写](./index.html?lang=zh#hands)切换骨骼、素模和鳞皮。静立屈指时，模型中两枚爪尖相对手掌的位移约为 6.0 和 10.4 厘米。活动幅度是复原假设。

## 操作

拖动环视，滚轮或双指缩放。默认静音。选择自然声可以听河水与脚步，选中配乐时才加载乐曲。如果系统开启了减少动态效果，请按播放开始。

点 **Eng** 切换为英文，点 **Chs** 回到简体中文。场景和手记之间的链接会带上当前语言。

| 按键 | 操作 |
| --- | --- |
| Space / W | 暂停时间 / 停步与行走 |
| J / S | 小跑 / 疾跑，再按同一个键恢复步行 |
| V | 四分之一速慢放，点足印跟随单脚 |
| T / R | 惊飞 / 低吼 |
| 0 / C / B | 全身 / 头部 / 足部 |
| G / U / L / M | 骨架 / 肌肉 / 素模 / 网格 |
| A / ← → | 打开标注 / 前后翻页 |
| H / F / I | 隐藏界面 / 全屏 / 资料 |
| 4 | 观察前爪，切换屈指和放松 |
| . | 暂停并前进 1/60 秒 |

实时场景需要 WebGL 2，优先采用浏览器原生 gzip 解压；不支持 DecompressionStream 时使用本地备用解压库。若实时场景无法启动，仍可阅读复原手记。复原手记可逐帧比较三种步态，切换骨架、肌肉、素模和表皮，拖动滑块对照反光，也可查阅研究文献。

## 复原局限

复合模型参考了多个标本。两种跑姿和可选丝羽属于假说，颜色与叫声是艺术设定。动画近似软组织和身体平衡，部分骨块仍有内部重叠。模型未求解肌力和骨应力。

## 署名

骨骼网格改编自 William Sellers 和 Stu Pond 的[公开模型](https://doi.org/10.6084/m9.figshare.2008977)，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。改动包括缩放、配准、简化、镜像四肢和调整关节，牙齿另行建模。

致谢　Stu Pond and the NERC 50th Anniversary Summer of Science.

Three.js r187 采用 MIT 许可。配乐《浅滩》使用 [VSCO 2 CE](https://versilian-studios.com/vsco-community/) 乐器采样。水声由 Joseph Sardin 录制，来自 BigSoundBank 的 [0690](https://bigsoundbank.com/shoes-in-the-water-s0690.html)、[1519](https://bigsoundbank.com/splash-big-1-s1519.html) 和 [1529](https://bigsoundbank.com/splash-small-1-s1529.html)。采样和录音均以 CC0 发布。
