# AiCode 插件仓库

这里集中收录 AiCode 插件项目。每个插件以独立 Git 仓库维护，并通过 Git 子模块挂载到本仓库，插件自己的版本历史与 GitHub Releases 保留在对应子仓库中。

## 当前插件

| 插件 | 目录 | 说明 |
| --- | --- | --- |
| 米游桌宠 | [`miyou-pet`](https://github.com/mo-557520/aicode-miyou-pet) | AiCode 悬浮桌宠插件；源码、版本标签与 Releases 均在独立仓库维护。 |

## 克隆

请递归克隆以同时获取插件子模块：

```bash
git clone --recurse-submodules https://github.com/mo-557520/Aicode-.git
```

如果已经克隆了本仓库，可初始化并更新子模块：

```bash
git submodule update --init --recursive
```

## 更新插件

在本仓库目录执行：

```bash
git submodule update --remote miyou-pet
```

此命令会更新子模块工作树；如需固定新的插件版本，在本仓库提交子模块指针变更。插件发布版本与下载资产请查看各插件独立仓库的 Releases 页面。
