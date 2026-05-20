# crossopt-frontend-pc

> CrossOpt PC 前端（Vue 3 + Vite + Element Plus）
> 对标 PDF 章节：4.2.3 #1、#2
> 上游文档：[CrossOpt/docs/03-总体架构设计.md § 3.1](https://github.com/mli2025/CrossOpt/blob/main/docs/03-%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1.md)

---

## 一、本仓库定位

PC Web 端 monorepo，包含两个 SPA：

| 子应用 | 用途 | 用户 | 路径 |
|---|---|---|---|
| trade | 交易前端 | 投资者 | `apps/trade/` |
| admin | 管理后台 | 平台运维人员 | `apps/admin/`（基于若依 RuoYi-Vue3 骨架） |

共享代码在 `packages/`：

- `packages/shared`：通用组件、工具
- `packages/api-client`：由 contracts 自动生成的 TS 类型与 axios 客户端
- `packages/ui-theme`：Element Plus 主题、设计变量

---

## 二、目录结构

```
crossopt-frontend-pc/
├── pnpm-workspace.yaml
├── package.json
├── apps/
│   ├── trade/                # 交易前端
│   │   ├── src/
│   │   │   ├── pages/
│   │   │   ├── components/
│   │   │   ├── stores/
│   │   │   ├── api/
│   │   │   ├── router/
│   │   │   ├── utils/
│   │   │   └── main.ts
│   │   ├── vite.config.ts
│   │   ├── tsconfig.json
│   │   └── package.json
│   └── admin/                # 管理后台（基于若依-Vue3 骨架定制）
│       ├── src/
│       ├── vite.config.ts
│       ├── tsconfig.json
│       └── package.json
├── packages/
│   ├── shared/
│   ├── api-client/
│   └── ui-theme/
├── docs/
│   └── 对标说明.md
├── .github/workflows/
├── .editorconfig
├── .eslintrc.cjs
├── .prettierrc
├── tsconfig.base.json
└── README.md
```

---

## 三、技术栈

锁定版本详见上游 [04-技术栈锁定清单 第 3.1 节](https://github.com/mli2025/CrossOpt/blob/main/docs/04-%E6%8A%80%E6%9C%AF%E6%A0%88%E9%94%81%E5%AE%9A%E6%B8%85%E5%8D%95.md)。

- Node 20 LTS
- pnpm 8
- Vue 3.4
- Vite 5
- TypeScript 5.3
- Pinia 2.1
- Vue Router 4.3
- Element Plus 2.6
- axios 1.6
- ECharts 5.5
- lightweight-charts 4.1（K 线，见 ADR-005）
- dayjs 1.11
- 基础骨架：RuoYi-Vue3 3.8（仅 admin 子应用）

---

## 四、开发与构建

```
pnpm install
pnpm -F trade dev       # 启动交易前端
pnpm -F admin dev       # 启动管理后台
pnpm -F trade build
pnpm -F admin build
```

---

## 五、上游文档对应

- [03-总体架构设计 § 3.1](https://github.com/mli2025/CrossOpt/blob/main/docs/03-%E6%80%BB%E4%BD%93%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1.md)
- [04-技术栈锁定清单 § 3.1](https://github.com/mli2025/CrossOpt/blob/main/docs/04-%E6%8A%80%E6%9C%AF%E6%A0%88%E9%94%81%E5%AE%9A%E6%B8%85%E5%8D%95.md)
- [ADR-004 后台基于若依](https://github.com/mli2025/CrossOpt/blob/main/docs/adr/ADR-004-%E5%90%8E%E5%8F%B0%E7%AE%A1%E7%90%86%E5%9F%BA%E4%BA%8E%E8%8B%A5%E4%BE%9D%E9%AA%A8%E6%9E%B6.md)
- [ADR-005 K 线 lightweight-charts](https://github.com/mli2025/CrossOpt/blob/main/docs/adr/ADR-005-K%E7%BA%BF%E9%87%87%E7%94%A8lightweight-charts.md)
