Version: 1.0.1-snapshot (xlibs 1.10.1, demonized latest)
Changelog: https://github.com/damiansirbu-stalker/JitProfiler/blob/main/doc/changelog
Health: https://damiansirbu-stalker.github.io/JitProfiler/health/
Bugs: https://github.com/damiansirbu-stalker/JitProfiler/issues
Russian / На русском: https://github.com/damiansirbu-stalker/JitProfiler/blob/main/doc/readme_ru.txt

---
Alife mods:
  AlifePlus: https://www.moddb.com/mods/stalker-anomaly/addons/alifeplus-v1-0-01
  AlifeTactics: https://www.moddb.com/mods/stalker-anomaly/addons/alifetactics
  AlifeBalance: https://www.moddb.com/mods/stalker-anomaly/addons/alifebalance
  AlifeGuard: https://www.moddb.com/mods/stalker-anomaly/addons/alifeguard-1001
Diegetic mods:
  DiegeticControl: https://www.moddb.com/mods/stalker-anomaly/addons/diegeticcontrol
  DiegeticAmbience
  DiegeticDread
Tools:
  JitProfiler: https://www.moddb.com/mods/stalker-anomaly/addons/jitprofiler
Libraries:
  xlibs: https://www.moddb.com/mods/stalker-anomaly/addons/xlibs-1001
Engines:
  X-Ray Monolith: https://github.com/themrdemonized/xray-monolith/pulls?q=is%3Apr+author%3Adamiansirbu+is%3Amerged
  OpenXRay: https://github.com/OpenXRay/xray-16/pulls?q=is%3Apr+author%3Adamiansirbu+is%3Amerged
  IX-Ray: https://github.com/ixray-team/ixray-1.6-stcop/commits/develop?author=damiansirbu
Dependents:
  COMPASS: https://github.com/Crimento/COMPASS
  Nemesis Spawn System: https://github.com/SirEndet/Nemesis-Spawn-System
  Word of Mouth: https://www.moddb.com/mods/stalker-anomaly/addons/word-of-mouth
Integrations:
  Warfare (erepb): https://www.moddb.com/mods/stalker-anomaly/addons/warfare-alife-overhaul-new
  Homestead: https://www.moddb.com/mods/stalker-anomaly/addons/homestead-stalker-settlement-builder
  Stealth Overhaul: https://github.com/Alex-leon1594/Stealth_Overhaul_Reworked
  TALKER: https://www.moddb.com/mods/stalker-anomaly/addons/talker-ai-powered-npc-dialogue-beta
  Factions of the Zone: https://github.com/devinhorowitz/factionsofthezone
  Anomaly Radios Extended: https://www.moddb.com/mods/stalker-anomaly/addons/anomaly-radios-extended-full-remaster-152
Collaborations:
  xAGNA: https://www.moddb.com/mods/stalker-anomaly/addons/xagna

[ Hero image: jitprofiler-hero.gif - the profiler runs a capture ]

My work is free and open source, ships in most modpacks, and integrates with established projects.
An organized group copies my work, defames, impersonates and review-bombs me across platforms.
You can help with a review, a rating, a proper bug report, or a coffee on Ko-fi: https://ko-fi.com/damiansirbu

Stop guessing, measure.

JitProfiler is a Lua profiler for Anomaly. It samples the script layer while you play and names the mod behind each cost.
Start a capture and play. Stop it and read the report, every mod and script ranked by cost, each resolved through the MO2 load order to the copy that ran.
CPU ranks Lua time, MEM ranks allocation. Sampling keeps the JIT on and costs almost nothing, so one capture covers the whole modpack with no module to pick.
CPU sampling stands on its own, and JitProfiler also profiles allocation and GC health, the whole cost of the script layer.
You do not need to know where to look first, since the ranking names the mod and script behind each cost.
The sampler and the allocation counter are native code in xray-monolith, this project's contribution to the engine, so it reads the allocation bytes and VM state a script-side profiler cannot.
JitProfiler is the only Anomaly profiler that runs inside the engine. The handlers a mod attaches to the game's callbacks are the core of its per-frame cost. A Lua profiler cannot see those handlers, so it misses that core. JitProfiler profiles them: the engine sampler catches them as they run, and CALLBACKS times each one.

In a typical session you run a CPU capture while you play, then stop it and read which mods and scripts cost the most time.
You run a MEM capture the same way to see which ones allocate the most and load the collector.
Then you take a named suspect to INSTRUMENT for exact per-call timing, or to CALLBACKS for which of its handlers is expensive, and save the capture as a masked page to share it.

Sampling - CPU and MEM. Leave it running while you play, then read the ranking.

CPU - one table of every function with Own, the time in its own code, Caused, the vanilla or engine work it made run, and Cost, the two together, grouped by function, script or mod.
A mod is charged for what its callbacks, timers and scheme functions caused and nothing else. A wrapper or a callback hook is passed over and named, and anomaly's own heavy code stays on its own row at full weight.
It samples the running stack on the engine's own timer at 5 ms with the JIT on, so the overhead is near-zero.
The interval is jittered on an exponential draw, so a mod on a schedule cannot phase-lock to it.
Advanced holds the VM-state split and the engine-C entry points, your Lua call sites that drive the engine cost, and where to point a native profiler like Optick.

MEM - the same table over allocation, the garbage the collector must clear.
It counts exact bytes at the allocator seam with the JIT off, the stutter source a script-side tool cannot measure.
The framerate drops during the capture, so keep it short. The byte counts stay exact regardless.
A live GC-health strip reads the heap toward the next collection, the live estimate, the debt, and the collection rate.
Two sliders under it set the parallel GC's step size and its steps per frame while you watch the heap, on modded exes from 2026.2.14.

