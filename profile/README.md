# RIPPLEAP™

Every ripple sparks your leap

本页面提供 `Rippleap` 组织下各个项目仓库的定位说明与协同入口。内部完整架构蓝图、运维细节与业务规则文档均保存在私有主仓库中。

## 仓库与系统地图

| 仓库 | 可见性 | 定位与职责 | 状态 |
| --- | --- | --- | --- |
| [Rippleap/rippleap](https://github.com/Rippleap/rippleap) | 私有 | 主业务 TypeScript 单一代码大仓（monorepo）：包含共享类型契约（`packages/shared`）、统一业务服务端（`packages/server`）、同源双形态管理端（`apps/admin`：Tauri 2 桌面客户端与响应式移动管理网页）以及微信小程序（`apps/miniprogram`） | 活跃（新建框架） |
| [Rippleap/ContentWatcher](https://github.com/Rippleap/ContentWatcher) | 私有 | Python 多站点海外品牌商品目录采集与补货探测服务，向外提供只读 `/api/v1/*` 目录接口 | 活跃 |
| [Rippleap/homepage](https://github.com/Rippleap/homepage) | 私有 | `www.rippleap.com` 品牌官网，近期保持静态展示，远期演进为会员中心与网页独立商城 | 活跃 |
| [Rippleap/swim-card-bot](https://github.com/Rippleap/swim-card-bot) | 私有 | 早期打卡、泳衣库与商城初版仓库 | 迁移过渡期（切换后归档） |
| [Rippleap/ShoppingList](https://github.com/Rippleap/ShoppingList) | 私有 | 早期 macOS 采购与囤货记账桌面客户端 | 迁移过渡期（切换后归档） |

## 协同与文档入口

- **全局研发与运营看板**：[GitHub Project #1](https://github.com/orgs/Rippleap/projects/1)（组织成员可见，统一跟踪各业务仓库的任务、负责人和阻塞依赖）。
- **内部完整架构蓝图**：[Rippleap/rippleap/docs/architecture.md](https://github.com/Rippleap/rippleap/blob/main/docs/architecture.md)（仅组织成员可见）。
- **双人协同约定**：研发待办 Issue 建在对应业务代码仓库中，便于提交合并请求（PR，Pull Request）时自动关联和关闭；本 `.github` 仓库已关闭 Issues 功能。凡涉及消费者体验、运费售后规则或运营分工边界的事项，均在主业务仓建单并 `@Cloudiiink`、`@hazy-drip` 共同确认。
