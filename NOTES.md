# NOVAX9 - field notes

NOVAX9 opens up in stages, because the GX9 is far riskier to modify than the GX80. These are the first of our
field notes - the low-risk, hands-on findings that help owners and other researchers - shared as the project
goes. More follows with each release. Deeper reverse-engineering internals stay private for now, for safety.

> GX9 only (model MC282). Service mode and firmware work carry risk; read the
> [install guide](https://hoangphi01.github.io/novax9/install.html) first. No warranty - at your own risk.

## GX9 service mode: entry, and how to tell it apart

- **Entry (global GX9):** hold **Playback + AF/AE LOCK + WB** *before* switching power ON, with the mode dial on
  **P**, for about 5 seconds. (A Right-button variant works if the Up chord does not catch.)
- **Service vs normal boot:** service mode shows a **black screen** and enumerates over USB as PID **`2370`**
  (vendor class `ff/a0/b0`). If you instead see live view or a "USB Mode" menu, you are in a normal boot
  (PID `2374` PTP / `2372` MSC) - the combo did not catch; power off and redo the timing.
- **Plug straight into the computer, not a hub** - over a hub the service device often does not enumerate
  reliably.
- **macOS:** no Zadig needed (that is a Windows tool); `pip install --user pyusb libusb-package` is enough.

---

Credit: the Panasonic Lumix firmware-research community, whose shared work made the GX9 port possible.
