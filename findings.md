# Findings & Decisions — 鹅鸭杀轮抽记牌器

## Requirements
- 记录 1-13 号位的身份类型：名牌（已知角色）或随机（未确定角色）
- 名牌位：玩家直接填写确定的角色名
- 随机位：玩家可记录轮抽时看到的 3 个选项，系统辅助推断
- 核心亮点：身份推断 — 根据多位玩家的轮抽信息交叉排除，推算本局不存在的角色
- 纯工具性质，本地使用，无需登录/注册
- 双端发布：微信小程序 + PWA（浏览器离线可用）

## Research Findings

### 鹅鸭杀轮抽模式规则
- 每位玩家按 1-13 号位次轮流选角色
- 每人看到 3 个可选身份
- 可以选择其中一个，也可以不选（随机到白板鹅）
- 最后几个位置的好人可以根据前面玩家的选择和自己的 3 个选项排除法推断
- 示例：最后一人看到「星界、政治家、锁匠」但随机到白板鹅 → 确定这局没有星界、政治家、锁匠

### Rust/WASM 在小程序中的可行性
- 微信小程序已支持加载 WASM 文件
- 有 wx-wasm-bindgen 项目实现 Rust→小程序
- 但实际开发体验差：UI 层必须 WXML/WXSS；Rust 只能跑计算逻辑
- 对记牌器这种 CRUD 场景，Rust WASM 性能优势为零
- 调试复杂、构建链长、Qoder AI 对 Rust 补全不如 TS

### 微信小程序 + PWA 同构方案
- uni-app 是最成熟的小程序+H5 跨端框架
- Vue 3 + TypeScript + Vite 模式，Qoder 支持
- Pinia 状态管理，两端共享 stores/composables
- 小程序端用 uni.setStorageSync，H5 端用 localStorage
- PWA 离线可用：vite-plugin-pwa 生成 Service Worker

## Technical Decisions
| Decision | Rationale |
|----------|-----------|
| uni-app + Vue 3 + TS | 跨平台一套代码；Vue 生态成熟；Qoder 补全最佳 |
| Pinia | Vue 3 官方状态管理；TS 类型完善；uni-app 适配好 |
| UnoCSS | 原子化 CSS；小程序体积友好；uni-app 有预设 |
| 本地 Storage | 无需后端；离线可用；两端 API 统一 |
| vite-plugin-pwa | H5 端自动生成 SW；离线缓存；零运维 |

## Issues Encountered
| Issue | Resolution |
|-------|------------|
| (暂无) | |

## Resources
- 微信小程序 WASM: https://github.com/planet0104/wx-wasm-bindgen
- Rust WASM 生产实践: https://www.nandann.com/blog/rust-wasm-production-2026
- 鹅鸭杀轮抽规则: https://www.9game.cn/eyasha/7380852.html
- uni-app 官方文档: https://uniapp.dcloud.net.cn/

## Visual/Browser Findings
- 鹅鸭杀三大阵营：鹅（Goose）、鸭（Duck）、中立（Neutral）
- S2 赛季新增角色：决斗呆呆鸟、渡鸦
- 手游版便利性高但玩家素质参差
- 核心玩法：社交推理 + 投票淘汰

---
*Update this file after every 2 view/browser/search operations*