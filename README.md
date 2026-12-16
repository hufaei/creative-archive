# 创作档案

每件作品在 [projects](projects/) 下有一个独立目录，原始素材和成品放在一起，便于对照和复用。

## 作品

| 作品 | 原始素材 | 成品 |
| --- | --- | --- |
| [余烬与潮声](projects/last-light/) | [海岸篝火参考图](projects/last-light/source/1403e5353740138c4608f9b0c2c9d850.jpg) | [Blender 360° 场景](projects/last-light/final/LastLight-360.blend) |
| [红豆 · 毛绒小章鱼](projects/red-bean/) | [玩偶参考图](projects/red-bean/source/918473f10cd988949f70994bd63ad138.jpg) | [Blender 工程](projects/red-bean/final/RedBean-Studio.blend) · [高清渲染图](projects/red-bean/final/RedBean.png) |
| [夜航 · 静听](projects/nocturne/) | [原画](projects/nocturne/source/00-Original.jpg) · [头雕参考](projects/nocturne/source/Nocturne-Face-Sculpt-Study.png) | [Blender 工程](projects/nocturne/final/Nocturne.blend) · [全身](projects/nocturne/final/Nocturne.png) · [肖像](projects/nocturne/final/Nocturne-Portrait.png) |

## 添加作品

在 `projects/` 下按作品名新建目录。将参考图、草图、纹理等原始文件放进 `source/`，把可编辑的最终工程放进 `final/`。完成后在上表添加一行。

```text
projects/
└── last-light/
    ├── source/
    └── final/
```

如果 Blender 工程使用了外部贴图，归档前可以将资源打包进工程，或用相对路径引用同一作品目录里的素材。仓库默认忽略视频、自动备份和模拟缓存。

参考素材的权利归原作者所有。
