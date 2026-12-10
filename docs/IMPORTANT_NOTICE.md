# IMPORTANT NOTICE

**Read this before using anything here.** NOVAX9 is an unofficial, community firmware mod for the Panasonic
LUMIX **GX9 (model MC282) only**. It is experimental. Modifying camera firmware and entering service mode carry
real risk - including a permanently bricked camera. Everything here is provided as-is, with **no warranty**; you
use it **entirely at your own risk**, and it is **not affiliated with or endorsed by Panasonic**. Never install
it on a GX80 / GX85 / GX7 Mark II.

NOVAX9 opens up in stages, because the GX9 is far riskier to modify than the GX80. Below are the first of our
field notes - the low-risk, hands-on findings that help owners and other researchers - shared as the project
goes. Deeper reverse-engineering internals stay private for now, for safety. More follows with each release.

> Install steps are in the [install guide](https://hoangphi01.github.io/novax9/install.html). Full battery; never
> interrupt a firmware flash.

> [!CAUTION]
> **`GX9__V15.bin` is NOT Panasonic's stock firmware** - it is the modified NOVAX9 build. You must **set the
> policy first** (the one-time unlock, Step 3 of the install guide) before flashing it; flashing it on a camera
> that has not been unlocked can fail or throw an error. Always do the steps in order - unlock, then flash. The
> filename has two underscores (`GX9__V15.bin`) - Panasonic's exact format, type it exactly.

> [!CAUTION]
> **Boot loop with a clicking or clunking sound - stop at once.** If the camera is stuck restarting and you hear
> a repeated click from inside, power is cycling the **IBIS** (sensor-stabiliser) actuator over and over, which
> can damage the hardware for good. Take the **battery and the SD card out together immediately**, wait about
> **20 seconds**, then put **only the battery** back (no card). Do not let it keep looping.

## GX9 service mode: entry, and how to tell it apart

- **Entry (global GX9):** hold **Right (the WB button) + Playback + AF** *before* switching power ON, with the
  mode dial on **P**; then, once it is on, press **AF + SET + Left**. From there you reach the service menu
  (ROM BACKUP, etc.). On the GX9 the right 4-way button doubles as WB, so "Right" and "WB" are the same button.
- **Service vs normal boot:** service mode shows a **black screen** and enumerates over USB as PID **`2370`**
  (vendor class `ff/a0/b0`). If you instead see live view or a "USB Mode" menu, you are in a normal boot
  (PID `2374` PTP / `2372` MSC) - the combo did not catch; power off and redo the timing.
- **Plug straight into the computer, not a hub** - over a hub the service device often does not enumerate
  reliably.
- **macOS:** no Zadig needed (that is a Windows tool); `pip install --user pyusb libusb-package` is enough.

---

Credit: the Panasonic Lumix firmware-research community, whose shared work made the GX9 port possible.
