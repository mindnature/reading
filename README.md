# 把书读完 · Read to the Roots

> 万物皆书，处处可读。

思然知几 · SIRAN AI STUDIO | V3.0.0

受金克木《书读完了》启发的 AI 阅读 Skill。像博学、有趣的老师一样主动讲书，顺着文字追踪线索，寻找思想源头，把书、人、物和现实世界联系起来。不强制问答，也不把侦探式阅读变成挑错。

## 一句话安装（推荐）

将下面这段话发给已经安装的 Codex：

```text
请使用 $skill-installer 从 https://github.com/mindnature/reading/tree/main/.agents/skills/read-to-the-roots 安装「把书读完」到用户级技能目录 ~/.agents/skills/read-to-the-roots，保留已有版本并确认安装结果。如有同名技能，请先询问我是否更新。
```

如果安装后未显示，重启 Codex，再通过技能选择器或 `$read-to-the-roots` 调用。在 CLI 中也可以用 `/skills` 查看技能列表。

## 项目内直接使用

```bash
git clone https://github.com/mindnature/reading.git
cd reading
codex
```

Codex 会从仓库的 `.agents/skills/` 目录发现技能。若已经全局安装，可在自己的阅读工作目录启动 Codex，无须重复安装。

## 开始阅读

将书籍或合法获取的阅读材料放到自己授权 Codex 读取的工作目录，或直接提供片段。然后输入：

```text
$read-to-the-roots 陪我读这本书，从第一章开始主动讲解。
```

之后只需说「继续」「展开讲讲」「这一章有哪些容易忽略的细节？」。只知道书名时可以获得有依据的导览，不意味着 AI 已取得全文。

## 十项功能

| 功能 | 示例 |
| --- | --- |
| 快速识书 | 这本书最值得读什么？ |
| AI 领读 | 陪我读，从第一章开始。 |
| 侦探式精读 | 找出这一段容易忽略的线索。 |
| 寻找元典 | 追溯这个核心思想的源头。 |
| 提炼精华 | 讲清最不可替代的思想。 |
| 多书联读 | 比较这两本书对同一问题的解释。 |
| 读人 | 把王阳明当作一本书来读。 |
| 读物 | 带我读懂榫卯结构。 |
| 读有所悟 | 将书中的发现联系现实。 |
| 继续阅读 | 继续。 |

学术研读、互动问答、档案保存均按用户需要开启。

## 项目结构

```text
reading/
├── README.md
├── docs/
│   └── 使用说明.md
└── .agents/skills/read-to-the-roots/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── references/    # 16 份方法与规则
    └── templates/     # 9 份按需使用的模板
```

## 版本与兼容性

本仓库保留 WorkBuddy V3.0.0 安装包的全部 26 个源文件，未改写阅读规则；另增加 Codex 界面元数据和使用文档。原版已在 WorkBuddy 5.11.3 / MiniMax-M4 中进行四书节选及同会话续读测试；本仓库的 Codex 版完成了源码一致性检查，尚未进行真实 Codex 客户端端到端测试。

本 Skill 不内置书籍全文、电子书解析器或第三方服务。PDF/EPUB、图像与跨会话恢复取决于宿主能力、用户授权和可读材料；可能出现不准确的解释，请以原文和可核实资料为准。默认不写入阅读档案、不上传私人材料。

[详细使用说明](docs/使用说明.md) · [Codex 官方 Skill 文档](https://learn.chatgpt.com/docs/build-skills)

## 使用与版权

欢迎安装体验并反馈问题。本仓库暂未选择开源许可证；再分发、改编或商业使用请向项目维护者确认。金克木原作及其他书籍版权归各自权利人所有。
