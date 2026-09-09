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
  <a href="#安装">安装</a> ·
  <a href="#使用">使用</a> ·
  <a href="#运行要求">运行要求</a>
</p>

---

面向 [CadFlow](https://pypi.org/project/cadflow/0.2.0/) 的一份
[Agent Skill](https://agentskills.io/specification)。装好后，向宿主 agent
提出零件、装配或静态柔性壳体需求即可。它会准备 CadFlow，并编写普通 Python。

## 安装

```bash
npx skills add zion-zion-zion/CadFlow-Skill
```

装到当前用户、跳过确认：

```bash
npx skills add zion-zion-zion/CadFlow-Skill -g -y
```

浏览页面：
[skills.sh](https://skills.sh/zion-zion-zion/CadFlow-Skill/cadflow)。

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

## 运行要求

CadFlow **0.2.0** 当前 wheel：

- Linux x86_64、CPython 3.12（`manylinux_2_31`）
- macOS 12+ arm64、CPython 3.13

其他组合安装失败属于发布包限制。

## 许可证

MIT，见 [LICENSE](LICENSE)。CadFlow 是独立的 PyPI 包。
