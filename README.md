# photo-pink-haze-forest

一个面向 Codex 的摄影后期 Skill，用于把已授权的森林人像统一成“粉雾逆光森系”：粉象牙肤色、克制森绿、珍珠薄纱、柔和侧逆光与真实朦胧感。

This is a privacy-safe public Codex skill for a restrained pink-haze, backlit forest portrait grade. The public package intentionally contains no photos or personal style-reference assets.

## 特点

- 只调整色彩、曝光与光影氛围，不主动改变人物或画面内容。
- 区分“局部粉润生气”和“全图粉色罩染”。
- 支持亮薄纱、暗林气泡、暗林薄纱与日系昭和低粉方向。
- 批量照片从各自原图开始，并按人物亮度、肤色、森绿与雾感统一。
- 内置隐私边界：不把用户照片、EXIF 或私人路径放入 Skill 或公开仓库。

## 安装

```bash
git clone https://github.com/TrinityYao54/photo-pink-haze-forest-skill.git ~/.codex/skills/photo-pink-haze-forest
```

随后可以直接调用：

```text
$photo-pink-haze-forest 把这组已授权的人像统一调成粉雾逆光森系。
```

也可以把仓库目录打包为 ZIP；OpenAI Skills 接口支持上传 Skill 目录或单个 ZIP 包。

## 仓库内容

```text
photo-pink-haze-forest-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── README.md
├── SECURITY.md
└── .gitignore
```

## 隐私说明

本仓库不包含原图、成片、真人风格锚点、EXIF、工作副本或本地绝对路径。`.gitignore` 默认拦截常见照片、RAW、视频、音频、压缩包、输出目录和凭据文件。

## License

No license file is included. All rights are reserved unless the repository owner adds a license later.
