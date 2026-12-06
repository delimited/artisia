# artisia

Rebuild my ThinkPad P16 Gen 2 (Intel + NVIDIA hybrid) on Debian 13 "trixie" from scratch.
Idempotent: safe to rerun any time, and rerunning is how changes get applied.

## 1. Install Debian

1. Download the **amd64 netinst** ISO from debian.org and check it against `SHA512SUMS` + `SHA512SUMS.sign`.
2. Write it to USB (`dd` or GNOME Disks). Leave Secure Boot on.
3. Boot it, highlight *Graphical install*, press `e`, and add this to the end of the `linux` line
   (before the ` ---`), then press Ctrl+X:

   ```
   url=https://raw.githubusercontent.com/delimited/artisia/main/preseed/install.cfg
   ```

4. Answer the remaining questions. [`preseed/install.cfg`](preseed/install.cfg) handles two things:
   - **Minimal GNOME**: `gnome-core` rather than tasksel's GNOME task, which brings LibreOffice,
     Evolution, Shotwell and more. There's no software-selection screen.
   - **Separate `/home`**: encrypted LVM with `root` (100 GB), `swap` (8 GB) and `home` (the rest)
     as separate logical volumes. Edit the sizes in the preseed before installing if you want.
     Docker and Flatpaks live on root.

   It still asks you to pick the disk, set the encryption passphrase and confirm the writes.
   **Leave the root password blank** so your user gets sudo. Use hostname `artisia`.

### Reinstalling without losing `/home`

The installer can't reuse an existing encrypted volume by itself, so a reinstall means unlocking
it by hand and partitioning manually. **Back up `/home` first anyway.**

1. Boot as above, but with `url=…/preseed/reinstall.cfg`.
2. When *Partition disks* appears, press Ctrl+Alt+F2, press Enter, and unlock the volume:

   ```
   blkid | grep crypto_LUKS          # normally /dev/nvme0n1p3
   cryptsetup luksOpen /dev/nvme0n1p3 nvme0n1p3_crypt
   vgchange -ay
   rm -f /var/lib/partman/filesystems_detected
   ```

3. Return to the installer with Ctrl+Alt+F5 (graphical) or Ctrl+Alt+F1 (text). Choose
   *Go Back*, then *Partition disks* again, then *Manual*:

   | Volume | Use as | Format? | Mount |
   |---|---|---|---|
   | EFI partition | EFI System Partition | yes | |
   | 1 GB partition | ext4 | yes | `/boot` |
   | `…-vg/root` | ext4 | **yes** | `/` |
   | `…-vg/home` | ext4 | **no, keep existing data** | `/home` |
   | `…-vg/swap` | swap area | | |

   Check the summary before writing: `home` should show `K` (keep), not `F` (format).
4. Create the **same username**. It gets uid 1000 again, so your files keep their owner.
   The preseed writes `/etc/crypttab` and rebuilds the initramfs at the end, because the
   installer doesn't do that for a volume it didn't create.
5. Run the bootstrap again. It finds the existing clone in `~/src/artisia` and pulls it.

## 2. Bootstrap

```bash
sudo apt install -y curl
curl -fsSL https://raw.githubusercontent.com/delimited/artisia/main/bootstrap.sh | bash
```

This installs Ansible, clones the repo to `~/src/artisia`, and runs the playbook.
The clone uses HTTPS, because your SSH keys aren't available yet (they're in KeePassXC).
Keep this repo **free of secrets** so it can stay public.

## 3. Manual steps (once)

- **Secure Boot + NVIDIA**: if the playbook says so, run `sudo mokutil --import /var/lib/dkms/mok.pub`,
  set a one-time password, reboot, choose *Enroll MOK*.
- **Reboot**, then log out/in for the `docker` group to apply.
  `echo $XDG_SESSION_TYPE` should print `wayland`. If it says `x11`, check that
  `/proc/driver/nvidia/params` shows `PreserveVideoMemoryAllocations: 1`.
- Enrol a fingerprint: *Settings → Users → Fingerprint Login*. It unlocks the login and lock screens; sudo still asks for the password.
- Open JetBrains Toolbox from the app grid (it lives in `~/.local/share/JetBrains/Toolbox/bin`), then install IntelliJ from it.
- Restore the KeePassXC database, then switch the remote to SSH:
  `git -C ~/src/artisia remote set-url origin git@github.com:delimited/artisia.git`
