# Design System / 设计系统

Warm-paper minimalism with a night mode. Token architecture is mandatory; exact hues may adapt to the product mood. Restraint rules are not optional.

## Color Tokens

Light (default, `data-theme="day"`):

```css
:root{
  --bg:#FAF8F2; --bg2:#F3EFE5; --surface:#FFFFFF; --surface2:#FBF9F4;
  --ink:#2A2620; --ink2:#6B6459; --ink3:#9B9385;
  --line:rgba(42,38,32,.09); --line2:rgba(42,38,32,.16);
  --amber:#E8A33D; --amber-deep:#C77F1A; --amber-soft:#F6E3C2; --amber-glow:rgba(232,163,61,.28);
  --blue:#3E6B8E; --blue-soft:#DCE7EE;
  --red:#C4553B; --red-soft:#F3DDD5;
  --green:#7A9B6D; --green-soft:#E2EADB;
  --done:#5FA777;
  --scrim:rgba(30,26,20,.38);
  --shadow:0 1px 2px rgba(42,38,32,.05),0 6px 24px -8px rgba(42,38,32,.12);
  --shadow-lg:0 4px 12px rgba(42,38,32,.08),0 24px 64px -16px rgba(42,38,32,.24);
  --r:12px; --r-sm:8px;
  --serif:Georgia,"Songti SC","STSong","SimSun",serif;
  --mono:"SF Mono","Cascadia Code",Consolas,"Courier New",monospace;
  --sans:-apple-system,BlinkMacSystemFont,"PingFang SC","HarmonyOS Sans SC","MiSans","Microsoft YaHei",sans-serif;
  --topbar-h:58px;
}
```

Night (`[data-theme="night"]` overrides — note soft variants become dark tints, not pastels):

```css
[data-theme="night"]{
  --bg:#17181D; --bg2:#1E2026; --surface:#23252C; --surface2:#282A32;
  --ink:#EDE8DC; --ink2:#A8A294; --ink3:#6E6A5F;
  --line:rgba(237,232,220,.09); --line2:rgba(237,232,220,.18);
  --amber:#F0B45C; --amber-deep:#D99A35; --amber-soft:#3A3222; --amber-glow:rgba(240,180,92,.22);
  --blue:#7FA8C9; --blue-soft:#25313C;
  --red:#D97B60; --red-soft:#3B2A24;
  --green:#9DBB8F; --green-soft:#2A3326;
  --done:#7CC494;
  --scrim:rgba(8,8,12,.6);
  --shadow:0 1px 2px rgba(0,0,0,.3),0 6px 24px -8px rgba(0,0,0,.5);
  --shadow-lg:0 4px 12px rgba(0,0,0,.4),0 24px 64px -16px rgba(0,0,0,.65);
}
```

Rules:
- Three ink levels: primary text `--ink`, secondary `--ink2`, placeholder/meta `--ink3`. Never pure black/white text.
- Borders are alpha lines (`--line` hairline, `--line2` emphasis), not solid grays.
- Semantic colors come in pairs: full (`--red`) for icons/text, soft (`--red-soft`) for chip backgrounds. Status toasts use these pairs.
- One accent hue family (default amber). Blue/red/green are semantic only, not decoration.
- Theme transition: `transition:background .4s ease,color .4s ease` on body.

## Typography & Base

- Body: `--sans`, 14px, line-height 1.6, `-webkit-font-smoothing:antialiased`.
- Display/headings and hero numbers: `--serif`. Data/timestamps/counters: `--mono`.
- `::selection{background:var(--amber-soft);color:var(--ink)}`.
- Custom scrollbar: 8px, transparent track, thumb `color-mix(in srgb,var(--amber) 38%,transparent)` with content-box clip.

## Paper Noise Overlay

Fixed, pointer-events:none, z-index 0; SVG fractalNoise data URI at ~3.5% alpha; opacity .5 day / .7 night:

```css
body::before{
  content:""; position:fixed; inset:0; pointer-events:none; z-index:0; opacity:.5;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='140' height='140'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/%3E%3CfeColorMatrix values='0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .035 0'/%3E%3C/filter%3E%3Crect width='140' height='140' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

## Layout

- Topbar height `--topbar-h` (58px), sticky, `--surface` with hairline bottom border.
- Content column max-width ~720–880px, centered, generous vertical rhythm (24–32px between blocks).
- Mobile: single column, bottom action bar or FAB; respect `env(safe-area-inset-bottom)`.
- Cards: `--surface`, `--r`, `--shadow`, 1px `--line` border; hover lifts to `--shadow-lg` sparingly.

## Component Contracts

- **Buttons**: `.btn` base (ghost by default: transparent, `--line2` border); `.btn-pri` accent-filled; `.btn-danger` red-filled; `.ibtn` square icon button. Height 36–40px, radius `--r-sm`, press scale .97.
- **Drawer / Modal**: one shared `--scrim` layer; drawer slides from right (full-width on mobile), modal centered with `--shadow-lg`. Scrim click closes topmost only.
- **Toast**: bottom-center stack (bottom-right on desktop), soft-tinted icon chip + message + optional 撤销 button + ✕. Enter slide-up, exit fade `.out` 380ms. Default 4200ms; with undo 5200ms.
- **Confirm modal**: title + one-sentence consequence + 取消 / 确认 (danger styling when destructive).
- **Empty states**: illustration-free, one warm sentence + a primary action button guiding the first step.

## Playfulness Budget

At most ONE mascot or playful motif (e.g. a small duck in the corner). Everything else stays restrained. No confetti storms, no gradient rainbows, no bouncy excess — motion is 200–400ms ease.