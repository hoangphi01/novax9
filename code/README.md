# NOVAX9 capture-path workspace (`code/`)

A small, buildable starting point for the **one open bug** we most want help with: saved JPEGs do not carry the
film look (live view does). GX9 / GX7 Mark III (**model MC282**) only.

This is **not** the full NOVAX9 firmware. It is an empty skeleton - the *shape* of a capture-path patch - so a
new contributor can get a toolchain working, understand the target, try a candidate fix, and verify it offline
the way the maintainer does. The project opens up in stages; this is the public capture-path slice.

## What is here

| File | What it is |
|---|---|
| `HOWTO.md` | Start here. Step-by-step: toolchain, build, the target, writing a fix, testing offline, sending a PR. |
| `gx9_public.h` | The published capture/develop-path addresses + the hard safety line. Convenience copy of the `docs/DEVELOPER.md` map (which is authoritative). |
| `preimage.h` | The one safety habit: verify the bytes before you patch them. Refuse on mismatch. |
| `hook_skeleton.c` | A freestanding ARMv7 payload stub with an empty `cap_hook` body and a preimage-guarded install. Fill in the TODO. |
| `sim_check.py` | Pure-Python offline check of the freeze invariant (a film switch must change the signature). No dependencies. |
| `build.sh`, `payload.ld` | Build the empty skeleton into a `.bin` with an ARM bare-metal toolchain, to confirm your setup. |

## What is NOT here (and must not be added)

The recovered **content key**, the **install / flash / boot** internals (the firmware hook site, the loader
install mechanism), and the **full loader/payload source**. Those stay private for safety - a wrong flash can
brick a camera, and the key is not ours to hand out. See [`../docs/SAFE_RULE.md`](../docs/SAFE_RULE.md) section 2
for the authoritative line. Do not post those in an issue or a PR, and do not add them to this folder.

## Before you touch a camera

Read [`../docs/IMPORTANT_NOTICE.md`](../docs/IMPORTANT_NOTICE.md). Develop and verify **offline first**
(`sim_check.py`); the maintainer does, because the symptom is hard to reproduce by hand. NOVAX9 is an unofficial,
GX9-only community project, not affiliated with Panasonic, with no warranty.

## The bug, in one line

Live view is graded; the stills/encode path is never routed through the colour engine, and the committer only
re-uploads the LUT when a change-detection signature at `request+0xb70` differs. Mirror the live grade onto the
capture path **and** make that signature change on a film switch. The full map and everything we have already
tried (and why it failed) is in [`../docs/DEVELOPER.md`](../docs/DEVELOPER.md) "Where to start".
