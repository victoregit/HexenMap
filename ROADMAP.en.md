# 🗺️ Development Roadmap — Hexen Map

[Português (Brasil)](ROADMAP.md) · **English**

This document outlines the major milestones planned for **Hexen Map**, prioritizing practical exploration improvements requested by the community, non-invasive automation, and system stabilization.

**Status update — November 16, 2026:** the user confirmed that the exporter works on both platforms and that map recognition, including underground maps, is validated within the current scope. These areas move to maintenance and regression protection; another general validation cycle is not a prerequisite for the next features.

| Area | Current status |
| --- | --- |
| AppSample / HoYoLAB exporter | Implemented and validated by the user within the current scope |
| Underground map and layer recognition | Validated by the user within the current scope |
| Resource timers | Proposed next milestone: qualify rules and integrate the existing engine |
| Guided farming routes | Proposed following milestone: start with curated routes and manual progression |

---

## 🎯 Current Status and Upcoming Features

### 1. 🌿 Guided Farming Routes (Materials, Chests & Artifacts)
- **Step-by-Step Routes on the Overlay:** Interactive sequential display of optimized collection routes directly over the minimap and full-screen map.
- **Regional Specialty Routes:** Dedicated paths for character ascension materials (e.g., Silk Flowers, Onikabuto, Luminescent Pollen).
- **Chest & Puzzle Routes:** Sub-region trails designed to guide 100% exploration completion across new and legacy zones.
- **Daily Artifact Inspection Routes (1★ & 2★):** Optimized speed routes factoring in the daily server investigation cap (100 spots/day).
- **Smart Waypoint Progression:** The next route waypoint highlights automatically as the player collects the current resource or moves closer.

---

### 2. ⏳ Real-Time Respawn Timers
- **Local Specialties & Flowers (48 Hours):** Accurate real-time countdown starting immediately upon resource collection (automated or manual).
- **Ores & Minerals:**
  - Iron Chunk: 24 hours.
  - White Iron Chunk: 48 hours.
  - Crystal Chunk, Magical Crystal Chunk & Amethyst: 72 hours.
- **Elite Enemies & Common Monsters:** Aligned with official server reset time (04:00 AM server local time).
- **World Bosses:** Short respawn countdown timer (3 minutes) upon exiting the boss arena.
- **Visual Status Cues:** Collected pins dim to gray displaying remaining time, regaining full vibrancy when the resource is ready for harvesting again.

---

### 3. 🌐 Official HoYoverse Map Integration (HoYoLAB)

**Status: exporter implemented and validated by the user on November 16, 2026, on both supported platforms.**

- **Delivered:** collected-item exports from AppSample and HoYoLAB, supported ID conversion and imports into the application with preview, confirmation and backup.
- **Maintenance:** preserve this behavior as sites, browsers, the catalog and ID mappings change. Validated scenarios should feed regression tests.
- **Future enhancements:** broader coverage and import experience improvements. Continuous or two-way synchronization would be a new feature outside this acceptance scope.

---

### 4. 🕳️ Underground Map Fixes & Calibration (Multi-Layer Caves)

**Status: map recognition, including underground maps and their layers within the current scope, validated by the user on November 16, 2026.**

- **Delivered and validated:** recognition and alignment of the underground maps currently supported.
- **Maintenance:** preserve accepted results when changing recognition, capture or visual references.
- **Future expansion:** new areas and additional references will be handled as coverage expansions, without generically reopening the already validated milestone.

---

## 🛠️ Implementation Phases

```mermaid
flowchart TD
    A["User-validated foundation<br>• Exporter on both platforms<br>• Underground map recognition"] --> B["Proposed next milestone: Timers<br>• Verify rules by resource and server<br>• Integrate deadlines and pin states"]
    B --> C["Proposed following milestone: Guided Routes<br>• Curated routes and manual progression<br>• Evolve using confirmed collections"]
    A -.-> D["Ongoing maintenance<br>• Regressions and compatibility<br>• New areas as coverage expansions"]
```

---

## 💬 Feedback & Community

Have ideas, suggestions, or specific cave bugs to report?
- Use the **Report** button inside the Hexen Map footer.
- Follow along and contribute on [GitHub Issues & Discussions](https://github.com/victoregit/HexenMap/issues).
