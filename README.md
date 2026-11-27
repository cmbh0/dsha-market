# DSHA 插件市场（索引）

这个仓库只做一件事：给 [DSHA](https://github.com/cmbh0/DshAengt) 的「插件市场」提供一份索引。

```
index.json                  ← 应用拉取的就是它
packages/<id>.zip           ← 每个插件一个包，顶层是 <id>/SKILL.md
```

应用里的默认索引走 jsDelivr（国内可达）：

```
https://cdn.jsdelivr.net/gh/cmbh0/dsha-market@main/index.json
```

GitHub 原生地址同样可用，只是部分网络下会更慢：

```
https://raw.githubusercontent.com/cmbh0/dsha-market/main/index.json
```

> jsDelivr 对 `@main` 有十几分钟到十几小时的缓存。刚推的改动没出现，等一下再刷新。

## 索引格式

```json
{
  "schema": 1,
  "name": "DSHA 精选",
  "plugins": [
    {
      "id": "code-review",
      "name": "代码评审",
      "description": "一句话说清这个插件干什么",
      "version": "1.0.0",
      "author": "cmbh0",
      "kind": "skill",
      "url": "https://.../packages/code-review.zip",
      "homepage": "https://...",
      "tags": ["开发"]
    }
  ]
}
```

- `id` 必须匹配 `[a-z0-9][a-z0-9_-]{0,63}`，它就是装好后的目录名。
- `kind` 目前只支持 `skill`；`mcp` 会在应用里标成「需手动配置」，不提供一键安装。
- `url` 必须是 **https** 直链，返回一个 zip，压缩包**顶层**是 `<id>/SKILL.md`。

## 自己建一份

这个格式没有任何后门或签名校验，谁都能维护一份：把它放到 GitHub Pages、
Gitee raw、自己的 nginx 上，然后在应用里「插件市场 → 索引地址 → 更换」填上即可。
