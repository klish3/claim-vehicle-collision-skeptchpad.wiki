I'll analyze the repository for potential performance issues. Let me start by exploring the codebase structure and examining the main files.Let me check the repository structure:Now let me examine the key source files to identify performance issues:Now let me check a few more critical files to complete the analysis:Based on my analysis of the collision sketch application codebase, here are the **potential performance issues** I identified:

## 1. **Expensive Re-renders in DiagramScene** (Critical)
**File:** `DiagramScene.tsx` lines 74-76

```typescript
const vehicles = diagram.items.filter(isVehicle);
const byId = new Map(vehicles.map((v) => [v.id, v]));
```

- These filters and map constructions run on every render.
- With many diagram items, this creates new arrays and Maps unnecessarily.
- The `byId` map is then used repeatedly in rendering (lines 181-182, 188).

**Fix:** Memoize these computations:
```typescript
const vehicles = useMemo(() => diagram.items.filter(isVehicle), [diagram.items]);
const byId = useMemo(() => new Map(vehicles.map((v) => [v.id, v])), [vehicles]);
```

---

## 2. **Unbounded Undo/Redo History** (Medium)
**File:** `diagram.ts` lines 345-346, 359

```typescript
const HISTORY_LIMIT = 100;
return { past: [...h.past, h.present].slice(-HISTORY_LIMIT), present: next, future: [], gesture: null };
```

- Each undo/redo operation copies the entire diagram state 100 times in memory.
- On a complex sketch with many items, this grows the heap significantly.
- No cleanup for abandoned gestures if user cancels.

**Fix:** Consider reducing `HISTORY_LIMIT` or implementing deep cloning only for selected properties.

---

## 3. **Arrow Length Calculation Loop** (Medium)
**File:** `diagram.ts` lines 209-218

```typescript
export function arrowLength(a: ArrowItem, segments = 32): number {
   let len = 0;
   let prev = a.from;
   for (let i = 1; i <= segments; i++) {
     const p = quadPoint(a, i / segments);
     len += dist(prev, p);
     prev = p;
   }
   return len;
}
```

- This runs **per arrow** during rendering but isn't memoized.
- Used for payload validation but called repeatedly if validation runs on every re-render.

---

## 4. **Geocoder Fallback Chain Overhead** (Medium)
**File:** `geo.ts` lines 208-238

```typescript
export function createFallbackGeocoder(geocoders: Geocoder[]): Geocoder {
   async search(query, signal) {
     for (const g of geocoders) {
       const results = await g.search(query, signal);
       if (results.length) return results;
     }
   }
}
```

- The fallback waits for each service sequentially (postcodes.io → Photon → Nominatim).
- No timeout per request; only an 8-second timeout on layer probes.
- Slow network could block the whole address lookup.

**Fix:** Use `Promise.race()` or `Promise.any()` instead of sequential awaits.

---

## 5. **Tile Visibility Calculations Unrestricted** (Medium)
**File:** `geo.ts` lines 479

```typescript
if ((x1 - x0 + 1) * (y1 - y0 + 1) > 400) return tiles; // safety valve
```

- The safety valve caps tile rendering at 400 tiles, which is good.
- But at high zoom levels with large screens, this can still render many tiles in each frame.

---

## 6. **Position/Heading Updates Trigger Full Recomputes** (Low)
**File:** `DiagramEditor.tsx` lines 334, 360, 368, 423, 465

Each interaction (drag, rotate, draw) calls `dispatch()` with an update function that rebuilds the entire items array:
```typescript
dispatch({ type: 'update', id: g.id, update: () => translateItem(g.orig, dx, dy) });
```

- This is necessary for undo/redo, but every small movement creates a new history entry.
- Consider **gesture batching**: only commit to history on pointer up, not during every pointer move.

---

## 7. **Missing Dependency in useWorkingLayers** (Low)
**File:** `hooks.ts` line 56

```typescript
}, [key]); // missing `latestLayers` dependency
```

- The `useLatest` hook returns a ref, but it's not in the dependency array.
- React ESLint is disabled, but semantically this could miss updates if layers are swapped.

---

## 8. **No Virtualization for Large Diagrams**
- If users add many items (20+), all are rendered in SVG every frame.
- SVG doesn't have built-in virtualization like Canvas would.
- Not a current bottleneck, but consider it if the app evolves.

---

## Summary Table

| Issue | Severity | Impact | Location |
|-------|----------|--------|----------|
| Unmemorized filters/maps | **High** | Re-renders, GC pressure | `DiagramScene.tsx:74-76` |
| Large history copies | Medium | Memory bloat | `diagram.ts:359` |
| Arrow length loop | Medium | Repeated calculations | `diagram.ts:209` |
| Sequential geocoder | Medium | UI blocking | `geo.ts:208-224` |
| Gesture not batched | Medium | Excessive undo entries | `DiagramEditor.tsx` (many lines) |
| Tile cap safety | Low | High zoom slowness | `geo.ts:479` |

**Quickest wins:** Memoize `vehicles` and `byId` in `DiagramScene`, batch gesture history, and parallelize geocoder requests.