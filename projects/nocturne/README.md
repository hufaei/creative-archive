# 夜航 · 静听

**Nocturne** · [下载 Blender 工程](final/Nocturne.blend?raw=true) · [全身渲染](final/Nocturne.png) · [肖像](final/Nocturne-Portrait.png) · [下载离线对照页](final/Nocturne-Review.html?raw=true)

少女侧过头，指尖轻搭耳罩。双马尾从月牙旁展开，深蓝与浅黄的发束沿着星点回旋，末端落向底座。造型沿用了[原画](source/00-Original.jpg)的姿势和色彩，头雕参考了[三视图设计稿](source/Nocturne-Face-Sculpt-Study.png)。

![夜景全身，蓝色双马尾环绕人物与星月](final/Nocturne.png)

## 头雕与视线

同一颗头雕可以在两种视线之间连续调节。下图左边是「正脸微调」设为 0 时的偏侧视线，右边是设为 1 时的正视。滑块同时控制眼睑、瞳孔、嘴线和脸颊轮廓。

![正脸微调的两个端点](final/Nocturne-Compare.png)

![头雕的正面、斜侧和侧面](final/Nocturne-Views.png)

下载[离线对照页](final/Nocturne-Review.html?raw=true)，用浏览器打开即可查看八种视角和姿势。选择「左右对照」后拖动分界线，在「正面」选「中间值」可查看滑块设为 0.5 的效果。

## 打开工程

下载 [Nocturne.blend](final/Nocturne.blend?raw=true) 即可独立打开。工程使用 Blender 5.3 和 Cycles 制作，所需的四张贴图已内嵌。选中 `COL_01_素体` 集合下的 `SM_素体`，在「对象属性 → 自定义属性」里调整「正脸微调」。默认值为 1，所有机位共用同一设置。

固定的造型调整已经合入网格。骨架、姿势补偿、表情控制、26 个机位和星夜笔触仍可编辑。

| 帧 | 画面 | 建议分辨率 |
| --- | --- | --- |
| 37 | 静听肖像，默认机位 | 1440 × 1440 |
| 25 | 浅色背景全身 | 1422 × 1800 |
| 44 | 夜景全身 | 1422 × 1800 |

切换到相应帧并设置画幅后，按 `F12` 渲染。此工程用于数字展示，实体制作前仍需处理分件、厚度和支撑。

## 素材

- [原画](source/00-Original.jpg)的权利归原作者所有。
- [头雕参考稿](source/Nocturne-Face-Sculpt-Study.png)由 ImageGen 辅助生成，成品图均由 Blender 渲染。
- 人体基础数据来自 MakeHuman Community / MPFB，详细来源见工程内的说明文本。
