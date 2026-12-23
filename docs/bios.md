# BIOS / firmware prerequisites — HP ZBook Ultra G1a

Do this **before** running `./install.sh`. Three firmware settings decide
whether the install succeeds and whether the machine sleeps properly afterwards.

Verified on **HP ZBook Ultra G1a 14 inch Mobile Workstation PC**, BIOS
**X89 Ver. 01.04.05**, and re-checked on **X89 Ver. 01.06.02**. Enter setup with **F10** during POST (**Esc** for the
boot menu).

```mermaid
flowchart TD
    A(["F10 — BIOS setup"]) --> B["Secure Boot: DISABLE"]
    B --> C["TPM: HIDE<br/>+ clear on next boot"]
    C --> D["Pluton: DISABLE"]
    D --> E(["install Linux<br/>./install.sh"])
    E --> F["F10 again"]
    F --> G["Pluton: RE-ENABLE"]
    G --> H(["s0i3 sleep works"])

    classDef pre  fill:#3d3416,stroke:#fbbf24,color:#fff
    classDef post fill:#1a3d2e,stroke:#4ade80,color:#fff
    class B,C,D pre
    class G,H post
```

> **The one thing people get wrong:** Pluton is disabled *only for the
> installation* and must be **turned back on afterwards**, or the laptop will
> not enter `s0i3` modern standby — it will burn battery in suspend or fail to
> resume cleanly.

---

## 1. Secure Boot — disable

This was originally required for the unsigned DKMS webcam module, which
Secure Boot with module signing enforced refuses to load. Since kernel 7.2 the
webcam driver is in-tree and halomarchy installs no out-of-tree modules, but
any out-of-tree kernel module still needs either Secure Boot off or your own
MOK enrolment.

**Security → Secure Boot Configuration → Secure Boot: Disable**

Exact menu wording varies between BIOS revisions; the setting lives under
Security on this platform.

**Verify from Linux:**

```bash
bootctl status | grep -i "secure boot"
# Secure Boot: disabled (setup)
```

`disabled (setup)` means Secure Boot is off *and* the platform is in Setup
Mode — expected after clearing keys. Plain `disabled` is equally fine.

---

## 2. TPM — hide, and clear on next boot

**Security → TPM Device: Hidden**
**Security → Clear TPM on next boot: Enable** (one-shot; the firmware resets it)

Clearing removes stale ownership and sealed secrets left by a previous OS —
notably BitLocker or a prior Linux LUKS-TPM binding, which will otherwise fail
to unseal and can block boot.

**Verify from Linux:**

```bash
ls /dev/tpm*            # No such file or directory
ls /sys/class/tpm/      # empty
bootctl status | grep -i tpm2
# TPM2 Support: no
```

All three confirm the TPM is genuinely hidden from the OS, not merely disabled.

> If you later want TPM-backed LUKS unlocking, un-hide it *after* installation
> and re-enrol — but expect to redo the enrolment, since clearing invalidated
> anything previously sealed.

---

## 3. Pluton — disable for install, re-enable after

Microsoft Pluton is the on-die security processor on AMD Ryzen AI. On this
platform it is entangled with both the TPM path and the power-management path.

### Before installing

**Security → Pluton Security Processor: Disable**

Leaving it enabled during installation can present a TPM the installer tries to
bind to, and can interfere with clearing TPM state.

### After installing — turn it back on

**Security → Pluton Security Processor: Enable**

This step is **required for sleep**. With Pluton disabled, the platform does
not negotiate `s0i3` (modern standby / S0ix) correctly and suspend behaves
badly — high drain, or a resume that hangs.

**Verify from Linux:**

```bash
cat /sys/power/mem_sleep
# [s2idle]

cat /sys/power/state
# freeze mem disk
```

`s2idle` selected is the Linux side of `s0i3`. This machine reports
**`[s2idle]`** with no `deep` option, which is correct — Ryzen AI MAX platforms
implement modern standby, not S3.

Check it actually reaches the low-power substate after a suspend cycle:

```bash
sudo dmesg | grep -iE 'amd_pmc|s0i3|Last Suspend'
# amd_pmc: SMU idlemask: ...  /  suspend duration reported
```

If `amd_pmc` reports the platform never entered the deepest state, Pluton being
off is the first thing to check.

---

## 4. VRAM carve-out — keep it small (4 GB)

The iGPU has no memory of its own. The BIOS reserves a fixed slice of RAM as
"dedicated" VRAM, and the GPU borrows the rest through GTT as it needs it (see
[architecture.md](architecture.md#memory-the-number-that-actually-constrains-you)).
A large carve-out is memory the CPU can never use, so this laptop keeps it at
**4 GB** and lets GTT do the work: the local model, games and the desktop all
share the same pool.

---

## Order of operations

| Stage | Secure Boot | TPM | Pluton |
|---|---|---|---|
| Before install | disabled | hidden + clear next boot | **disabled** |
| Installing | disabled | hidden | disabled |
| After install | disabled | hidden | **enabled** |

Secure Boot and TPM keep their install-time values. Only Pluton changes back.

---

## Related firmware notes

- **BIOS updates** can silently reset these. Re-check all three after any HP
  firmware update, especially Pluton.
- **`fwupd`** can update this machine's firmware from Linux
  (`fwupdmgr get-devices`, `fwupdmgr update`). Re-verify the settings after.
- The **webcam** uses the ISP4 driver, in-tree since kernel 7.2. On older
  kernels it was an unsigned DKMS module, which is why this guide turns Secure
  Boot off. The `webcam` module that handled it was removed on 2026-12-23; see
  [decisions.md](decisions.md) §12 for the history.
- Nothing in this repository changes firmware settings. `install.sh` will not
  touch your BIOS — these steps are manual, by design.
