# HKU PubMed Search Skill

## English

### Overview

This repository contains a Codex skill for accessing HKU Library's customized PubMed route and running structured biomedical literature searches with HKU resolver links.

The skill helps Codex:

- Open HKU Libraries and locate PubMed through HKU e-resources.
- Preserve HKU PubMed resolver parameters: `holding=ihkumlib` and `otool=ihkuhklib`.
- Build more precise PubMed Boolean queries with `AND`, `OR`, parentheses, and field tags.
- Inspect PubMed article pages for `Find@HKUL`, publisher links, DOI links, and free full-text options.
- Stop safely when HKU, NCBI, CAPTCHA, SSO, PIN, password, or 2FA prompts appear.

### Repository Structure

```text
hku-library-pubmed/
  SKILL.md
  agents/
    openai.yaml
  references/
    pubmed-workflow.md
```

### Installation

Copy the skill folder into your Codex skills directory.

On Windows PowerShell:

```powershell
Copy-Item `
  -LiteralPath "hku-library-pubmed" `
  -Destination "$env:USERPROFILE\.codex\skills\hku-library-pubmed" `
  -Recurse
```

On macOS or Linux:

```bash
mkdir -p ~/.codex/skills
cp -R hku-library-pubmed ~/.codex/skills/hku-library-pubmed
```

Restart Codex after installation so the skill is discovered.

### Usage

After restarting Codex, invoke the skill explicitly:

```text
Use $hku-library-pubmed to access HKU Library PubMed and search for papers on AI and spine surgery.
```

The skill's default HKU PubMed entry point is:

```text
https://pubmed.ncbi.nlm.nih.gov/?holding=ihkumlib&otool=ihkuhklib
```

### Safety Notes

This skill does not store HKU credentials, browser cookies, tokens, or private user data.

If login or CAPTCHA appears, the skill instructs Codex to stop and ask the user to complete it.

## 中文

### 概览

本仓库包含一个 Codex skill，用于通过 HKU Library 的定制 PubMed 入口访问 PubMed，并使用 HKU resolver 链接进行结构化生物医学文献检索。

这个 skill 可以帮助 Codex：

- 打开 HKU Libraries，并通过 HKU 电子资源入口定位 PubMed。
- 保留 HKU PubMed resolver 参数：`holding=ihkumlib` 和 `otool=ihkuhklib`。
- 使用 `AND`、`OR`、括号和字段标签构建更精确的 PubMed Boolean 检索式。
- 检查 PubMed 论文页面中的 `Find@HKUL`、出版商链接、DOI 链接和免费全文选项。
- 遇到 HKU、NCBI、CAPTCHA、SSO、PIN、密码或 2FA 提示时安全暂停。

### 仓库结构

```text
hku-library-pubmed/
  SKILL.md
  agents/
    openai.yaml
  references/
    pubmed-workflow.md
```

### 安装方式

将 skill 文件夹复制到你的 Codex skills 目录。

Windows PowerShell 示例：

```powershell
Copy-Item `
  -LiteralPath "hku-library-pubmed" `
  -Destination "$env:USERPROFILE\.codex\skills\hku-library-pubmed" `
  -Recurse
```

macOS 或 Linux 示例：

```bash
mkdir -p ~/.codex/skills
cp -R hku-library-pubmed ~/.codex/skills/hku-library-pubmed
```

安装后请重启 Codex，这样 Codex 才能发现并加载这个 skill。

### 使用方式

重启 Codex 后，可以显式调用这个 skill：

```text
Use $hku-library-pubmed to access HKU Library PubMed and search for papers on AI and spine surgery.
```

这个 skill 使用的默认 HKU PubMed 入口是：

```text
https://pubmed.ncbi.nlm.nih.gov/?holding=ihkumlib&otool=ihkuhklib
```

### 安全说明

这个 skill 不保存 HKU 凭据、浏览器 cookies、令牌或用户隐私数据。

如果出现登录或 CAPTCHA，这个 skill 会要求 Codex 停下来，并让用户自行完成。
