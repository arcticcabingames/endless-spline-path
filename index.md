---
title: Endless Spline Path
---

# Endless Spline Path — Manual

Endless Spline Path is an endlessly growing, player-steered, replicated spline path for Unreal Engine. It ships as a
road, but the segment mesh is yours to swap: a river, a rail track, a tunnel or a runner lane work the same way. One
player (or the server) steers the head of the path, every machine builds the identical spline and spline meshes
locally, and late joiners catch up automatically. It is a C++ plugin with a Blueprint-friendly API and a demo map.

The code and the editor keep the internal name **Endless Road** (plugin folder `EndlessRoad`, the `Endless Road`
component and actor, the `Endless Road` Blueprint categories); this manual uses that name for them.

© 2026 ArcticCabinGames.

**Version 1.0.0** · Win64 · Unreal Engine 5.5, 5.7 and 5.8 are tested. 5.6 is not tested.

## 1. Quick Start

1. Enable the plugin (**Edit > Plugins > Gameplay > Endless Spline Path**) and restart the editor.
2. Open the demo map `/EndlessRoad/Demo/L_EndlessRoad_Demo` to see a working setup (section 9), or use your own map:
3. Drag an **Endless Road Actor** (`AEndlessRoadActor`) into the level. It owns an `Endless Road` component, replicates
   and is always relevant.
4. On the placed instance, select the **Road** component and set
   - **Road Mesh**: a strip mesh bent along the spline (forward axis X, native width = `Params > Default Width`). The
     plugin ships `SM_EndlessRoad_Strip` in `EndlessRoad Content/Meshes`.
   - **Road Material**: a material with *Used with Spline Meshes* enabled. The plugin ships `M_EndlessRoad` and the
     instance `MI_EndlessRoad_Asphalt` in `EndlessRoad Content/Materials`.

   Set both on the placed instance. They are deliberately not defaults in C++, because the cook does not reliably see
   asset references inside a class default object.
5. On the **server**, hand the steering to a player and let the road start (`Auto Start` is on by default):
   ```
   BeginPlay / PostLogin (server)  ->  Road -> SetSteeringController( PlayerController )
   ```
6. On the **steering machine**, feed the input every frame:
   ```
   Tick (steering player)  ->  Road -> SetSteerInput( Yaw = -1..1, Height = -1..1 )
   ```
7. Spawn or release your players after `OnRoadReady` / `IsRoadReady` (section 6).

C++ equivalent:

```cpp
// server
Road->SetSteeringController(PC);
// steering machine, every frame
Road->SetSteerInput(Yaw, Height);
// optional
Road->SetTargetWidth(300.f);
```

To use the component on your own actor instead of `AEndlessRoadActor`: the actor must replicate, must be
**always relevant** (`bAlwaysRelevant = true`; the road head moves away from the actor, without the flag it drops
out of net relevancy) and should use the registered subobject list (`bReplicateUsingRegisteredSubObjectList = true`).

## 2. Concepts

- **Points.** The road is a chain of points, one per generator step (default 60 steps per second, spacing =
  `Speed / StepsPerSecond`). Every point has a sequence number (`Seq`), a generation (`Epoch`), a world location, a
  tangent and a width. Points are bit-exact on every machine.
- **Epoch.** Every `StartRoad` / `ResetRoad` starts a new road generation. Points of an older epoch are dropped.
- **Author.** The machine that steps the generator (see *Authority Modes*). All others are spectators: they receive
  the points, smooth the arrival with a playout buffer and build the same spline locally.
- **Window.** The server replicates only a window of the newest points (`ReplicatedWindowPoints`); the road keeps
  `MaxPoints` points behind the head, older points are removed.
- **Direction.** Points run forward: the tangent of point *i* is `Loc[i] - Loc[i-1]`, the road mesh runs from old
  to new.

## 3. Component reference — `Endless Road` (`UEndlessRoadComponent`)

### Properties

| Property | Category | Description |
|---|---|---|
| `Authority Mode` | Network | `Server` (default) or `OwningClient`, see section 4. |
| `Replicated Window Points` | Network (advanced) | Points kept in the replicated window, 180–420 (rounded up to blocks of 60), default 300. Taken over at `StartRoad`. |
| `Use Height` | Steering | Off keeps the road flat at the start height. |
| `Params` | Tuning | All tuning values, see below. Keep them identical on all machines. |
| `Road Mesh` | Look | Strip mesh bent along the spline. Set on the placed instance. |
| `Road Material` | Look | Material of the strip. Reads custom primitive data 0 (distance at mesh start) and 1 (span length). |
| `Generate Collision` | Collision | Spline meshes get collision (complex as simple), added once a mesh is complete. |
| `Collision Profile` | Collision | Profile of the spline meshes (default `BlockAll`). |
| `Auto Start` | Start | The server calls `StartRoad(component transform)` in BeginPlay. |

