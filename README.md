# 古月方源 V06 · 头颈与长发

[下载 V06 模型及工程](https://github.com/luzhitao9947/FangYuan-Model/releases/tag/model-v06) · [人像预览](https://github.com/luzhitao9947/FangYuan-Model/releases/download/model-v06/FangYuan_V06_Portrait.png)

基于 [VitruvianGodot](https://github.com/ibrews/VitruvianGodot)。V06 仅含头颈与发型，完整工程含 Blender 源文件、Godot 工程和渲染记录。全身旧版见下方 model-v1。

### V06 SHA-256

~~~
77e02bf9930e87aff886e1df5fe1d3108a820fd3854c41874ec383dcb756cbef  FangYuan_V06.blend
6d46494e7cc84dd28de8cc03542cc82411ead6035324efee958d0d8b1516536a  FangYuan_V06.glb
4763fd6a6e165212cee55749e90319144e014e965d31d54502fef1ebe1b53926  FangYuan_V06_Portrait.png
3234ef4ecce72297dcb64923e131a8e3bbc52b7f478342bc6f93f09d62bf2bd1  FangYuan_V06_Public.zip
~~~

---

## 历史版本 model-v1

# FangYuan-Model

[Download model files](https://github.com/luzhitao9947/FangYuan-Model/releases/tag/model-v1)

### SHA-256

```
c3a5e04755325b23aa819677814cfd74a805f620730f3cf8645fc77ed6b9909b  FangYuan_Engine.zip
99cfd7ecf2f32beb40cc8340680a123ab3f68b69660438a94465e58fac3efa8e  FangYuan_Sculpt.blend
f5e189509bf5f03f61922411ec105eafc3e2e54c79419fbd4c16f6f053422a5e  FangYuan_LOD0.glb
```

# 古月方源 · 至尊仙体

游戏角色资产，以白色交领宽袖、垂腰黑发、青玉和鎏金蝉扣为造型主线。身高按人体头顶约 1.81 米制作，含发髻轮廓约 1.83 米。场景单位为米。Blender 中向上为 +Z，正面朝 -Y，角色左侧为 +X。

## 先看模型

- 高模请打开单独交付的 FangYuan_Sculpt.blend。工程内嵌 12 张贴图。切换材质预览或按 F12 查看灯光下的材质。默认实体模式只显示材质的近似颜色。
- Blender 目录内为游戏近景版，保留形态键、驱动器、骨架和独立碰撞体集合。游戏网格裁掉了大部分被衣物覆盖的身体。换装请从高模的人体开始。
- 在 Godot 4.4.1 中导入 Godot/project.godot，等纹理和网格导入结束，按 F5 运行。左右拖动旋转，滚轮缩放，F 看脸，B 看腰扣，空格切换表情，0 至 3 固定 LOD，A 恢复距离切换，R 重置。使用 F 和 B 时建议先按 A。直接使用角色则实例化 Sovereign.tscn。单独打开合并的 glTF 会同时显示所有档位。
- 通用引擎可用单独交付的近景 GLB 或 FBX 目录内的四个骨骼网格。贴图集中在 Godot/assets，Materials.json 记录各材质的贴图和线性颜色乘数。FBX 传递的材质节点有限，导入后请按映射表接线。优先用 GLB 核对色调。

## 几何与表情

| 版本 | 三角面 | 主体表情数 | 用途 |
|---|---:|---:|---|
| 高模控制网格 | 1,444,100 | 55 | 编辑人体、发束、衣片、饰品 |
| 高模默认渲染 | 4,302,824 | 55 | Cycles 近景。应用渲染级修改器后实测 2,208,126 个顶点 |
| LOD0 | 215,122 | 55 | 近景 |
| LOD1 | 86,866 | 55 | 中景 |
| LOD2 | 38,428 | 0 | 远景 |
| LOD3 | 14,852 | 0 | 远景群像 |

人体使用带面部环线的四边形基础网格。通过形态调整、分级细分和基于高度的置换处理局部细节。衣片按裁片重新采样，远景人体额外减面。高模人体包含 4 级多级精度，视口默认 1 级，雕刻和渲染默认 3 级。部分发束与金饰默认直接渲染高密度控制网格。若提高细分，建议逐件调整。四档 LOD 在 Godot 中使用同一副骨架。默认在 3.8、9 和 20 米附近切换，留有 4% 的切换缓冲区。演示工程同时常驻四档几何，仅显示当前一档。

在 Blender 选中 Sovereign • Skin，打开物体数据属性中的形态键。52 项采用 ARKit 命名，额外预设为 FY_ColdSmile、FY_Glare、FY_Scrutiny。眉睫、眼球和口腔部件通过同名驱动器联动。跨引擎时同步驱动各子网格同名表情，Godot 示例已实现 set_expression 和 clear_expression。眼球和下颌可以用骨骼或相应形态键驱动，避免在两个通道上重复叠加。表情按程序构造，尚未逐项用真人面捕校准。

## 材质及碰撞

- 皮肤使用 4096 × 4096 底色、法线和 ORM。Cycles 将细分与置换后的人体投射为 2048 × 2048 切线法线和环境光遮蔽，合入 4K 皮肤贴图。Bakes 收录投射结果。法线采用 OpenGL +Y，需要 DirectX 格式时翻转绿色通道。
- 锦缎为 2048 × 2048 的约 30 厘米循环纹样。发丝和眼部为 1024 × 1024。底色按 sRGB 读取，法线和 ORM 按非颜色读取。ORM 的红、绿、蓝通道分别是遮蔽、粗糙度、金属度。布料和发丝的底色贴图要乘以 Materials.json 中的 linear_tint。皮肤和眼部直接使用贴图。金属与玉件使用各自的常量底色。
- 人体使用分区 UV，服装采用平铺坐标，发丝和饰品部分复用 UV。没有全身独占光照 UV、完整 UDIM 或全套曲率及厚度烘焙。高模有完整人体，宽袖和长发配有辅助骨链。项目没有预置实时布料求解器、动作库或布料防穿参数。
- 89 根骨骼，每个实时顶点最多 4 个影响。Blender 中打开叠加层可看骨骼，07 集合包含 16 个骨骼跟随胶囊体。Capsules.fbx 是独立碰撞代理。Collisions.json 保存骨骼局部端点和静置端点。Godot 示例将其建成碰撞层 2 的 Area3D 检测区，可用于命中检测。若需要角色行走阻挡，另配移动控制器的物理形状。
- QA 中包含 Blender 回读和 Godot 无窗口模式检查。已检查导入、基础抬臂变形、表情权重写入、LOD 切换及头部胶囊跟随。Godot 未做交互画质验收。UE 和 Unity 未实机导入，仍需在目标项目检查骨架映射、衣物穿插、粗糙度和极限动作。

## 附件与来源

Renders 中四张图均由 Blender 4.3.2 Cycles 从交付高模渲染。黄昏图使用另设的镜头、灯光、景深和悬浮微粒。高模打开时保留中性姿态和白光摄影棚。Source 目录提供可选制作脚本和参考数据，使用成品无需运行。脚本以独立 Blender 后台进程和空场景为前提，部分步骤会重置当前场景，不要在未保存的工程里直接执行。

设计沿用本次对话中提供的角色规格和基础文件。人体与初始权重基于 MakeHuman 社区 CC0 核心资产 hm08、macrodetails 和 default_weights，保留源文件署名。CC0 声明限于相应人体资产。项目不包含原著角色商业授权证明。

- https://github.com/makehumancommunity/makehuman/tree/master/makehuman/data
- https://static.makehumancommunity.org/about/license.html
