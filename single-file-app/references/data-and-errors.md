# Data & Error Patterns / 数据与错误处理

All patterns below are proven in production use. Adapt names, keep the contracts.

## State Shape

One global state object `S` holding plain JSON-serializable collections plus a `meta` slice carrying `schema`. Render functions read `S`; mutations write `S`, call `save(key)`, re-render.

```js
const SCHEMA = 1; // bump on every breaking shape change
let S = { items: [], settings: { theme: "auto" }, meta: {} };
```

## Namespaced localStorage Wrapper

Prefix every key (`app_`). Reads never throw; writes report success and handle quota:

```js
const LS = {
  get(k, f) { try { const v = localStorage.getItem("app_" + k); return v ? JSON.parse(v) : f; } catch (e) { return f; } },
  set(k, v, silent) {
    const s = JSON.stringify(v);
    try { localStorage.setItem("app_" + k, s); return true; }
    catch (e) {
      const quota = e && (e.name === "QuotaExceededError" || e.name === "NS_ERROR_DOM_QUOTA_REACHED" || e.code === 22 || e.code === 1014);
      if (quota) {
        try { if (purgeOrphans() > 0) { localStorage.setItem("app_" + k, s); return true; } } catch (e2) {}
        if (!silent && Date.now() - lastQuotaToast > 10000) {
          lastQuotaToast = Date.now();
          toast("存储空间不足：已自动清理无用缓存，可在设置中导出备份后清理旧数据", "warn", null, 6500);
        }
      }
      return false;
    }
  }
};
```

Contracts:
- Quota path: purge unreferenced cached data → retry ONCE → throttled warn toast (≥10s apart). Never loop, never throw at the caller.
- `save(key)` maps key → slice, writes with schema stamped into meta, then broadcasts (see sync).

## Schema Migration

`loadState()` accepts the current and recent older schemas, merges over defaults (never replaces wholesale), upgrades fields in place, saves bumped slices:

```js
function loadState() {
  const m = LS.get("meta", null);
  if (m && m.schema >= 1 && m.schema <= SCHEMA) {
    S.items = LS.get("items", []);
    S.settings = { ...S.settings, ...LS.get("settings", {}) };
    S.meta = { ...S.meta, ...m };
    if (m.schema < SCHEMA) {
      S.items.forEach(t => { if (t.newField === undefined) t.newField = null; });
      save("items"); save("meta"); // meta save stamps SCHEMA
    }
  }
}
```

Unknown/future schema or corrupt JSON → fall back to fresh defaults silently (LS.get already returns the fallback).

**First-run trap:** the schema gate reads `meta`, so `meta` must exist before the second load. Stamp it once at init when absent — `loadState(); if(!LS.get("meta",null)) save("meta");` — otherwise every reload silently resets to defaults. Never overwrite an existing future-schema meta.

## Multi-Tab Sync

BroadcastChannel primary, `storage` event fallback; ignore own messages via a per-window id:

```js
const WIN_ID = Math.random().toString(36).slice(2);
let bc = null; try { bc = new BroadcastChannel("app"); } catch (e) {}
function save(key) { /* LS.set(...) then: */ if (bc) try { bc.postMessage({ t: "sync", key, from: WIN_ID }); } catch (e) {} }
if (bc) bc.onmessage = e => { if (e.data?.t === "sync" && e.data.from !== WIN_ID) reloadSlice(e.data.key); };
window.addEventListener("storage", e => { if (e.key?.startsWith("app_")) reloadSlice(e.key.slice(4)); });
```

`reloadSlice` re-reads that slice from LS, merges, re-renders the current view.

## Blobs: IndexedDB with Capped Fallback

- Open IDB with a ~2.5s timeout guard; on failure resolve `false`, never reject into the UI.
- Store blobs by id in one object store; keep an in-memory object-URL cache.
- Fallback when IDB unavailable: base64 into a dedicated LS key, **hard total cap ~3.6MB**; over cap → purge orphans → shrink image via canvas (max edge ~960px, quality ~.72) → retry; still over → throw a caught error that becomes a toast.
- Orphan hygiene: collect referenced ids from state AND in-flight editors; purge unreferenced entries on quota pressure and on a debounced idle timer (~12s). When IDB becomes available, migrate fallback entries back and delete them from LS.
- Usage estimate for settings UI: sum `(key.length + value.length) * 2` bytes over prefixed keys.

## Toast / Undo Contract

```js
toast(msg, type = "info", undoFn = null, ms = 4200)
```

- Types: `info` (blue pair), `ok` (green pair), `warn` (amber pair), `remind` (amber, persistent card).
- Every destructive action: either a confirm modal first, or an undo toast after — never neither. Undo window ≥5s.
- Toast HTML escapes the message (`esc()`); only trusted internal markup is raw.
- Exit: add `.out`, remove node after ~380ms; manual ✕ clears the timer.

## XSS Rule

Any string originating from user input or imported files passes through `esc()` before entering `innerHTML`:

```js
const esc = s => String(s).replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
```

## Failure Philosophy

Degrade silently, keep the app usable, inform via toast at the moment it matters. Permissions denied (notifications, IDB, clipboard) → feature off + one gentle toast, never a blocked flow. Export/import JSON backup is the universal escape hatch for any app with meaningful data.