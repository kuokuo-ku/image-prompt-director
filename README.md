# 摄影级图像提示词导演 · image-prompt-director

> 一个 DeepSeek Harness（DSH）/ Agent Skill：你只给一点点方向，它输出可直接粘贴到文生图模型的摄影级超详细提示词。

## 它能做什么

- **一句话变完整提示词**：输入一个方向、主题或几个关键词，自动补全画面构图、人物外貌、妆发、服装配饰、姿势神态、场景、灯光色彩、摄影成像。
- **九段式结构**：输出固定为 9 个编号部分，最后附一段针对当前题材的负面提示词。
- **具体到可拍摄**：颜色、材质、纹样、层次、方位、光影与 0–1000 归一化坐标，而不是堆砌“绝美、高级”之类的空词。
- **不照搬样例题材**：参考样例只用来校准细节密度。你给赛博朋克，它不会写成古风女子。
- **适配不同方向**：默认是 2K 竖版人物写真；也支持横版、静物、风景、建筑、动漫、插画、3D 等，按题材改写成像与画风。
- **可直接使用**：面向即梦、豆包、Seedream、可灵、Midjourney 等文生图模型的中文自然语言提示词。

## 用法

在 DSH 聊天框里直接输入 `/image-prompt-director` 加一个方向：

```text
/image-prompt-director 雨夜赛博朋克女剑客，湿发，霓虹倒影，竖版
```

也可以自然语言调用：

```text
用 image-prompt-director 帮我写：古风女coser，青绿项链，橙红衣裙，室内屏风
```

它会直接返回九段完整提示词。复制到生图模型即可；支持独立负面提示词框的模型，把第 9 段单独填入。

**可选约束**（不写就由 skill 自动决定）：`横版` / `3:4` / `16:9`、`更冷调`、`不要古风`、`不要文字水印`、`简短版` 等。

## 安装

把本仓库克隆到 DSH 的 skills 目录，并让文件夹名为 `image-prompt-director`。

### 项目级（只在该项目生效）

在项目根目录执行（PowerShell）：

```powershell
git clone https://github.com/kuokuo-ku/image-prompt-director.git .dsh/skills/image-prompt-director
```

### 用户级（所有项目可用）

PowerShell：

```powershell
git clone https://github.com/kuokuo-ku/image-prompt-director.git "$HOME\.dsh\skills\image-prompt-director"
```

bash：

```bash
git clone https://github.com/kuokuo-ku/image-prompt-director.git ~/.dsh/skills/image-prompt-director
```

DSH 也兼容 `.agents/skills/image-prompt-director`（项目级）或 `~/.agents/skills/image-prompt-director`（用户级）。

不想用 git 也可以直接下载本仓库 ZIP，手动把文件夹放到上述位置。安装后下一条消息通常会自动识别；若未出现，新开一个会话即可。

## 输出结构

| 段落 | 内容 |
|---|---|
| 1 | 整体摄影风格与画面构图（画幅、景别、机位、主体位置与包围框坐标、视觉动线） |
| 2 | 人物外貌与身材（脸型、五官、肤色肤质、骨架、手与指甲） |
| 3 | 发型与妆容细节（发色、盘发结构、碎发、妆面、耳饰） |
| 4 | 服装与配饰（面料、剪裁、纹样、褶皱、首饰层数与材质） |
| 5 | 人物姿势与神态（朝向、头部角度估算、手臂手指、视线与表情） |
| 6 | 场景与环境（前中后景、背景物材质与位置、遮挡、明确不存在的元素） |
| 7 | 灯光与色彩（主光方向、色温估算、高光阴影、冷暖对比与饱和度） |
| 8 | 摄影成像特征（焦距/光圈估算、景深焦点、曝光、颗粒、锐度分配） |
| 9 | 负面提示词（解剖、造型、服装、道具、场景、光线与画风跑偏） |

## 仓库结构

```text
.
├── SKILL.md                       # 主 skill，DSH 读取的入口
├── README.md
└── references/
    └── golden-example.md          # 用户提供的校准样例，用于对齐细节密度
```

## 说明

- Skill 的产出是**提示词文本**，它本身不调用生图工具。
- 焦距、光圈、色温、距离等均为创作性估算，不代表真实拍摄参数。
- 本仓库目前未声明开源许可证；如需转载、改编或商用授权，请先联系仓库所有者。