### Params (`FEndlessRoadParams`)

| Group | Value | Default | Description |
|---|---|---|---|
| Time | `StepsPerSecond` | 60 | Fixed generator steps per second. |
| Time | `MaxStepDeltaTime` | 0.05 | Hitch clamp of the author accumulator (s). |
| Steering | `SteerMode` | ForwardLocked | `ForwardLocked` or `Free`, see section 5. |
| Steering | `Speed` | 800 | Forward speed of the head in uu/s. |
| Steering | `SteerRate` | 75 | Turn rate at full input in deg/s. |
| Steering | `CurvatureClampScale` | 1 | Scales the per-step curvature clamp (the road never turns tighter than its own width). |
| Steering | `MaxHeading` | 85 | ForwardLocked: largest heading against the start axis (deg). |
| Steering | `LateralLimit` | 2000 | ForwardLocked: largest distance from the start axis (uu), 0 = off. |
| Height | `MaxPitch` | 35 | Largest pitch at full height input (deg). |
| Height | `PitchInterpSpeed` | 4 | How fast the pitch follows its target. |
| Height | `MinHeight` / `MaxHeight` | 0 / 500 | Height range above the start (uu). |
| Width | `DefaultWidth` | 450 | Width at start. Equals the native width of the road mesh. |
| Width | `WidthChangeSpeed` | 300 | Width change rate (uu/s). |
| Window | `PointsPerMesh` | 5 | Spline points per spline mesh. |
| Window | `MaxPoints` | 500 | Points kept alive behind the head. |
| Window | `PreRollPoints` | 40 | Steps generated at once at the start. |
| Playout | `PlayoutTargetDepth` | 2 | Points queued before playout starts (remote machines). |
| Playout | `PlayoutCatchUpSlack` | 3 | Above target + slack one extra point per frame is released. |
| Playout | `PlayoutSnapDepth` | 30 | Above this the queue is cut to the target depth in one frame. |

### Functions

| Function | Where | Description |
|---|---|---|
| `StartRoad(Start)` | Server | New epoch, two seed points, pre-roll, growth on. |
| `StopRoad` / `ResumeRoad` | Server | Stops / resumes the growth. The road stays. |
| `ResetRoad` | Server | Clears the road everywhere (new epoch, growth off). |
| `SetSteeringController(PC)` | Server | Hands the steering to a player. It sets the owner of the owning actor to `PC` (required for the client RPCs). `None` = the server steers. |
| `SetAuthorityMode(Mode)` | Server | Switches the authority mode at runtime. |
| `SetSteerInput(Yaw, Height)` | Steering machine | Input in [-1, 1]. Call every frame or on change. |
| `SetTargetWidth(Width)` | Steering machine | Width the road approaches with `WidthChangeSpeed`. |
| `GetSpline` | Any | The local spline (world space). |
| `GetHeadLocation` / `GetHeadDirection` | Any | Newest local point and its normalised direction. |
| `GetDistanceTravelled` | Any | Road length from the first point to the head (uu). |
| `FindClosestOnRoad(Location, out GlobalDistance, out LateralOffset)` | Any | Closest point on the local road. |
| `IsAuthor` | Any | True if this machine produces the points right now. |
| `IsRoadReady` | Any | True once the local road shows points and a late-join snapshot (if any) is complete. |
| `GetEpoch` / `GetHeadSeq` | Any | Current road generation / newest local sequence number. |

### Events

| Event | Fires | Description |
|---|---|---|
| `OnPointApplied(Seq, Location, Direction)` | every machine | A point was applied to the local road. |
| `OnRoadReset` | every machine | The local road was cleared (new epoch or reset). |
| `OnRoadReady` | every machine | The road of the current epoch is ready (once per epoch). |
| `OnSegmentMeshCreated(Mesh)` | every machine | A spline mesh was created for a new piece of road (once per mesh). Meshes are not reused: a trimmed mesh is destroyed, so do not keep references to it. |
| `OnPointRejected(Seq, Reason)` | server | A submitted point failed validation (OwningClient mode). |
| `OnSteeringControllerLost` | server | The steering player disconnected. The server keeps generating with input 0. |

`UEndlessRoadNetRelay` is the per-player channel for late join. The server adds it to every remote player
controller automatically; there is nothing to set up and nothing to call.

## 4. Authority modes

