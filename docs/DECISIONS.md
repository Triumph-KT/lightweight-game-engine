# Key decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Size everything from a hardware probe and a quality tier | One build for slow and fast machines with no per-platform branch | Four tiers are coarse; tier thresholds need tuning on real devices |
| Refusal of an allocation is a normal result | Low-memory devices must degrade, not crash | Every pool user needs an eviction or level-of-detail path |
| Fixed simulation step with interpolated rendering | Same gameplay at 24 and 144 fps; replays and networking agree | Interpolation code, one frame of visual latency |
| Build on wgpu-hal; refuse rafx-renderer and rend3 | Both bring their own GPU abstraction layer, so two would live in one binary (a written, evidence-based decision) | Shadows, image-based lighting and post effects built in house |
| Every dependency is Rust, no C or C++ | One toolchain and working cross-compilation; users of other languages install no C++ toolchain | Fewer mature libraries to choose from (for example Rune over Lua, cpal over miniaudio) |
| One C ABI is the only door for every language | No binding has a private path; adding a language costs one declaration | JSON call-by-name costs time: 5.1 us from Go and 19.5 us from Python against 0.096 us and 2.5 us typed |
| Generate bindings from the header, fail the test on drift | Hand-written bindings had fallen about 150 functions behind | Generator to maintain |
| Typed hand-written layer stays for per-frame calls | A handful of hot calls is small enough to keep correct by hand | Two layers to explain |
| One engine, one thread, one process | A server runs one engine per match without locks | Two languages cannot both own the window and loop |
| Parts talk JSON over loopback | A contributor needs no native code | About 55 us per round trip |
| Native 3D authoring in the engine rather than bundling a DCC tool | One download; changing a parameter re-runs everything downstream | Not a replacement for sculpting tools; Blender stays supported |
| Optional gameplay services (inventory, quests, dialogue) | Not every game needs them | Separate crate with its own tests |
| Nothing compiled or compressed at runtime | Shaders, textures and meshes come from a build step | A bake step in every pipeline |
| Ember Duel under a path of an existing site, no new host | Players join from a link with no account, in the same pod as the host product | Shares a deployment with the site |
