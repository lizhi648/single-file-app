# single-file-app

A Qoder skill for building premium, minimalist **single-file HTML apps**: one `.html`, zero dependencies, dual light/dark theme, durable local persistence, silent degradation with toast feedback.

构建高级感单文件网页应用：一个 HTML 文件、零依赖、双击即用、双主题、本地持久化、静默降级 + toast 反馈。设计系统提炼自一个实际迭代了 7 个数据版本的生产力应用（DayDuck）。

## What's inside

- **Tested starter skeleton** (`assets/starter.html`) — theme cycling (auto/day/night), namespaced localStorage with schema versioning, multi-tab sync, toast with undo, XSS-safe rendering, mobile-first layout
- **Design system reference** — complete warm-paper light + night token sets, typography stacks, paper-noise overlay, component contracts, playfulness budget
- **Data & error reference** — quota handling with purge-and-retry, schema migration, BroadcastChannel sync, IndexedDB blob storage with capped base64 fallback, orphan cleanup, toast/undo contracts

## Install

Copy the `single-file-app/` folder (the one containing `SKILL.md`) into your skills directory:

- User-level: `~/.qoder-cn/skills/single-file-app/` (Windows: `C:\Users\<you>\.qoder-cn\skills\`)
- Project-level: `<project>/.qoder/skills/single-file-app/`

Then restart the session or run `/skills reload`.

## Usage

Trigger with `/single-file-app`, or say things like:

- "帮我做一个单文件的记账小工具，双击就能用"
- "Build me an offline habit tracker as one HTML file"
- "用 DayDuck 那种暖纸风格做个读书清单"

## Structure

```
single-file-app/
├── SKILL.md                      # hard rules + workflow
├── references/
│   ├── design-system.md          # tokens, typography, components
│   └── data-and-errors.md        # persistence, migration, quota, sync
└── assets/
    └── starter.html              # tested working skeleton
```

## License

MIT