Instrumentation - INSTRUMENT and CALLBACKS. Use these on the mod that sampling named.

INSTRUMENT - own and total wall-clock per function over the scripts you pick, engine C included.
It wraps every function of the set and times each call, with the call count and the average, minimum, and maximum per call.
It records the call graph and totals the cost per owning mod, so you see where a function's time goes.
Each call carries a timer, so the framerate drops while a scan runs. The numbers stay exact.
Build the set from a CPU row, or from the browser, which groups scripts by mod and searches by mod or script name, so you add a whole mod or one script fast.

CALLBACKS - what each event handler costs and which mod hooks a callback.
It wraps the handlers you pick over the game's make_callback dispatch and ranks each by own ms with its callback and owning mod, engine C included.
It wraps each handler where the game dispatches it, so it times even a handler registered as a local function.
Dispatch order and semantics stay untouched, so the reading matches what actually runs.

SAVE PAGE AND PUBLISH - share a capture as a masked web page, without exposing other authors' mods.
The footer's Save page control turns a capture into a self-contained page written to appdata/logs, the in-game view drawn in the browser.
Publish commits the same page to pages/jitprofiler.html in your GitHub repo, with a token you type for the session, which stays in memory and is gone on the next load.
Every third-party mod name is masked in the panel and in every export unless your keep-list frees it, so another author's mod never stands beside a cost.
Publish and the update check below are its only requests. They go through the winhttp.dll that Windows and Wine already carry, and JitProfiler ships no exe and no dll.

The panel opens over the F11 overlay, JitProfiler in the menu bar, and holds the profiling tabs.
Own counts the innermost frame when the sample fired, Total counts every frame on the stack.
Every column sorts, and a fold toggle hides the baseline so only your mods remain.
Console commands mirror every capture for scripted runs, and the Settings hold the interval, depth, and an auto-stop safety.
Every capture also writes a ranked text report, a flamegraph for speedscope.app, and a machine-readable json to appdata/logs, so nothing the panel shows lives only in the panel.

Requirements:
Anomaly 1.5.3
A modded-exes build with the JitProfiler primitives.
jit.profile and jit.allocprof are in the official modded exes from 2026.9.12 on.
jit.util.gcstat, which drives the GC-health readout, is in them from 2026.10.11 on.
xlibs (used for logging)
Launch with -dbg (MO2 launch arguments) to use the console commands.

Update check:
On the first save load of each game launch, the mod asks GitHub during the loading screen whether a newer release is out. It needs xlibs 1.10.1 or newer.
A newer version shows at the foot of its MCM page. Check for updates at launch on the MCM page turns the check off, and Check for update asks right away, whenever you want.
GitHub sees your IP address and the names of the mods it checks. Each request carries only the mod's name and the word xlibs, with no save data, settings or player name.

Compatibility:
Coexists with everything. A developer profiler with no gameplay of its own. It samples only while you run a capture and stays dormant otherwise.

How It Is Built:

The system has a C core and a Lua layer.

The C core in xray-monolith is a backport and adaptation of LuaJIT's jit.profile timer sampler into the 2.0.4 exe without GC64, so saves stay compatible.
The jit.allocprof allocation counter runs on top, both native in the exe beneath the script layer.
Per-mod attribution runs through the MO2 virtual filesystem, resolving each merged script to the load-order winner that ran, verified on real conflicts.

The Lua layer is original, learned through reverse-engineering X-Ray and custom engine changes.
It favors the engine's own mechanisms and minimal intervention, and adds no per-frame cost while idle.
It carries tracing and monitoring from the ground up, every flow timed off the log level.
It writes no engine values, keeping its state within engine bounds so a save can never corrupt.
Every commit runs the full pipeline locally and in CI, with luacheck, a custom STALKER selene build, and a load test that runs every script on engine stubs.
Rule layers then check Lua practice, engine truth, conventions, contracts, release, security and docs, and a grade gate fails the build on any code or security finding.
It depends on no other mod, the author's other mods included, and needs only X-Ray and xlibs beneath it.
See the Health link up top for every test and smoke result, and the mod's real CPU and allocation cost.

Credits:
LuaJIT and jit.profile are by Mike Pall.
Built for the themrdemonized modded exes (themrdemonized/xray-monolith).

Usage and License:
  Modpacks: allowed and encouraged. Keep the readme and license files.
  Addons, patches, integrations: allowed. Credit "JitProfiler by Damian Sirbu" visibly on your mod page.
  Reproducing the implementation in other software: not allowed, even with credit.
  The full license is in the LICENSE file and on GitHub.

Diagnostics and reporting:
Every release goes through careful engineering and testing, but bugs can still slip through.
To report one, reproduce with debug logging on, and the world log where the mod has one.
First rule this mod out: reproduce with it off, then on.
The cleanest test is this mod alone on vanilla and xlibs.
Send the traces to my Anomaly Discord thread: https://discord.com/channels/456765861953536020/1512539453791670402
Join the server first through the Anomaly Discord invite: https://discord.gg/c4RuJNs
Or file a defect with the same information on GitHub: https://github.com/damiansirbu-stalker/JitProfiler/issues
Attach xray.log, the mod log, the engine build, the modlist, and the load order.
For deep technical details and mechanisms, check the architecture docs on GitHub.

Tags: engine-native, performance, save-safe, profiler, luajit, sampling-profiler, cpu-profiling, memory-profiling, gc, flamegraph, callbacks, instrumentation, mod-attribution, low-overhead, optick, reverse-engineering