| | `Server` (default) | `OwningClient` |
|---|---|---|
| Who steps the generator | the server | the steering client |
| Steering latency on the steering machine | the road answers after the round trip | the road answers immediately (client-side) |
| Cheating / bad clients | impossible, the server owns the road | the server validates every point; a bad point is rejected (`OnPointRejected`) and the client is resynced |
| Server load | steps the generator | validates and relays |
| Use when | fairness and simplicity matter | the steering player must feel zero latency |

Switch at runtime with `SetAuthorityMode`. If the steering client disconnects, the server takes over with input 0
(`OnSteeringControllerLost`).

## 5. Steer modes

- **ForwardLocked** (default): the road keeps growing along the start forward axis. Heading is limited by
  `MaxHeading`, the distance from the start axis by `LateralLimit`.
- **Free**: no forward lock, the road may turn around and drive circles. Only the curvature clamp applies.
  **Limit:** in Free mode the road can cross itself on the same height; the strips then overlap and show
  Z-fighting at the crossings. Use `Height` (a ramp over the old part) or accept the overlap.

## 6. Late join and readiness

A client that joins mid-game receives the replicated window first. The part of the ring that is older than the
window is fetched in chunks through `UEndlessRoadNetRelay`: the client asks once, the server answers in chunks of 128
points (about 7 KB each), at most a few unacknowledged at a time. No single network bunch grows with `MaxPoints`
(largest bunch about 21 KB at the default window), so late join works for any road length.

**Do not place players on the road before it is ready.** Use `IsRoadReady` or the `OnRoadReady` event, which fires
once per epoch on every machine. In the demo, the runner asks the server to place it on the road behind the head
once the local road is ready.

Measured join times (local machine, time from entering the epoch until the road is complete):

| `MaxPoints` | Snapshot | Default replication | Iris |
|---|---|---|---|
| 500 | about 190 points | 250 ms | – |
| 900 | about 590 points | 283 ms | 567 ms |
| 2000 | about 1690 points | 317 ms | 1.5 s |

About 220 ms of this is waiting for the relay to replicate. Under Iris the snapshot respects the bandwidth limit of
the connection, so the time grows with the number of points.

## 7. Bandwidth

Measured with the demo map: about **4 KB/s per road and spectator**. A whole connection (road plus the demo's
player pawns) measured 7–9 KB/s server to client. Cost depends on `StepsPerSecond`, not on road length. Late join
adds a one-time snapshot (section 6).

A client whose character stands on the road sends the name of the segment mesh under it with its moves (Character
Movement replicates its movement base, and the client has no network ID for its own copy of the mesh). In the demo
this adds about 2.5 KB/s client to server.

## 8. Limits

- **The road head has no collision.** Only the finished spline meshes behind the head collide. Do not drive or walk
  past the head.
- **Free mode can cross itself** (section 5).
- **The owner must be relevant.** The owning actor of the road must be always relevant (`AEndlessRoadActor` is), and
  `SetSteeringController` must be called on the server so the owner is the steering player's controller. Without
  an owner the client's server RPCs are dropped.
- **Characters on the road.** Every segment mesh is net addressable under a name that is the same on every machine
  (`<Component>_Seg_E<epoch>_G<group>`), so Character Movement can use it as its movement base over the network. Do not
  rename the meshes or attach components of your own to them that a character could stand on.
- **Win64 only** in this version.
- **Keep `Params` identical on all machines.** Set them on the placed instance (or in the same Blueprint default); they
  are not replicated.
- **Tested** with a listen server, a dedicated server, two remote clients, packet loss and lag emulation, and late
  join in the editor; listen server and late join also in a packaged Development build (with and without rendering).
  A packaged dedicated server needs a Server target (source engine) and is not tested. UE 5.6 is not tested.

## 9. Demo map

Open `/EndlessRoad/Demo/L_EndlessRoad_Demo`. The first player to join steers the road, everyone else is a runner.
The map uses `BP_EndlessRoadDemoGameMode` (folder `Demo/Blueprints`), which points to `BP_EndlessRoadDemoRunner` (the
low-poly runner figure; it bobs and leans while running, visual only) and `BP_EndlessRoadDemoGround` (procedural ground
material). Swap the mesh or material in these blueprints to restyle the demo; the C++ classes stay the same.

| Role | Controls |
|---|---|
| Steerer | `A` / `D` or arrow keys left/right: yaw · `W` / `S` or arrow keys up/down: height · `Q` narrow road · `E` wide road · gamepad left stick |
| Runner | `W` `A` `S` `D` move · `Space` jump · gamepad left stick, bottom face button |

Two instances on one machine (listen server + client):

