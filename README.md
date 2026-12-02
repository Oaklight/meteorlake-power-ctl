# meteorlake-power-ctl

Power profile manager for Intel Meteor Lake laptops on Linux. Atomically switches between three profiles, controlling the active power backend (PPD or TLP), SMT, intel-lpmd, P-core parking, and display refresh rate.

Tested on ThinkPad X1 Carbon Gen 12 (Core Ultra 7 155H) with Arch Linux.

## Profiles

| Profile | Turbo | SMT | Cores | Hz | EPP | Platform | PkgWatt |
|---------|-------|-----|-------|-----|-----|----------|---------|
| **boost** | on | on | 6Px2+8E+2LP (22T) | 120 | performance | performance | ~12W |
| **performance** | on | on | 6Px2+8E+2LP (22T) | 120 | balance_performance | balanced | ~8W |
| **balanced** | on 80% | off | 6P+8E+2LP (16T) | 60 | balance_power | balanced | ~5W |
| **power-saver** | off | off | 2P+4E+2LP (8T) | 60 | power | low-power | ~3.7W |

**boost** is for short bursts (compilation, benchmarks) — fans run at maximum, CPU unconstrained. Not in the auto AC/battery cycle; must be selected manually.

## Install

### From AUR

```bash
# Using any AUR helper, e.g.:
paru -S mtl-power-ctl
# or: yay -S mtl-power-ctl
```

### Manual

```bash
git clone https://github.com/oaklight/meteorlake-power-ctl.git
cd meteorlake-power-ctl
sudo make install
sudo power-ctl install   # deploy udev hooks for auto AC/battery switching
```

## Usage

```bash
# Cycle through profiles (performance → balanced → power-saver → ...)
sudo power-ctl toggle

# Set a specific profile
sudo power-ctl toggle balanced
sudo power-ctl toggle power-saver
sudo power-ctl toggle performance

# Show current status (no sudo needed)
power-ctl status

# Show version
power-ctl --version
```

`power-ctl` auto-detects the backend: PPD when `powerprofilesctl get` works, otherwise TLP. `power-ctl status` shows the active backend.

### Automatic AC/battery switching

After `sudo power-ctl install`, udev rules and systemd services are deployed:

- **Plug AC** → switches to `performance` (only if currently on `balanced`)
- **Unplug AC** → switches to `balanced` (only if currently on `performance`)
- **Manual selections are never overridden** — if you chose `power-saver`, `boost`, or manually set `balanced` on AC, plug/unplug events won't change it

Notifications show the power source: `performance (AC)`, `balanced (Battery)`, etc.

The mechanism is:

```
udev power_supply event
  → systemd starts power-ctl-on-{ac,battery}.service (async, non-blocking)
    → power-ctl on-ac / power-ctl on-battery
```

Using `TAG+="systemd"` + `SYSTEMD_WANTS` instead of udev `RUN` because power-ctl needs time to unpark CPUs, restart lpmd, and switch display refresh rate — udev `RUN` has a short timeout and blocks the event queue.

### Keybinding (niri example)

```kdl
// In ~/.config/niri/config.kdl

// Interactive profile selector popup
Mod+B { spawn "kitty" "--class" "power-selector" "--title" "Power Profile"
    "-o" "remember_window_size=no" "-o" "initial_window_width=52c"
    "-o" "initial_window_height=12c" "-o" "confirm_os_window_close=0"
    "/path/to/power-profile-selector"; }

// Quick status popup
Mod+Shift+B { spawn "kitty" "--class" "power-status" "--title" "Power Status"
    "-o" "remember_window_size=no" "-o" "initial_window_width=52c"
    "-o" "initial_window_height=14c" "-o" "confirm_os_window_close=0"
    "sh" "-c" "power-ctl status; echo; read -n1"; }

// Float the popup windows
window-rule {
    match app-id="power-selector"
    match app-id="power-status"
    open-floating true
    open-focused true
}
```

For passwordless sudo, add to `/etc/sudoers.d/power-ctl`:

```
youruser ALL=(ALL) NOPASSWD: /usr/bin/power-ctl
```

## Requirements

