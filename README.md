> **飞跃网关已搬家 / FeiYue Gateway has moved** · [下载 v2.1.0 / Download v2.1.0](https://github.com/NovaFeiYue/feiyue-gateway/releases/tag/v2.1.0) · Docker `novafeiyue/gateway` · [升级前请备份 / Back up before upgrading](https://novafeiyue.github.io/gateway/docs/upgrade/)

# emby-gateway-doc

Feiyue Emby Gateway（飞跃 Emby 网关）的官网与文档站，使用 VitePress 构建。

> 文档已迁移到 https://novafeiyue.github.io/gateway/ 。这里只发布跳转页，旧地址和新地址的对照在 `docs/.vitepress/config.ts` 的 `redirects` 中。`docs/` 里的正文不再更新，也不会发布。

站点地址：https://gateway-doc.henhendeaini.com/

## 本地开发

```bash
npm ci
npm run docs:dev      # 本地预览，改动实时生效
npm run docs:build    # 构建到 docs/.vitepress/dist
npm run docs:preview  # 预览构建产物
```

推送到 `main` 后由 GitHub Actions 自动构建并发布到 GitHub Pages。

## 目录

- `docs/index.md`：官网首页，内容在 `docs/.vitepress/theme/components/home/HomePage.vue`
- `docs/guide/`、`docs/ops/`、`docs/reference/`：文档正文，侧栏在 `docs/.vitepress/config.ts`
- `docs/public/shots/`：管理界面截图，每张都有 `*.light.webp` 与 `*.dark.webp` 两版，文中用 `<Shot name="..." />` 引用
- 所有旧地址都在 `config.ts` 的 `redirects` 中登记，构建时自动生成跳转页，盖掉原来的正文
