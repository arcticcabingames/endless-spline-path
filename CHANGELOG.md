---
title: Changelog
---

# Changelog

## 1.0.0

First release.

- Endlessly growing, player-steered spline road as a drop-in component (`UEndlessRoadComponent`) and actor (`AEndlessRoadActor`).
- Deterministic generator: bit-exact points on every machine; fixed step rate, curvature clamp, height and width control.
- Steer modes `ForwardLocked` and `Free`.
- Authority modes `Server` and `OwningClient` (server validates every client point, rejects and resynchronises on a bad one).
- Replicated window as a ring of FastArray blocks, playout buffer for smooth remote growth, rebuild on stalls.
- Late join through a chunked snapshot (`UEndlessRoadNetRelay`, added automatically); `IsRoadReady` / `OnRoadReady`.
- Dedicated server, listen server, packet loss and lag tested in the editor; listen server and late join also in a packaged Development build.
- Road collision also in processes without rendering (dedicated server): the segment meshes bend the cooked complex collision when the mesh has no render data.
- Characters can stand on the road in multiplayer: the segment meshes are net addressable movement bases, so Character Movement corrections arrive on the client.
- Iris replication supported (opt-in in the project, see Manual section 10).
- Demo map `L_EndlessRoad_Demo` with steerer and runner pawns, a low-poly runner figure and a procedural ground (demo blueprints in `Demo/Blueprints`).
- Blueprint API with categories and tooltips.
- Tested with Unreal Engine 5.5, 5.7 and 5.8 (Win64). 5.6 is not tested.
