# CHQ Chem AI PoC · 化工行业 AI 落地 PoC 方案资料集 v1.0

> 面向立项与评审阶段的成套静态方案：13 册工程文档 + 6 张回传表单 + KPI 看板原型 + 17 页路演预览图集 + 附录。
> 数据为口径示例值，开工前须以甲方真实数据复核；PoC / 立项阶段材料，非可上线生产系统。

## 目录结构

```
web-public/
├─ index.html              # 口令门入口
├─ main.html                # 资料总览（卡片导航）
├─ dashboard.html           # KPI 看板静态原型
├─ docs/                    # 13 技术分册 + 6 表单（ASCII 文件名）
│  ├─ 00-readme.html … 12-impact.html
│  ├─ f1-confirmation.html … f6-signoff.html
│  └─ assets/common.css
├─ deck/                    # 路演预览图集（17 PNG + index.html）
├─ appendix/
│  ├─ boundary.html          # 边界、免责、未决项
│  ├─ glossary.html         # 术语表
│  └─ sources.html          # 公开标准与依据台账
├─ assets/
│  ├─ css/site.css          # 深色高端母版
│  ├─ js/auth.js · nav.js
│  └─ img/                  # 深色背景大图
├─ README.md
└─ .nojekyll
```

## 本地预览

静态站点，无构建链。浏览器打开 `index.html`，或起任意静态服务：

```
python -m http.server 8090
```

## 口令门

- 前端演示门（SHA-256 校验，不存明文口令），非生产鉴权，不挡源码读取。
- 门账号与既有 CHQ 门户统一；凭据见内部备忘台账，不写入本仓。

## 脱敏口径（web-public）

- 不含客户真名、品牌名、内部 Windows 路径、会议时分戳、密钥字样、账号与邮箱。
- 被部署对象统一称「化工行业 / 甲方」；署名中性化为 CHQ，作者署名 Richard Chen。
- 公开版仅保留可核实的公开标准族与中性技术判断；表单数据仅存填写人本机浏览器。

## 内容分区

- **方案基线**：拓扑、版本、阈值、表结构、排期为行业工程建议，落地前须工艺 / 安全 / 自动化 / IT / 法务五方会审。
- **示例数据**：KPI 基线与改善幅度为口径示例值，非甲方生产数据。
- **安全红线**：SIS 只读不写；AI 出初稿、持证人员签署；数据不出甲方机房。

## 版权

Copyright © 2026 CHQ Company. All rights reserved.
Author & Principal Architect: Richard Chen
