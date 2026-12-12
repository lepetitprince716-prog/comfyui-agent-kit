# Privacy

English | [中文](#中文)

This repository is public, and so is every commit in its history. It holds skills, scripts and
tests. It never holds anything that identifies a person, a machine or a network, and it never holds
generated images: they carry the full workflow in their metadata.

Every commit here passes the same two scanners as
[agent-genops](https://github.com/lepetitprince716-prog/agent-genops), where this kit is developed.
Its [PRIVACY.md](https://github.com/lepetitprince716-prog/agent-genops/blob/main/PRIVACY.md)
describes them in full.

- [`tools/privacy_scan.py`](tools/privacy_scan.py) looks for addresses, hostnames, home-directory
  paths, emails, token shapes and image generation metadata, using the rules in
  [`tools/privacy_rules.json`](tools/privacy_rules.json). It prints the rule that fired and where,
  never the matched value.
- [`tools/secret_scan.sh`](tools/secret_scan.sh) runs
  [Betterleaks](https://github.com/betterleaks/betterleaks) to look for keys and tokens.
- The hooks in [`.githooks/`](.githooks) run both on each commit, commit message and push. Turn
  them on once per clone: `git config core.hooksPath .githooks`.
- On GitHub, the Privacy scan workflow runs both over every tracked file and the whole history on
  each push and pull request.

## 中文

这个仓库是公开的，历史里的每个提交也都公开。这里只放技能、脚本和测试，不放任何能认出某个人、某台机器或某个网络的信息，也不放生成的图片：图片的元数据里带着完整的工作流。

这里的每个提交都要过和 [agent-genops](https://github.com/lepetitprince716-prog/agent-genops) 一样的两道扫描，这个技能包就在那边开发。那边的 [PRIVACY.md](https://github.com/lepetitprince716-prog/agent-genops/blob/main/PRIVACY.md) 有完整说明。

- [`tools/privacy_scan.py`](tools/privacy_scan.py) 按 [`tools/privacy_rules.json`](tools/privacy_rules.json) 里的规则查找地址、主机名、用户目录路径、邮箱、像密钥的字符串和图片里的生成信息。它只报哪条规则命中、在哪里，不打印命中的内容。
- [`tools/secret_scan.sh`](tools/secret_scan.sh) 调用 [Betterleaks](https://github.com/betterleaks/betterleaks) 查密钥和令牌。
- [`.githooks/`](.githooks) 里的钩子在每次提交、写提交信息和推送时跑这两道扫描。每个克隆打开一次：`git config core.hooksPath .githooks`。
- 在 GitHub 上，Privacy scan 工作流在每次推送和每个 pull request 上，扫描所有跟踪的文件和整段历史。