```
UnrealEditor.exe <Project>.uproject /EndlessRoad/Demo/L_EndlessRoad_Demo?listen -game -windowed -ResX=960 -ResY=540
UnrealEditor.exe <Project>.uproject 127.0.0.1 -game -windowed -ResX=960 -ResY=540
```

Console variables of the demo:

| CVar | Description |
|---|---|
| `er.Demo.Mode 0/1` | Authority mode live: 0 = Server, 1 = OwningClient. |
| `er.Demo.Steer 0/1` | Steer mode: 0 = ForwardLocked, 1 = Free (restarts the road). |
| `er.Demo.AutoSteer 1`, `er.Demo.AutoRun 1` | Bot steering / bot running (for tests). |
| `er.Demo.SteerIndex 1` | The host becomes the runner and the first client steers. |
| `er.Demo.MaxPoints N` | Overrides `MaxPoints` (long roads, late-join tests). |
| `er.Debug 1` | Log lines `ER_BLOCK`, `ER_DEPTH`, `ER_READY` … for diagnosis. |
| `er.Demo.ShotAfter s` | Takes a screenshot after *s* seconds at a fixed 1920x1080. Not for timing tests. |
| `er.Demo.ShotAtDistance d` | Takes the screenshot once the local road has travelled *d* uu: server and client shoot the same road state. |
| `er.Demo.QuitAfter s` | Quits after *s* seconds. |
| `er.Demo.CamPitch p`, `er.Demo.CamYaw y`, `er.Demo.CamArm d`, `er.Demo.CamBack b` | Overview camera for screenshots, local and live: pitch in degrees (-89 = top-down), yaw in degrees (180 = look back along the road), distance in uu, aim point *b* uu behind the head. 0 = default (-60, 0, 2500, at the head). With `CamArm` > 0 a runner uses the same camera instead of its follow camera. |

## 10. Iris

The plugin works with the default replication system and with Iris. Iris is **opt-in in your project**; the plugin
itself needs nothing and does not require the Iris plugin. To switch your project to Iris:

1. Enable the **Iris** plugin (`.uproject`, or `-EnablePlugins=Iris`).
2. Turn Iris replication on (`-UseIrisReplication=1`; the ini equivalent `[SystemSettings] net.Iris.UseIrisReplication=1` is
   documented by Epic, but it was **not tested** here).
3. Use registered subobject lists project-wide: `[SystemSettings] net.SubObjects.DefaultUseSubObjectReplicationList=1`.
4. Actors that carry an `Endless Road` component must use the registered subobject list
   (`AEndlessRoadActor` does).

The Iris path was tested through the command line (`-EnablePlugins=Iris -UseIrisReplication=1`) only. The plugin
module calls `SetupIrisSupport` in its build file, so the Iris bindings of the replicated blocks are compiled in.
The default (generic) replication stays active unless your project turns Iris on.

## 11. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| The road is invisible or default-grey | `Road Mesh` / `Road Material` not set on the placed instance, or the material lacks *Used with Spline Meshes*. |
| The client cannot steer | `SetSteeringController` was not called on the server, or the owning actor is not owned by that player's controller. |
| The road is empty on a joining client | Wait for `OnRoadReady`. Check that the road actor is always relevant. |
| Players fall through the road at join | They were placed before `IsRoadReady`. |
| No collision in a packaged build | Keep `Generate Collision` on. On your own strip mesh enable *Allow CPU Access* and set *Collision Complexity* to *Use Complex Collision As Simple* (the shipped `SM_EndlessRoad_Strip` has both). A dedicated server or any other process without rendering has no mesh render data; the road then bends the mesh's cooked complex collision instead, so the second setting is required there. |
| A packaged `-nullrhi` process exits with code 0xC0000005 after the log closed | Engine bug UE-266669 (Nanite teardown without an RHI), not the plugin. `r.Nanite.ProjectEnabled=False` for that process avoids it. |
| Log `SupportsObject: ... NOT Supported` or `ignoring server correction` for one of your own components | A character stands on a component that is created at runtime and is not net addressable. Create it with the same name on every machine and call `SetNetAddressable()`, as the road does for its segment meshes. |
| Log line `ER_REJECT` / `ER_RESYNC` (OwningClient) | A submitted point failed validation; the server resynchronised the client. Expected only for modified clients. |

## 12. Support

- Support and bug reports: <https://github.com/ArcticCabinGames/endless-spline-path/issues>
- Documentation (this manual, online): <https://arcticcabingames.github.io/endless-spline-path/>
- Changelog: [CHANGELOG](CHANGELOG.md)

Please include your engine version, the authority mode and the `ER_` log lines of server and client in a report.
