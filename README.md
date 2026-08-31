# 日系旅行与粉雾森系摄影后期 Skill

[English](README_EN.md) · 简体中文

![日系旅行与粉雾森系摄影后期品牌头图](assets/brand/photo-grading-hero.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-CFAFB8.svg)](LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-294A3A.svg)](SKILL.md)
[![Privacy reviewed](https://img.shields.io/badge/public_examples-privacy_reviewed-657A69.svg)](SECURITY.md)

一个面向 Codex 的摄影后期 Skill。它会先理解原图，再从多种日系方向中选择合适的调色方法：普通旅行照、柔粉旅行、日系昭和、昭和复古胶片、绿色森系或粉雾逆光森系。

它专注于色彩、曝光、对比度和光影氛围，不主动改变人物、建筑、构图和画面内容。

## 你可以把照片调成什么感觉？

| 风格 | 普通人的直观理解 | 最适合的照片 |
| --- | --- | --- |
| 日系清透旅行 | 像天气很好时拍出的干净旅行相册，亮但不过曝，颜色自然 | 建筑、街景、海边、咖啡店、白天合影 |
| 日系柔粉旅行 | 在真实旅行照上增加一点淡粉晨光和浪漫感 | 欧洲建筑、石材、红砖、日落、浅色天空 |
| 日系昭和清新 | 像旧杂志或家庭相册，怀旧但依然明快 | 校园、公园、海边、复古穿搭、阳光街道 |
| 日系昭和复古胶片 | 像保存多年的彩色负片，褪色、颗粒和年代感更明显 | 车站、旧街区、夜晚招牌、室内暖灯 |
| 克制绿色森系 | 绿色是主角，但人物肤色干净，不会被绿光吞没 | 森林、公园、蕨类、暗背景人像 |
| 粉雾逆光森系 | 粉润肤色、深森绿、薄纱和侧逆光，柔软梦感但仍真实 | 森林人像、花裙、薄纱、发丝逆光 |

每种风格的颜色关系、适用场景、常见错误和完整提示词都在 [风格配方](references/style-recipes.md) 中。

## 公开示例

所有图片均经过重新编码，不包含 EXIF、GPS、设备、拍摄时间、XMP 或生成服务元数据。

### 普通旅行照：日系柔粉旅行

上半部分或左侧为原图，下半部分或右侧为调色结果。

![日系柔粉旅行示例一](examples/public/travel-soft-pink-before-after-01.png)

![日系柔粉旅行示例二](examples/public/travel-soft-pink-before-after-02.png)

### 森系人像：绿色为主色

森林示例中的人物身份为保护隐私而经过 AI 替换。图片只用于展示绿色、肤色、明暗和雾感关系，不作为真实人物样貌参考。

![克制绿色森系示例一](examples/public/forest-green-before-after-01.png)

![克制绿色森系示例二](examples/public/forest-green-before-after-02.png)

想了解每张照片为什么选择这个方向、具体调整了什么以及哪些内容保持不变，请阅读 [四个完整案例档案](examples/README.md)。

## 怎么使用

安装后附上你有权编辑的照片，并直接说出想要的风格：

```text
$photo-pink-haze-forest 把这张建筑旅行照调成日系柔粉旅行风，中等强度，保持天空和建筑细节。
```

```text
$photo-pink-haze-forest 把这组森林人像统一成克制绿色森系，让绿色成为主色，但肤色不要发青。
```

```text
$photo-pink-haze-forest 尝试日系昭和复古胶片，轻微颗粒，不要假漏光，也不要改变画面内容。
```

你也可以不指定风格，让 Skill 根据照片推荐：

```text
$photo-pink-haze-forest 看看这张照片更适合日系清透、昭和清新还是柔粉旅行，并先说明差别。
```

建议同时告诉它：

- 想要的风格名称。
- 强度是轻度、中度还是明显。
- 哪些内容必须保持不变。
- 最在意的地方，例如肤色、天空、绿色、逆光或颗粒。
- 是单张试修，还是需要统一一整组照片。

## Skill 的工作原则

- 每张都从原图开始，返修不会在旧成片上反复叠加。
- 调色不是重绘：不换脸、不改五官、不改建筑、不新增太阳和光斑。
- 批量照片按视觉结果统一，不机械复制同一套滑块数值。
- 默认保留真实摄影感，避免全图粉色、荧光绿、奶油黄和过度雾化。
- 原图不会被覆盖；公开样例必须得到授权并通过隐私检查。

## 安装

### 方法一：下载 ZIP（适合不熟悉 Git 的用户）

1. 打开 [最新版本页面](https://github.com/TrinityYao54/photo-pink-haze-forest-skill/releases/latest)。
2. 在 `Assets` 中下载 `Source code (zip)` 并解压。
3. 将解压后的文件夹重命名为 `photo-pink-haze-forest`。
4. 把整个文件夹放进 Codex Skills 目录：
   - macOS / Linux：`~/.codex/skills/`
   - Windows：`%USERPROFILE%\.codex\skills\`
5. 如果 Skill 没有立即出现，请完全退出并重新启动 Codex。

安装完成后，文件 `~/.codex/skills/photo-pink-haze-forest/SKILL.md` 应当存在。

### 方法二：使用 Git

```bash
git clone https://github.com/TrinityYao54/photo-pink-haze-forest-skill.git ~/.codex/skills/photo-pink-haze-forest
```

如果已经安装，可以更新到最新版：

```bash
cd ~/.codex/skills/photo-pink-haze-forest
git pull
```

### 卸载

关闭 Codex，然后删除 `.codex/skills/` 下的 `photo-pink-haze-forest` 文件夹，再重新启动 Codex。卸载 Skill 不会删除你的原图或已经导出的照片。

仓库主要内容：

```text
photo-pink-haze-forest-skill/
├── assets/
│   └── brand/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── style-recipes.md
│   └── style-recipes-en.md
├── examples/
│   ├── README.md
│   ├── README.en.md
│   └── public/
├── LICENSE
├── README.md
├── README_EN.md
├── SECURITY.md
├── CHANGELOG.md
└── .gitignore
```

## 隐私说明

仓库只接收经过明确授权和元数据净化的公开示例。原图、私人风格参考、HEIC/RAW、工作副本、本地路径和未授权真人照片不得提交。

公开森林示例使用 AI 替换人物身份；这不代表 Skill 会替换用户照片中的人物。实际调色任务仍锁定原始人物身份与画面内容。

## License

Skill 指令、配置与文字文档采用 [MIT License](LICENSE)。

`examples/public/` 中的示例图片不属于 MIT 授权范围，图片权利保留；只允许通过本仓库查看并理解 Skill 的调色目标。详细条款见 [公开示例图片说明](examples/public/LICENSE.md)。MIT 授权不代表对照片中的人物肖像、第三方标识、建筑或其他第三方内容作出额外授权。
