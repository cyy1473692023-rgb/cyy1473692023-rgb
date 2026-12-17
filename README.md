<div align="center">

# 你好，我是 cyy

**冶金工程 × 信息计算科学　·　武汉科技大学**

拿代码把工艺画出来——逐帧渲染、纯代码配乐，尤其擅长在“什么都不能装”的机器上把片子做出来

![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![C#](https://img.shields.io/badge/-C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![GDI+](https://img.shields.io/badge/-GDI%2B-5C2D91?style=flat-square&logo=windows&logoColor=white)
![FFmpeg](https://img.shields.io/badge/-FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![MATLAB](https://img.shields.io/badge/-MATLAB-E16737?style=flat-square&logo=mathworks&logoColor=white)
![AutoCAD](https://img.shields.io/badge/-AutoLISP-E51050?style=flat-square&logo=autodesk&logoColor=white)

</div>

---

## 关于我

- 在读本科生，双专业：**冶金工程** + **信息计算科学**
- 喜欢把两边的活凑到一起：用代码解释工艺，用工艺去约束代码
- 窗口卡住的时候不先找教程，而是先 `Get-WinEvent` 看日志到底在卡什么
- 相信一张画得对的图，比一段写得清的句子更能说明流程

## 我在做什么

### [steel-process-viz](https://github.com/cyy1473692023-rgb/steel-process-viz) · 钢铁流程可视化管线

高炉炼铁与连铸的五阶段工艺流程动画。没有三维软件、没有模板、没有第三方库：

- 855 帧全部由 PowerShell 调 GDI+ 现场画出来（圆、多边形、渐变、文字）
- 像素用 `LockBits` 摸成 BGRA，走 stdin 管道以 `rawvideo` 喂给 ffmpeg，绕开编码器的解码器依赖
- 配乐不找素材，`Add-Type` 内联 C# 实时算波形：四和弦铺底 + 琶音 + 低频脉冲 + 金属撞击 + 多抽头混响
- 成品 1920×1080 / 30fps / H.264 + AAC

这套东西最初是为了绕开 Windows 的「智能应用控制」（驱动级应用白名单）写的——当所有未签名程序都被拦死时，它仍然能出片。

## 工具箱

| 在用什么 | 用来做什么 |
| --- | --- |
| PowerShell + System.Drawing | 逐帧渲染、图像合成、批量文件处理 |
| C#（内联编译） | 实时音频合成、性能敏感的计算 |
| FFmpeg CLI | 编码、封装、合音轨 |
| MATLAB | 数值计算、课程与工程建模 |
| AutoCAD + AutoLISP | 工艺图与设备图，习惯用脚本而不是鼠标 |

## 最近在学

- **信息计算科学**：数值方法、数据结构，把工程问题写成能算的形式
- **英语**：四级、大英赛，正在把“中式英语”一点点改掉
- **冶金工艺**：从高炉到连铸，尽量每道工序都能自己画出来、算出来

## 可以找我聊

- 钢铁流程仿真、工艺流程可视化
- 逐帧渲染管线、把音频合成为代码
- Windows 上的自动化脚本，以及被安全策略拦住之后怎么绕

<div align="center">

📮 **cyy1473692023@163.com**

</div>
