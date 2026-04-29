# Task Plan: 鹅鸭杀轮抽记牌器（微信小程序 + PWA）

## Goal
开发一个鹅鸭杀（Goose Goose Duck）轮抽模式记牌器，支持玩家记录 1-13 号位的名牌/随机身份信息，并提供身份推断辅助功能，同时以微信小程序 + PWA 双端发布。

## Current Phase
Phase 2

## Phases

### Phase 1: 需求分析与技术选型
- [x] 明确核心功能：轮抽模式记牌 + 身份推断
- [x] 评估语言选型（Rust vs TypeScript）
- [x] 确定技术栈：uni-app + Vue 3 + TypeScript
- [x] 明确双端目标：微信小程序 + H5 PWA
- **Status:** complete

### Phase 2: 架构设计与数据建模
- [ ] 细化角色数据库（鹅阵营/鸭阵营/中立阵营完整角色列表）
- [ ] 完善数据模型（Player, GameSession, RoleInfo）
- [ ] 设计推断算法逻辑（交叉排除）
- [ ] 确定页面流程与交互细节
- [ ] 设计本地存储方案
- **Status:** in_progress

### Phase 3: 项目初始化与骨架搭建
- [ ] 使用 Qoder IDE 创建 uni-app (Vue 3 + TS) 项目
- [ ] 配置 Vite + UnoCSS + Pinia
- [ ] 搭建基础项目结构（pages, components, stores, composables）
- [ ] 配置小程序 manifest 和页面路由
- [ ] 配置 PWA (vite-plugin-pwa)
- **Status:** pending

### Phase 4: 核心功能开发
- [ ] 实现首页（创建/继续对局）
- [ ] 实现对局设置页（人数、角色池）
- [ ] 实现核心记牌器页面（1-13 号位卡片）
- [ ] 实现身份推断逻辑（useDeduction.ts）
- [ ] 实现推断结果展示页
- **Status:** pending

### Phase 5: PWA 适配与优化
- [ ] H5 端 PWA 配置（manifest, service worker）
- [ ] 离线缓存策略
- [ ] 两端样式适配
- [ ] 分享功能（小程序卡片分享 + PWA 复制链接）
- **Status:** pending

### Phase 6: 测试与发布
- [ ] 微信开发者工具测试
- [ ] 浏览器 PWA 测试
- [ ] 性能优化与体验调整
- [ ] 微信小程序提交审核
- [ ] PWA 部署到 VPS（Nginx + SSL）
- **Status:** pending

## Key Questions — 已解答
1. ~~角色数据库是否需要区分手游版和 PC 版？~~ → 仅手游版
2. ~~推断规则是否只有「最后选的人 3 选项排除」？~~ → Maybe，需进一步研究，先实现基础规则再迭代
3. ~~是否需要多人协作？~~ → 不需要，纯本地单机工具
4. ~~是否需要暗色主题？~~ → 需要
5. ~~角色数据来源？~~ → 硬编码在前端（纯离线工具，不需动态获取）

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| TypeScript + Vue 3 (uni-app) | 跨平台一套代码覆盖小程序+PWA；生态成熟；Qoder AI 补全支持好 |
| 不用 Rust/WASM | 记牌器是 CRUD+状态管理场景，无计算密集需求；Rust WASM 的 interop 和调试成本远超收益 |
| Pinia 做状态管理 | Vue 3 官方推荐，TypeScript 支持好，uni-app 适配完善 |
| UnoCSS 原子化样式 | 小体积、灵活、uni-app 有官方预设 |
| 本地 Storage 持久化 | 无需后端；离线可用；两端 API 统一 |
| 无后端架构 | 降低开发和运维成本，纯前端工具足够 |
| 暗色主题 | 默认暗色主题，更适合游戏辅助工具场景 |
| 纯手游角色数据库 | 仅覆盖鹅鸭杀手游版角色，不区分 PC 版 |
| 硬编码角色数据 | 纯离线工具，角色列表前端内置，随版本更新即可 |

## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| (暂无) | | |

## Notes
- 项目目录: /opt/gooseduck-tracker/
- 开发工具: Qoder IDE
- 目标平台: 微信小程序 + H5 PWA
- 鹅鸭杀轮抽模式核心机制：每人看到 3 个可选身份，按位次依次选择；最后选的人可根据排除法推断本局不存在的角色