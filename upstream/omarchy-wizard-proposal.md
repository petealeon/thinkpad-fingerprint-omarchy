# Proposal: match-on-chip fingerprint support in `omarchy-setup-security-fingerprint`

> **Status: proposal, not submitted upstream.** This is a design sketch with the
> real upstream source (branch `quattro`, fetched 2026-09) as the baseline, and
> notes on the Omarchy 4.6 enrollment panel. It exists so the maintainers (and
> you) can evaluate the change. Nothing here has been sent as a PR. See
> `omarchy-suggestion.md` for the Discussion post.
>
> **Omarchy 4.6 update (see “Omarchy 4.6” below):** enrollment moved into a
> full-screen panel and a privileged helper, `omarchy-setup-security-fingerprint-enroll`.
> The package step is still the blocker, but the fix is now a single exemption
> rather than a daemon swap.

## The gap

`omarchy-setup-security-fingerprint` does the right things for libfprint-backed
readers:

1. `omarchy-hw-fingerprint` (sysfs) detects a reader — and it *does* match our
   `06cb:009a`, since `06cb` is in its `fingerprint_vendors` list and the reader
   has no kernel driver bound.
2. It installs `libfprint-git fprintd usbutils`.
3. It runs `fprintd-enroll`.

Step 3 fails on Synaptics/Validity **match-on-chip** readers with
`No devices available`, because upstream libfprint does not drive them. The
wizard then prints "Enrollment failed. Please try again." and exits — with the
stock stack installed and no way forward.

The same class includes other `06cb:xxxx` Prometheus sensors. They work with the
AUR **python-validity + open-fprintd + fprintd-clients-git** stack, which speaks
the sensor firmware's protocol directly. (Verified end-to-end on a ThinkPad
T480s: sudo, polkit, lock screen, SDDM.)

## Why this can't be "just another libfprint driver"

Match-on-chip sensors do enrollment *and* matching inside the sensor firmware.
There is no libusb-side image to hand to libfprint's matching pipeline, so the
Goodix/Elan "add a driver to libfprint" route does not apply. The host side is a
different daemon (`open-fprintd`) that python-validity feeds. That means Omarchy
would be swapping daemons, not adding a driver.

## Proposed change (sketch)

> This sketch predates the 4.6 panel. Read the smaller exemption in “Omarchy
> 4.6” below as the current recommendation; keep this for the daemon-swap
> background.

Add a fallback after the libfprint install, before enrollment:

```bash
# Returns 0 when a Synaptics/Validity reader (06cb) is present.
omarchy-hw-validity() {
  local usb_devices_path="${OMARCHY_USB_DEVICES_PATH:-/sys/bus/usb/devices}" dev
  for dev in "$usb_devices_path"/*; do
    [[ -r $dev/idVendor ]] || continue
    [[ $(<"$dev/idVendor") == "06cb" ]] && return 0
  done
  return 1
}

if omarchy-pkg-missing libfprint-git fprintd usbutils; then
  sudo pacman -S --needed --noconfirm --ask 4 -- libfprint-git fprintd usbutils
fi

# libfprint cannot drive match-on-chip 06cb readers. When one is present but
# fprintd sees no device, use the python-validity stack instead.
if omarchy-hw-validity && ! fprintd-list "$USER" 2>/dev/null | grep -q '/net/reactivated/Fprint/Device'; then
  echo "Detected a match-on-chip fingerprint reader unsupported by libfprint."
  echo "Switching to the python-validity stack..."
  sudo pacman -R --noconfirm fprintd
  # NOTE: the AUR step cannot run as root (see open question 1).
  yay --sudo=pkexec --noconfirm --needed -S python-validity
  sudo systemctl enable --now python3-validity.service
  sudo systemctl enable python3-validity-suspend-hotfix.service \
      open-fprintd-suspend.service open-fprintd-resume.service
  # then continue to the existing enroll/verify/PAM path unchanged
fi
```

`setup_pam_config` / `setup_lock_fingerprint_pam` need no changes — they only
touch `pam_fprintd.so` and the PAM files, which the new stack also provides.

## Omarchy 4.6: the panel and its helper

