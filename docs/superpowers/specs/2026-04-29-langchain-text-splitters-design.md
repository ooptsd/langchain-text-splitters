# langchain-text-splitters 独立项目设计

## 概述

将 `langchain-ai/langchain` 仓库中的 `libs/text-splitters` 部分提取为独立项目。

## 项目信息

- **项目名**: `langchain-text-splitters`
- **包名**: `langchain_text_splitters`
- **版本起点**: `0.1.0`
- **独立发布时间**: 2026-04-29

## 项目结构

```
langchain-text-splitters/
├── README.md
├── pyproject.toml          # 版本 0.1.0，依赖 langchain-core
├── Makefile                # 测试、lint、类型检查命令
├── langchain_text_splitters/
│   ├── __init__.py
│   ├── base.py
│   ├── character.py
│   ├── html.py
│   ├── json.py
│   ├── jsx.py
│   ├── konlpy.py
│   ├── latex.py
│   ├── markdown.py
│   ├── nltk.py
│   ├── python.py
│   ├── sentence_transformers.py
│   ├── spacy.py
│   └── xsl/
│       └── converting_to_header.xslt
├── tests/
│   ├── unit_tests/
│   └── integration_tests/
└── .github/workflows/
    ├── _test.yml           # 测试
    ├── _lint.yml           # lint
    └── _release.yml        # 发布到 PyPI
```

## 关键决策

| 项目 | 决策 |
|------|------|
| 包名 | 保持 `langchain_text_splitters` |
| 依赖 | 保留 `langchain-core` 依赖 |
| 版本 | 从 `0.1.0` 全新开始 |
| Git 历史 | 不继承，从空白开始 |
| CI/CD | 完整 GitHub Actions (测试 + PyPI 发布) |

## 提取步骤

1. 克隆 LangChain 仓库
2. 复制 `libs/text-splitters` 目录
3. 删除 Git 历史
4. 修改 `pyproject.toml` 版本为 `0.1.0`
5. 配置 GitHub Actions workflow
6. 提交到本地 git

## 验证清单

- [ ] 所有源代码文件已复制
- [ ] pyproject.toml 版本已更新
- [ ] Makefile 可用
- [ ] 测试可通过 `make test`
- [ ] GitHub Actions 配置完整
