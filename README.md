# Nordlys · Lund 2.6

[60 米 WebXR 峡湾划船原型](https://shawnq-msft.github.io/nordlys-fjord/)

Quest Browser：坐稳朝前，留出手臂活动空间，点击进入 VR。双控制器后拉推进，A 巡航/暂停，B 停船，X 复位，Y 显示帧率。若不适请退出。

桌面：拖动环视，空格巡航，↑ 划桨，R 复位，H 隐藏面板。

V2.6：屋后树林保持近似固定深度，远山采用逆深度平滑过渡。右侧使用 AI 扩展的连续岸景，木屋倒影使用水下镜像相机和水面波纹采样。右岸采用单一连续深度网格，替代叠加的透明林带。木屋以原图立面和估计的侧墙、屋顶构成独立模型，随航行改变可见视角。左岸悬崖为几何模型。远景为 AI 概念图投影，并非实地测绘；侧后方有重复，瀑布为静态。非导航用途。

Three.js r160 (MIT, license in index.html). [Poly Haven Mossy Rock](https://polyhaven.com/a/mossy_rock) diffuse and displacement (CC0).