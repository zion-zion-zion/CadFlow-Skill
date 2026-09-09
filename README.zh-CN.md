<p align="center">
  <img src="docs/assets/cadflow-logo.png" width="168" alt="CadFlow logo">
</p>

<h1 align="center">CadFlow Skill</h1>

<p align="center">
  <strong>面向 CadFlow 的独立 Agent Skill</strong>
</p>

<p align="center">
  用 <code>npx skills add</code> 装到 Codex、Pi、Claude Code，或 Skills CLI
  支持的其他 agent。宿主再准备 CadFlow 环境，编写并运行普通 Python。
</p>

<p align="center">
  <sub>由 Coserve AI 开发</sub><br>
  <img src="docs/assets/coserve-ai-logo.png" width="220" alt="Coserve AI">
</p>

<p align="center">
  <a href="https://www.python.org/"><img alt="Python 3.12 / 3.13" src="https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white"></a>
  <a href="https://pypi.org/project/cadflow/0.2.0/"><img alt="CadFlow 0.2.0" src="https://img.shields.io/badge/CadFlow-0.2.0-2563EB"></a>
  <img alt="支持 Linux x86-64 和 macOS arm64" src="https://img.shields.io/badge/Platforms-Linux%20x86--64%20%7C%20macOS%20arm64-555555">
  <a href="https://agentskills.io/specification"><img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Specification-7C3AED"></a>
  <a href="https://skills.sh/zion-zion-zion/CadFlow-Skill"><img alt="skills.sh" src="https://skills.sh/b/zion-zion-zion/CadFlow-Skill"></a>
  <a href="https://github.com/yhz5613813/CadFlow"><img alt="CadFlow 仓库" src="https://img.shields.io/badge/CadFlow-GitHub-181717?logo=github&logoColor=white"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-0F766E"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#内容">内容</a> ·
  <a href="#安装-skill">安装</a> ·
  <a href="#使用">使用</a> ·
  <a href="#维护检查">维护检查</a>
</p>

---

面向 [CadFlow](https://pypi.org/project/cadflow/0.2.0/) 的一份可独立安装
[Agent Skill](https://agentskills.io/specification)。CadFlow 原生 Python API
是唯一建模接口。本仓库不再提供 CAD agent、后端、Viewer 或执行服务。

## 内容

```text
skills/cadflow/
├── SKILL.md                 # 触发条件、环境准备、最小用法
├── agents/openai.yaml       # Codex / ChatGPT 可选展示元数据
├── references/              # API、易错点、测量与导出
└── examples/                # 零件、装配、柔性壳体示例
```

Skill 对应 **CadFlow 0.2.0**。PyPI 当前 wheel：

- Linux x86_64、CPython 3.12（`manylinux_2_31`）
- macOS 12+ arm64、CPython 3.13

元数据里的 Python 范围更宽，但 0.2.0 只发布了这两个 wheel。其他组合安装失败
属于发布包限制。

## 安装 Skill

用 [Skills CLI](https://github.com/vercel-labs/skills) 从 GitHub 安装：

```bash
npx skills add zion-zion-zion/CadFlow-Skill
```

CLI 会发现 `skills/cadflow`，并写入你选中的 agent 的 skill 目录。`-g` 装到用户级，
`-a` 指定 agent，`-y` 跳过确认：

```bash
npx skills add zion-zion-zion/CadFlow-Skill -g -a pi -a claude-code -a codex -y
```

只查看、不安装：`npx skills add zion-zion-zion/CadFlow-Skill --list`。
安装后的 Skill 不得依赖该目录之外的仓库文件。

检索和浏览在 [skills.sh](https://skills.sh)。没有单独投稿入口：目录根据
Skills CLI 对公开 GitHub 仓库的安装记录收录。收录后的页面是
[skills.sh/zion-zion-zion/CadFlow-Skill/cadflow](https://skills.sh/zion-zion-zion/CadFlow-Skill/cadflow)。

本仓库已把 `skills/cadflow` 链接到 `.agents/skills`、`.pi/skills` 和
`.claude/skills`，在此工作目录里 Codex / Pi / Claude Code 可直接加载。

## 使用

向 agent 提出零件、装配或静态柔性壳体需求。它应当：

1. 在隔离环境中执行 `uv pip install cadflow==0.2.0`（或 `pip`）。
2. 编写 `import cadflow as cad` 的普通 Python 程序。
3. 用该环境的解释器运行。
4. 用测量结果核对几何，并用 CadFlow 重新打开导出的 STEP。

```bash
uv venv --python 3.13 .venv     # Linux x86_64 用 3.12
uv pip install --python .venv/bin/python cadflow==0.2.0
.venv/bin/python - <<'PY'
import cadflow as cad
with cad.Model() as model:
    print(cad.__version__, model.box(2, 3, 4).volume)
PY
```

不再需要旧后端、Viewer、额外模型 API Key 或自建执行服务。宿主自己的模型认证
不属于 Skill 的运行依赖。

## 维护检查

```bash
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python cadflow==0.2.0 pytest pyyaml
.venv/bin/python -m pytest
.venv/bin/python skills/cadflow/examples/mounting_plate.py
.venv/bin/python skills/cadflow/examples/hinge_assembly.py
.venv/bin/python skills/cadflow/examples/sleeve_panel.py
npx skills add . --list
```

这些测试只检查分发完整性和示例能否对着发布包跑通，不是用户建模管线。

## 许可证

MIT，见 [LICENSE](LICENSE)。CadFlow 是独立的 PyPI 包。
