# 一平方米的天气 · One Square Meter of Weather

> **【PICO Space Program 2026 参赛作品 · 沉浸内容创作赛道】**  
> 一款由高校学生团队（任玄奇、王熠）原创打造的**手绘水粉剪纸定格微缩 VR 互动叙事剧场**（Unity 6 URP 17.3 + PICO Unity SDK 6.3.2 OpenXR）。  
> *“小镇的雨是悬丝串起的微缩玻璃珠，云是吊杆垂下的剪纸；我们借不来整片天空的晴朗，但一把内里画着太阳的鹅黄油纸伞，能撑起属于彼此的一平方米晴天。”*

![主视觉海报](docs/media/02_poster_landscape_2560x1440.jpg)

---

## 📦 仓库说明（双仓协同）

- **本仓库（VibeLab 云打包发布仓）**：https://github.com/r1062046861-RXQ/one-square-meter-of-weather-vibelab  
  经 PICO 官方 Method B 管线导出的可独立构建 Android Gradle 工程（Unity `6000.3.6f1` · IL2CPP `arm64-v8a` 预编译 `libil2cpp.so` · Target SDK `35` · PICO OS 6 3D/SDF 图标资源已集成 · `:launcher:assembleRelease` 校验通过）。
- **Unity 开源源码与二次开发仓（MIT License）**：https://github.com/r1062046861-RXQ/one-square-meter-of-weather-unity  
  完整公开全剧 39+ 份 C# 核心交互/叙事/音效脚本与 10 组 Mobile-VR 手绘纸艺 URP Shader，供广大 XR 开发者学习与二次开发。

---

## ✨ 核心体验与空间交互亮点

- **🎭 实体八音盒剧场开场与前缘控制台**：坐姿伸手可达的前缘胡桃木台配备高阻力古铜手摇轮与三根弹簧阻尼彩绳（百叶 / 唤雨 / 敲钟），亲手摇转 1.25 圈拉开红丝绒大幕开演。
- **✋ 1:1 物理双手与万物触碰**：支持手柄五指独立曲率与 OpenXR 裸手交互，轻按食指扳机呼出单金线射线；可直抓拉伸天顶橡皮筋悬丝雨云/纸飞机/千纸鹤、拉动工坊百叶麻绳、旋转钟楼机械表盘校准零点。
- **🎙️ 序幕 + 8 幕逐层展演 & 51 句真人级配音**：13 栋手绘纸艺建筑随剧情逐层弹跳展开；配备 51 句本地 Qwen3-TTS 真人级情感演播配音、毫秒级回调同步对话气泡与防逃跑可抓拖字幕板。
- **🔭 双尺度自由切换 + 5 项纸艺沙盒玩法**：`A/X` 一键切换微缩桌台与剧场大舞台；`B/Y` 悬浮菜单支持重演剧情、独立调节音乐/配音音量（0%–150%）与畅玩星空八音盒、纸飞机穿风铃环、抓云浇花、挥掌风车接力、寻猫逗趣 5 项小游戏。
- **🧭 纯图形符号近距进场指引 & V1.0.3 暖光水粉 3D LUT 通透调色（v1.0.3）**：开场内置 0.84m 黄金视野海报表头与纯图形手柄操作指南，零门槛上手。

---

## 🛠️ 本地验证构建命令

```bash
# 使用 Unity 6000.3.6f1 自带 OpenJDK + Android SDK + Gradle 8.13 构建
java -Xmx4096m -cp <Unity-Gradle>/lib/gradle-launcher-8.13.jar org.gradle.launcher.GradleMain :launcher:assembleRelease --no-daemon --console=plain
```

---

## 👥 创作团队与 AI 协同声明

- **团队成员**：任玄奇、王熠（高校学生团队）｜**联系邮箱**：`1062046861@qq.com`
- **AI 工具链**：Antigravity / AI Coding Agent 协同 Unity 6 URP 架构与 Shader 开发；**Tripo 3D** 共创纸偶与绘本动物雕塑；本地 **Qwen3-TTS** 声纹锁定演播 51 句配音；**Google Flow** 创作原创剧场配乐；`@picoxr/pico-cli` 辅助 PICO OS 6 适配与发布。
- **开源与版权声明**：本仓库仅构建配置与代码脚本采用 [MIT License](LICENSE)；作品全部**原创空间布局、打光与调色设计、角色与建筑 3D 模型、材质贴图、图标海报、配音配乐、剧情文本及运行期二进制资产（`unityLibrary/src/main/assets/bin/Data/**` 等）均保留所有权利（All Rights Reserved）**，不适用 MIT 协议，未经作者书面许可严禁逆向提取、复用、二次分发、用于模型训练或任何商业/非商业衍生用途（仅授权 PICO VibeLab 官方平台用于本作品云端构建、审核与上架分发）。详见 [LICENSE](LICENSE)。
