# lark-base-field-sync

飞书 Base 子表字段同步插件的公开静态发布仓。

这个仓库只承接编译后的静态产物，不包含源码开发目录。GitHub Pages 推荐发布目录为 `docs/`，同时保留一份同内容的 `dist/` 方便服务器或本地静态部署。

## 目录结构

```text
lark-base-field-sync/
├── docs/          # GitHub Pages 发布目录
│   ├── index.html
│   ├── assets/
│   └── favicon.ico
├── dist/          # 与 docs/ 同步的部署副本
│   ├── index.html
│   ├── assets/
│   └── favicon.ico
├── .gitignore
└── README.md
```

## GitHub Pages

推荐配置：

- Branch: `main`
- Folder: `/docs`

发布后访问地址示例：

```text
https://<github-user>.github.io/lark-base-field-sync/
```

页面入口就是站点根路径 `/`，打开后直接进入字段同步工具。

## 更新方式

这个仓库不直接修改业务代码。推荐更新流程：

1. 在字段同步插件的开发目录完成功能修改。
2. 重新构建开发项目，得到最新 `dist/`。
3. 用新的 `dist/` 全量覆盖本仓库的 `docs/` 和 `dist/`。
4. 提交并推送本仓库，触发 GitHub Pages 更新。

## 本地预览

任意静态服务器都可以直接预览：

```bash
npx serve docs -p 8080
```

或者把 `dist/` 直接交给 Nginx、Caddy、对象存储静态托管使用。

## 约束

- `docs/` 与 `dist/` 内容必须保持一致。
- 资源路径必须保持相对路径。
- 本仓库默认不承诺源码可开发，只承诺静态页面可访问。