- With the KeePassXC SSH agent enabled, rerun `ansible-playbook site.yml -K --tags dotfiles`
  to clone the private `~/src/brain` and link its Claude Code config. Then:
  - create `~/.config/git/local` with your `[user]` name, email and signing settings
    (the public dotfiles repo includes it but can't hold it);
  - switch the dotfiles remote to SSH:
    `git -C ~/src/dotfiles remote set-url origin git@github.com:delimited/dotfiles.git`;
  - run `cr` once and log in (the clean-room Claude Code session keeps its own login).
- Sign in to Claude Desktop, Firefox Sync, Thunderbird, Spotify.
- Add the Brother DCP-L2627DW in *Settings → Printers* (driverless; scanning works in Document Scanner).
- PIA VPN (optional): Linux installer from privateinternetaccess.com.

## Day-to-day

```bash
cd ~/src/artisia
ansible-playbook site.yml -K                 # everything
ansible-playbook site.yml -K --tags java     # one role
ansible-playbook site.yml -K --check --diff  # dry run
```

Roles: `base`, `nvidia`, `java`, `docker`, `ai`, `devtools`, `dotfiles`, `desktop`
(plus `extrepo`, which the others import to add their apt repos).
Package lists live in `group_vars/all.yml`. That's usually the only file to edit.
GNOME defaults (dark style, window buttons, enabled extensions, terminal fonts) are in `gnome_settings` there.
They're system-wide defaults, so anything you change in Settings wins.
To find a setting's name, change it in Settings while running `dconf watch /`.

Docker starts on first use rather than at boot (`docker.socket`), so containers with a restart policy only come back after the first `docker` command.

Local models run on the NVIDIA GPU (12 GB VRAM) through Docker Model Runner. Models come from Docker Hub's `ai/` namespace or Hugging Face (`hf.co/...`) and are kept in a Docker volume, so they don't survive a reinstall.
The dGPU stays powered while a model is loaded.

```bash
docker model pull ai/qwen3          # download a model
docker model run ai/qwen3 "hello"   # one-off prompt (drop the prompt for a chat)
docker model ls                     # downloaded models
docker model ps                     # models loaded right now
curl localhost:12434/engines/v1/models   # OpenAI-compatible API for other tools
```

Boot shows a Plymouth splash (the Lenovo logo and a spinner) with the GRUB menu hidden: hold Esc right after the logo appears to get the menu.

Nothing checks for package updates in the background (the apt timers and GNOME Software's checks are off), so update by hand.
Firmware metadata from LVFS still refreshes weekly, and a GNOME notification appears (Mondays, or at the next login) when it lists firmware updates.
The NVIDIA driver is held to `nvidia_driver_branch`; another notification (also Mondays) says when NVIDIA moves its production branch on, once its Debian repo has the matching pinning package. Change the variable, rerun the playbook, then `sudo apt full-upgrade`.

```bash
sudo apt update && sudo apt upgrade
flatpak update
fwupdmgr get-updates && fwupdmgr update
```

## What's where

Third-party apt repos come from Debian's [extrepo](https://salsa.debian.org/extrepo-team/extrepo-data)
list (extrepo name in brackets). If a vendor rotates its key, run `sudo extrepo update <name>`.

| Thing | Source |
|---|---|
| OpenJDK 25, Maven, Ptyxis (default terminal), ansible-lint, Stow, gitleaks | Debian main |
| NVIDIA driver (production branch, open kernel modules) | developer.download.nvidia.com (`nvidia-cuda`), pinned to `nvidia_driver_branch` |
| Docker CE, Docker Model Runner | download.docker.com (`docker-ce`) |
| NVIDIA Container Toolkit | developer.download.nvidia.com (`nvidia-cuda`) |
| VS Code | packages.microsoft.com (`vscode`) |
| Claude Desktop | downloads.claude.ai (`anthropic-claude-desktop`) |
| Claude Code CLI | downloads.claude.ai, stable channel (`anthropic-claude-code`) |
| GitHub CLI (`gh`) | cli.github.com (`github-cli`) |
| Firefox | packages.mozilla.org, pinned over ESR (`mozilla`) |
| Spotify, Foliate, Papers | Flathub |
| IntelliJ | JetBrains Toolbox |
| Shell, git and Claude Code config | [delimited/dotfiles](https://github.com/delimited/dotfiles) in `~/src/dotfiles`, linked with Stow |
| Knowledge base, Claude Code router and skills | delimited/brain (private) in `~/src/brain`, linked with Stow |
| JetBrainsMono Nerd Font (Ptyxis, GNOME Terminal) | Nerd Fonts GitHub release, pinned by checksum |
