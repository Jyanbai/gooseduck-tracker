# Progress Log — 鹅鸭杀轮抽记牌器

## Session: 2026-04-29

### Phase 1: 需求分析与技术选型
- **Status:** complete
- **Started:** 2026-04-29
- Actions taken:
  - 明确产品定位：鹅鸭杀轮抽模式记牌器
  - 评估 Rust/WASM 方案，结论：不适合记牌器场景
  - 确定技术栈：uni-app + Vue 3 + TypeScript + Pinia + UnoCSS
  - 确定双端目标：微信小程序 + H5 PWA
- Files created/modified:
  - task_plan.md
  - findings.md
  - progress.md

### Phase 2: 架构设计与数据建模
- **Status:** in_progress
- Actions taken:
  - 设计项目目录结构
  - 定义核心数据模型（Player, GameSession, RoleInfo）
  - 规划页面流程（首页→设置→记牌器→推断→历史）
  - 设计推断逻辑框架
- Files created/modified:
  - (规划文件更新中)

## 项目结构设计

```
gooseduck-tracker/
├── src/
│   ├── pages/
│   │   ├── index/          # 首页 - 创建/继续对局
│   │   ├── setup/          # 对局设置（人数、角色池）
│   │   ├── tracker/        # 核心记牌器页面
│   │   ├── deduction/      # 身份推断辅助
│   │   └── history/        # 历史对局
│   ├── components/
│   │   ├── PlayerSlot.vue   # 单个玩家位（1-13号）
│   │   ├── IdentityPicker.vue # 身份选择器
│   │   ├── RoleBadge.vue    # 角色标签（阵营色标）
│   │   └── PositionTrack.vue # 位次追踪条
│   ├── stores/
│   │   ├── game.ts          # 当前对局状态
│   │   ├── roles.ts         # 角色数据库
│   │   └── history.ts       # 历史记录
│   ├── composables/
│   │   ├── useDeduction.ts  # 推断计算逻辑
│   │   └── useGameState.ts  # 对局生命周期
│   ├── utils/
│   │   ├── storage.ts       # 本地存储封装
│   │   └── share.ts          # 分享功能
│   ├── static/
│   │   └── roles/           # 角色图标资源
│   ├── App.vue
│   ├── main.ts
│   ├── manifest.json
│   └── pages.json
├── public/                   # PWA 资源
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

## 核心数据模型

```
Player {
  position: number           // 1-13
  identity: 'famous' | 'random'  // 名牌/随机
  role?: string              // 确定的角色名
  threeOptions?: string[]    // 轮抽看到的3选项
  finalPick?: string         // 最终选择的角色
  notes?: string             // 备注
}

GameSession {
  id: string
  createdAt: number
  playerCount: number        // 5-15
  players: Player[]
  rolePool: string[]         // 启用角色列表
  status: 'drafting' | 'playing' | 'ended'
}

RoleInfo {
  name: string
  faction: 'goose' | 'duck' | 'neutral'
  description: string
}
```

## 推断逻辑设计

- 输入：所有玩家的 3 选项 + 最终选择
- 输出：哪些角色可以确定不在本局
- 核心规则：
  1. 某位玩家随机到白板鹅 → 他的 3 个选项都不在本局
  2. 后选的玩家可根据前面已选角色缩小范围
  3. 交叉排除：多个玩家信息叠加推断
  4. 已被选择的角色 = 确定在本局

## Test Results
| Test | Input | Expected | Actual | Status |
|------|-------|----------|--------|--------|
| (暂无) | | | | |

## Error Log
| Timestamp | Error | Attempt | Resolution |
|-----------|-------|---------|------------|
| (暂无) | | | |

## 5-Question Reboot Check
| Question | Answer |
|----------|--------|
| Where am I? | Phase 2 - 架构设计与数据建模 |
| Where am I going? | Phase 3 项目初始化 → Phase 4 核心开发 → Phase 5 PWA适配 → Phase 6 测试发布 |
| What's the goal? | 鹅鸭杀轮抽记牌器 - 微信小程序 + PWA 双端 |
| What have I learned? | 见 findings.md |
| What have I done? | 技术选型完成，架构设计进行中 |