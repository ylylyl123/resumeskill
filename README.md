# resumeskill

一个可公开分发的中文简历自动化 Skill。

它基于：

- 基础简历 Markdown
- 目标岗位 JD

自动完成：

- 岗位关键词提炼
- STAR + 量化 bullet 改写
- 中文 LaTeX 简历生成
- 中文网页简历生成
- 岗位调研与校准报告生成

## 仓库结构

```text
skills/中文简历技能/
  SKILL.md
  agents/openai.yaml
  参考/
  素材/样例/
  脚本/
  输出/最终版/
```

## 快速开始

1. 准备基础简历 Markdown 和目标岗位 JD 文本。
2. 进入仓库根目录。
3. 执行：

```bash
python3 skills/中文简历技能/脚本/生成简历流程.py \
  --base-resume skills/中文简历技能/素材/样例/雷军_基础简历样例.md \
  --jd-file skills/中文简历技能/素材/样例/岗位JD样例.txt \
  --out-dir skills/中文简历技能/输出/最终版 \
  --target-role "金融管培生"
```

如果你只有 Word 简历：

```bash
bash skills/中文简历技能/脚本/Word转Markdown.sh 简历.docx 简历.md
```

## 环境要求

- `python3`
- `latexmk` + XeLaTeX
- `pandoc`（仅 Word 转 Markdown 时需要）

未安装 `latexmk` 时，脚本仍会生成 `json`、`tex`、`html` 和 `md`，只是跳过 PDF 编译。

## 说明

- 仓库里的演示内容使用教学样例数据，不包含你的真实个人信息。
- `输出/最终版/` 保留的是安全演示产物，方便粉丝先看效果再替换自己的内容。