4.6 replaced the terminal flow with `Setup > Security > Fingerprint`, a
full-screen panel (`/usr/share/omarchy/shell/plugins/panels/fingerprint/`) that
calls `omarchy-setup-security-fingerprint-enroll` through `pkexec`. The helper
enrolls one named finger with `fprintd-enroll -f <finger>`, verifies it, then
calls `omarchy-apply-fingerprint-pam` and `omarchy-apply-lock`. The
first-run invitation opens the same panel.

The only incompatible step is still packages:

```bash
libfprint_owner=$(pacman -Qqo /usr/lib/libfprint-2.so.2)   # -> libfprint
if [[ $libfprint_owner != libfprint && $libfprint_owner != libfprint-git ]]; then
  packages=(fprintd usbutils)          # existing TOD-fork exemption
else
  packages=(libfprint-git fprintd usbutils)
fi
```

That exemption exists so vendor libfprint forks are not overwritten. A
python-validity install looks like stock `libfprint` to this test, so the helper
tries to install `fprintd`, which `Conflicts With: fprintd-clients-git`.
`open-fprintd` and `python-validity` depend on `fprintd-clients`, so pacman
refuses and `--noconfirm` takes the safe “no”.

### Smallest 4.6-friendly change

Extend the exemption to the daemon side. If the machine is already running
`open-fprintd` (or the activation file is not owned by `fprintd`), skip the
package step entirely and use the live daemon:

```bash
if [[ $(pacman -Qqo /usr/share/dbus-1/system-services/net.reactivated.Fprint.service 2>/dev/null) == open-fprintd ]] \
   || pacman -Q open-fprintd >/dev/null 2>&1; then
  packages=()          # python-validity/open-fprintd already own the stack
fi
```

With that, the rest of the 4.6 panel works on this sensor as-is:

- `fprintd-enroll -f right-index-finger` → python-validity maps the name to
  ANSI position 2.
- `fprintd-list` returns the same lowercase names the panel's
  `EnrollmentModel.js` parses, and `-f any` is never sent.
- `fprintd-verify` identifies against the on-chip template.
- `omarchy-apply-lock` writes the lock PAM file and resume hook the stack uses.

Two caveats for maintainers:

1. **Dual-boot.** Windows-enrolled templates are reported as
   `WINBIO_FINGER_UNSPECIFIED_POS_##`, which the panel's `[a-z-]*` parser does
   not recognise as an enrolled finger. The panel would then suggest enrolling
   `right-index-finger`, creating a Linux-only record that Windows Hello will
   not accept. The panel should either hide the “not enrolled” suggestion when
   the daemon reports non-fprint names, or link to the Windows-interop note.
2. **Removal.** `omarchy-remove-security-fingerprint` drops
   `fprintd libfprint libfprint-git` and runs `fprintd-delete`. On this stack
   that erases on-chip templates (including Windows') and can break
   `fprintd-clients-git`. Removal needs the same open-fprintd exemption.

## Open questions for maintainers

1. **AUR in a `requires-sudo` script.** `omarchy-setup-security-fingerprint`
   runs with `requires-sudo=true`; `yay` refuses to build AUR packages as root.
   Options: (a) package python-validity/open-fprintd in `omarchy-pkgs` and use
   `omarchy-pkg-add`; (b) `runuser -u "$SUDO_USER" -- yay ...`; (c) leave the
   stack to the community recipe and have the wizard *point* to it. This is the
   main decision; everything else is mechanical.
2. **Detection breadth.** `06cb` covers both libfprint-supported Synaptics
   readers and match-on-chip ones. The `fprintd-list` probe above only falls
   back when libfprint genuinely sees nothing, which keeps working readers on
   the stock path.
3. **Removal symmetry.** `omarchy-remove-security-fingerprint` currently drops
   `fprintd libfprint libfprint-git`. It would also need to drop
   `python-validity open-fprintd fprintd-clients-git` and disable the four
   units, or a removal leaves the AUR stack behind.

## If the full change is too much

The smallest useful upstream step is documentation: a note in the manual that
match-on-chip `06cb:xxxx` readers need the python-validity stack, with a link to
the community recipe (`upstream/manual-37-note.md`). That unblocks affected
users without touching installer policy.