- Python ≥ 3.10
- [power-profiles-daemon](https://gitlab.freedesktop.org/upower/power-profiles-daemon) — power profile backend (preferred)
- [libnotify](https://gitlab.gnome.org/GNOME/libnotify) — desktop notifications
- [upower](https://upower.freedesktop.org/) — battery info

### Optional

- [TLP](https://linrunner.de/tlp/) — fallback power profile backend
- [intel-lpmd](https://github.com/intel/intel-lpmd) — Low Power Mode Daemon for LP E-core scheduling
- [niri](https://github.com/YaLTeR/niri) — display refresh rate switching via IPC

## How it works

Each profile applies settings atomically in the correct order:

1. **Unpark all CPUs** + enable SMT (so topology detection works on full core set)
2. **Classify CPUs** — P-core (has SMT sibling), E-core, LP E-core (by base_frequency)
3. **Park selected cores** — power-saver parks 5 physical P-cores + 4 E-cores
4. **Disable SMT** (balanced/power-saver) — parked siblings also go offline
5. **PPD/TLP backend** — switch power profile; TLP also sets EPP, turbo, platform profile, GPU, WiFi power save
6. **intel-lpmd** — write per-profile thresholds and restart daemon
7. **Display** — switch eDP refresh rate via niri IPC (120Hz / 60Hz)

### Why park P-cores?

On Meteor Lake, P-cores have high leakage current even in C6 idle state. The 155H has 6 P-cores that collectively consume ~1.4W at idle. Parking them (offlining via sysfs) forces the scheduler to use only E-cores and LP E-cores, reducing package power from ~5W to ~3.7W.

### Why disable SMT on battery?

HyperThreading prevents P-cores from entering deep C-states (C6) because both sibling threads must be idle simultaneously. Disabling SMT simplifies the scheduler topology from P×2+E+LP to P+E+LP and improves C-state residency. Intel removed HT from Arrow Lake and Lunar Lake for similar reasons.

### Why not use max_perf_pct to limit frequency?

With turbo off, `max_perf_pct` is relative to base frequency (1.4GHz on 155H P-cores), so 80% = 1.12GHz — too slow for interactive use. Instead, balanced keeps turbo on but caps at 80% of turbo max (~3.6GHz), giving burst capability without sustained high power draw.

## Meteor Lake C-state notes

- Core C-state path: C1E → C6 → C10 (no C3/C7/C8/C9)
- Package C-state path: PC2 → PC6 → PC8 → PC10 (no PC3)
- **PC6+ is only reachable during s2idle suspend**, not during normal idle. `Pkg%pc6=0` is architectural, not a bug.
- S0ix is boot-dependent due to CSME firmware initialization differences.

## S0ix / Modern Standby setup (X1C Gen 12)

This machine exposes only S0 (`s2idle`) and S4; `/sys/power/mem_sleep` reports `[s2idle]`. Hibernate is not usable on this model. The goal is S0ix (SLP_S0) during s2idle, not S3. A `power-ctl` profile reduces runtime power but does not by itself make suspend enter S0ix.

### Why s2idle can fail

`pin-xe-irq.service` pins the xe GPU interrupt to cpu12 and writes `disable=1` to cpu12 C6/C10 to avoid Meteor Lake xe TLB-invalidation timeouts. One logical CPU stuck in C1E prevents Package C10, and without Package C10 the PMC cannot enter S0ix.

### Required sleep hook

Install `/usr/lib/systemd/system-sleep/99-xe-c10-s0ix`. systemd 262 on this machine scans `/usr/lib/systemd/system-sleep/`, not `/etc/systemd/system-sleep/`:

```bash
#!/bin/bash
set -u

CPU=12
STATE_ROOT="/sys/devices/system/cpu/cpu${CPU}/cpuidle"

case "${1:-}" in
	pre)
		[[ "${2:-}" == suspend ]] || exit 0
		for st in "$STATE_ROOT"/state[0-9]*; do
			idx=${st##*state}
			if (( idx >= 2 )); then
				echo 0 >"$st/disable" 2>/dev/null || true
			fi
		done
		logger -t xe-s0ix "pre: enabled C6/C10 on cpu${CPU}"
		;;
	post)
		[[ "${2:-}" == suspend ]] || exit 0
		/usr/local/bin/pin-xe-irq >/dev/null 2>&1 || true
		logger -t xe-s0ix "post: restored xe IRQ pin and cpu${CPU} C-state block"
		;;
esac
```

Make it executable with `chmod +x`. The hook releases cpu12 only during suspend and restores the workaround on resume. Do not remove the xe IRQ pin permanently: it prevents GPU TLB timeouts. The NMI watchdog is intentionally left enabled for panic traces.

### Verify

Use a real lid close or `systemctl suspend`. `rtcwake -m mem` bypasses systemd sleep hooks and will not run this hook.

Read the PMC counters before suspend and after resume:

```bash
sudo cat /sys/kernel/debug/pmc_core/slp_s0_residency_usec
sudo grep 'Package C10' /sys/kernel/debug/pmc_core/package_cstate_show
sudo grep 'Package C2' /sys/kernel/debug/pmc_core/package_cstate_show
```

The counters are cumulative, so compare deltas within one boot. A successful cycle raises SLP_S0 and Package C10 by about the suspend duration while Package C2 barely moves. One verified 4686 s lid-close suspend gave SLP_S0 +4678.68 s (99.844%) and Package C10 +4682.32 s (99.921%).

S0ix on this platform is intermittent: another lid-close stayed in Package C2 with both SLP_S0 and PC10 at zero. If the counters do not move, check that the hook is under `/usr/lib/systemd/system-sleep/`, that all CPUs entered C10, and that the xe workaround was restored after resume.

## License

MIT
