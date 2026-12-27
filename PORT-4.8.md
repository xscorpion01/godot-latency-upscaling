# Godot 4.8 port

This branch is upstream `v1.0.0` (e0858fd) plus the three changes Godot 4.8 needs. Nothing else
was touched. It exists so Apex Racer, which is on Godot 4.8, can use the addon.

1. `src/godot/upscaler.cpp`: `UBO_TAA_FRAME_COUNT_OFFSET` 2820 -> 2836 and
   `UBO_TAA_JITTER_OFFSET` 2824 -> 2840. 4.8 added a `reflection_color` field (16 bytes) to
   `RenderSceneDataRD::UBO` ahead of them.
2. `src/godot/upscaler.cpp`: `LatencyUpscalingEffect` calls `set_access_resolved_depth(true)`.
   4.8 hands the resolved MSAA depth only to effects that ask for it; without the call the effect
   receives multisampled depth and DLSS has no usable depth buffer.
   Checked against the 4.8.0-stable binary's own `--dump-extension-api`: `CompositorEffect` has
   `set_access_resolved_depth(enable)`, `set_access_resolved_color(enable)` and the rest.
3. `src/godot/bootstrap.cpp`: the version gate accepts 4.8 and refuses anything else, and
   `SConstruct` asks godot-cpp for `api_version 4.8`. 4.7 is dropped rather than kept as a second
   path: the resolved-depth call is a 4.8 API, and a binary built against 4.8 bindings should not
   claim to run on 4.7.

Build it against the godot-cpp commit that carries the 4.8 bindings. There is no `4.8-stable`
branch and no `4.8-stable` tag in godot-cpp; master is the 4.8 bindings, and
`7d69bf214ce5f4bd2a75ce9047f606bdd536e679` is the commit that synced with Godot 4.8-stable
(6b1d9928), with `4.8` among the api versions in `tools/godotcpp.py`:

    git submodule update --init --recursive
    cd thirdparty/godot-cpp
    git fetch --unshallow --tags origin
    git checkout 7d69bf214ce5f4bd2a75ce9047f606bdd536e679
    cd ../..
    python -m SCons platform=windows arch=x86_64 target=template_release

**Not verified.** This port has not been compiled or run by whoever wrote it: the machine that
produced it is Linux with no MSVC and no GPU. It follows issue #2 on upstream
(https://github.com/M-Rocchinotti/godot-latency-upscaling/issues/2), where a user reports these
changes working on 4.8 with all 175 unit tests passing. Treat that as a lead that has not been
independently reproduced here.
