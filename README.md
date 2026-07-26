# gzh-rewrite-skill · 公众号选题改写工作流

一个 [Claude Code](https://claude.com/claude-code) skill:把一篇源文章 / 知乎回答 / 帖子改写成某个**公众号口吻**的分享稿。

## 它做什么

输入一段源文(正文或链接)+ 目标公众号口吻,它会:

1. 提取源文的**核心观点**与**案例**(拆成两张清单)
2. **联网补充**真实数据 / 新案例(带出处,默认开启)
3. **重搭论证结构与语言**,换成目标公众号的说话位置
4. 案例用自己的话复述,不照抄受版权源文的长引文
5. 用 [`renwei-writing`](https://github.com/orange2ai/renwei-writing) skill **过检去 AI 味**(硬门,成稿必过)
6. 产出:成稿 + 改动说明 + 来源清单

## 触发词

`公众号改写`、`洗稿改写`、`选题改写`、`以某某口吻重写`、`改成分享稿`、`公众号选题`

**NOT FOR**:从零原创(无源文)的选题、单纯润色你自己写的文字、逐句翻译、事实核查。

## 安装

把 `gongzhonghao-rewrite/` 目录放进你的 Claude skills 目录:

```bash
# 个人级
git clone https://github.com/lumoshuang-droid/gzh-rewrite-skill.git
cp -r gzh-rewrite-skill/gongzhonghao-rewrite ~/.claude/skills/
```

Windows(PowerShell):

```powershell
git clone https://github.com/lumoshuang-droid/gzh-rewrite-skill.git
Copy-Item -Recurse gzh-rewrite-skill\gongzhonghao-rewrite "$env:USERPROFILE\.claude\skills\"
```

## 依赖

第 5 步会调用 `renwei-writing` skill。请先安装它:<https://github.com/orange2ai/renwei-writing>

## 用法示例

> 把这篇改成我们二手平台公众号的稿子:[粘贴源文或链接]

skill 会自动触发,跑完整个流程并交付成稿。
