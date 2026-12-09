# my-blog

Moyu 的个人项目档案：把复杂的贸易业务做成可运行、可验收的软件。

线上页面：<https://moyunoob.github.io/my-blog/>

## 项目

- **Nexus Agent TradeOps** — AI 外贸运营工作台，覆盖线索、邮件、全球市场、自动任务、资产与员工控制台。
- **车贸司南** — 汽车外贸购车与垫资小程序，客户 / 官方 / 资方三种业务投影，主工单与独立融资案。

## 结构

```text
index.html                    单文件个人项目展示页（图片内嵌）
demos/nexus-agent.html        Nexus Agent 完整交互演示
demos/chemao-sinan.html       车贸司南 UI V3 三端交互演示
```

## 本地打开

直接双击 `index.html`，或从仓库根目录运行：

```bash
python3 -m http.server 8080
```

然后访问 <http://127.0.0.1:8080/>。完整演示位于 `demos/`，请与首页一起保留。

GitHub Pages 已配置为从 `main` 分支根目录自动发布；推送到 `main` 后会自动重新构建。

## 说明

页面与演示中的客户、订单、金额和指标均为样例数据，不连接生产或开发数据库，也不包含真实账号、授权码或客户隐私信息。
