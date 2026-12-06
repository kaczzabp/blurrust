# Architecture decisions

## ADR-001: Layered workspace

**Decision:** `blur-formats` has no engine dependency; `blur-assets` converts user-owned source data into a versioned cache; simulation, rendering, UI, audio, networking, and app orchestration are separate crates.

**Why:** parsers remain testable with synthetic fixtures and asset semantics do not leak into presentation code.

## ADR-002: One deterministic simulation funnel

**Decision:** gameplay state changes only through fixed-step `blur_sim::step(state, input) -> state`. Server authority, prediction, replay, trace fitting, and tests will call the same function.

**Status:** architecture is fixed; original timestep value is **UNKNOWN** and not yet encoded.

## ADR-003: Evidence boundary

**Decision:** original files are read-only runtime input. Raw reverse-engineering material and captures are ignored; only cleaned, paraphrased, address-free conclusions and synthetic fixtures are tracked.

## ADR-004: Phase-gated dependencies

**Decision:** Phase 0 creates compiling crate boundaries without adding Bevy/wgpu. Those dependencies enter only when Phase 1 evidence and the relevant phase gate justify them.

## ADR-005: Race presentation and detail distance

The Windows race launcher requests uncapped, native 1920 × 1080 presentation. The playable renderer prepares both vehicle detail levels before the start and selects detailed rivals within sixteen vehicle lengths. The cutoff is a remake choice measured against shorter and unlimited detail ranges. Re-evaluate it using frame times and 1% lows as well as mean FPS. [Barcelona detail-distance experiments](PHASE2_VIEWER.md#car-detail-distance-and-tree-streaming) and [Tokyo steered run](MAP_COVERAGE.md#aligned-tokyo-sidewalk-and-streetlamp).

