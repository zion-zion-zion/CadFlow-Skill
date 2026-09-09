<p align="center">
  <img src="docs/assets/cadflow-logo.png" width="168" alt="CadFlow logo">
</p>

<h1 align="center">CadFlow Skill</h1>

<p align="center">
  <strong>A self-contained Agent Skill for CadFlow</strong>
</p>

<p align="center">
  Install with <code>npx skills add</code> into Codex, Pi, Claude Code, or
  any agent the Skills CLI supports. The host then prepares CadFlow and
  writes ordinary Python.
</p>

<p align="center">
  <sub>Developed by</sub><br>
  <img src="docs/assets/coserve-ai-logo.png" width="220" alt="Coserve AI">
</p>

<p align="center">
  <a href="https://www.python.org/"><img alt="Python 3.12 / 3.13" src="https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white"></a>
  <a href="https://pypi.org/project/cadflow/0.2.0/"><img alt="CadFlow 0.2.0" src="https://img.shields.io/badge/CadFlow-0.2.0-2563EB"></a>
  <img alt="Platforms Linux x86-64 and macOS arm64" src="https://img.shields.io/badge/Platforms-Linux%20x86--64%20%7C%20macOS%20arm64-555555">
  <a href="https://agentskills.io/specification"><img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Specification-7C3AED"></a>
  <a href="https://skills.sh/zion-zion-zion/CadFlow-Skill"><img alt="skills.sh" src="https://skills.sh/b/zion-zion-zion/CadFlow-Skill"></a>
  <a href="https://github.com/yhz5613813/CadFlow"><img alt="CadFlow repository" src="https://img.shields.io/badge/CadFlow-GitHub-181717?logo=github&logoColor=white"></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-0F766E"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="#requirements">Requirements</a>
</p>

---

An [Agent Skill](https://agentskills.io/specification) for modeling CAD
geometry with [CadFlow](https://pypi.org/project/cadflow/0.2.0/). After
install, ask the host agent to model a part, assembly, or static flexible
shell. It prepares CadFlow and writes ordinary Python.

## Install

```bash
npx skills add zion-zion-zion/CadFlow-Skill
```

Install for the current user, without prompts:

```bash
npx skills add zion-zion-zion/CadFlow-Skill -g -y
```

Browse the skill at
[skills.sh](https://skills.sh/zion-zion-zion/CadFlow-Skill/cadflow).

## Use it

Ask the agent to model a part or assembly. It should:

1. Create an isolated venv and `uv pip install cadflow==0.2.0` (or `pip`).
2. Write a Python program that uses `import cadflow as cad`.
3. Run that program with the venv interpreter.
4. Validate measurements and reopen exported STEP.

Example environment check:

```bash
uv venv --python 3.13 .venv     # 3.12 on Linux x86_64
uv pip install --python .venv/bin/python cadflow==0.2.0
.venv/bin/python - <<'PY'
import cadflow as cad
with cad.Model() as model:
    print(cad.__version__, model.box(2, 3, 4).volume)
PY
```

## Requirements

CadFlow **0.2.0** wheels:

- CPython 3.12 on Linux x86_64 (`manylinux_2_31`)
- CPython 3.13 on macOS 12+ arm64

Installer errors on other platforms are package-publish limits.

## License

MIT. See [LICENSE](LICENSE). CadFlow is a separate PyPI package with its own
license.
