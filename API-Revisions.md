# WebCanvas API Revision Candidates

- Convention **mismatch** with ThorVG API or **JS-only layer** without naming alignment

  ---

  ## 1. Scene — Effects

  | JS API | C API | Issue |
  |--------|-------|-------|
  | `resetEffects()` | `_tvg_scene_clear_effects` | Inconsistent with other `remove()`/`clear()` patterns. C API uses `clear`, JS uses `reset` |
  | `fillEffect(r,g,b,a)` | `_tvg_scene_add_effect_fill` | All other effect methods (`gaussianBlur`, `dropShadow`, `tint`, `tritone`) follow noun-only pattern; `fillEffect` alone mixes
  verb+noun |



  ---

  ## 2. Animation — Loop & Time

  | JS API | C API | Issue |
  |--------|-------|-------|
  | `setLoop(bool)` | none (JS-only) | `opacity()`, `visible()`, `frame()` use overloaded getter/setter pattern; `loop` alone exposes `set/get` prefix |
  | `getLoop()` | none (JS-only) | Same as above |
  | `getCurrentTime()` | none (JS-only) | Unlike other getters, uses `get` prefix with compound camelCase noun |



  ---

  ## 3. Fill (Gradient) — Stops

  | JS API | C API | Issue |
  |--------|-------|-------|
  | `setStops(...stops)` | `_tvg_gradient_set_color_stops` (deferred via `_applyStops`) | Sits alongside `addStop()` and `clearStops()`, but only `setStops` exposes a `set` prefix —
  inconsistent within the same class |

