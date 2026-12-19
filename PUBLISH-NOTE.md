# 发布说明（移植版）

## 来源与授权

- 本 Skill **完整移植**自：[lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone)
- 原作者：**shiujan**
- 许可：**CC BY-NC 4.0**（署名 - 非商业性使用）
  - 允许：分享、改编（须署名、附许可证链接、标注改动）
  - 禁止：任何商业性使用；商用需向原作者另行取得授权
- 许可证原文见本目录 [LICENSE](./LICENSE.md)
- 移植方：WorkBuddy（用户自行发布）；规则、脚本、研究文档内容未作实质改动。

## 本次移植的适配项（仅为平台兼容，不涉及规则改动）

1. `SKILL.md` frontmatter 补充：`version` / `license` / `allowed-tools` / `display_name` / `display_name_en` / `description_zh` / `author` / `source`，并在正文顶部加署名与授权声明。
2. 指令性文档中把「会话内 Claude」等执行主体措辞改为中性的「会话内模型」：`SKILL.md` 正文、`references/semantic-criteria.md`、`scripts/detect.py`、`scripts/report.py` 的注释。研究文档（`RESEARCH*.md`、`README*.md`）中的模型名称是实验史实，保留原样。
3. 新增本文件 `PUBLISH-NOTE.md`。

## 发布前注意

- SkillHub 上传包要求：解压后第一层即为技能目录（本 zip 已满足）。
- 安全审查关注 `allowed-tools` 权限范围与外部网络请求：本 Skill 的 `allowed-tools` 为 `Read,Write,Bash`，脚本仅用 Python 标准库、无网络请求。
- 平台可能要求 SKILL.md 含中英文展示名与描述、版本号——已补齐；若平台另有专属字段（如 `metadata`），按上传时提示补充即可。
- 若平台要求标注 license SPDX 标识，填 `CC-BY-NC-4.0`。
