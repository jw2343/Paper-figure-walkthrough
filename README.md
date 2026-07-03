# paper-figure-walkthrough

Biomedical paper figure-by-figure walkthrough skill for Codex.

## 用途

该 Skill 用于把生物医学论文整理成中文为主、逐图解读的阅读笔记。适合处理 PDF、单细胞/空间转录组、组学分析和疾病机制类文章。

## 输出特点

- 按论文 Figure 顺序梳理证据链。
- 数据来源表写清楚样本对象、分析方法和具体用途。
- 专业英文术语首次出现时添加中文注释。
- 保留关键英文术语、基因名、细胞类型、通路名和数据集编号。

## 安装

复制整个 `paper-figure-walkthrough` 文件夹到 Codex skills 目录：

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\paper-figure-walkthrough"
```

## 文件

- `SKILL.md`: Skill 主说明文件。
- `agents/openai.yaml`: Codex UI 元信息。
