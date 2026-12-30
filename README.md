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
- Set up Jellyfin and the Fire Stick: see [Watching on the TV](#watching-on-the-tv-jellyfin).
- Add the Brother DCP-L2627DW in *Settings → Printers* (driverless; scanning works in Document Scanner).
- Blender: in *Edit → Preferences → System → Cycles Render Devices*, choose *OptiX* and tick the RTX card, then set
  *Render → Device* to *GPU Compute* in each scene that uses Cycles. A loaded local model takes most of the 12 GB of
  VRAM, so free it first with `docker model unload ai/laguna-xs-2.1:q4_K_M`.
- PIA VPN (optional): Linux installer from privateinternetaccess.com.

## Day-to-day

```bash
cd ~/src/artisia
ansible-playbook site.yml -K                 # everything
ansible-playbook site.yml -K --tags java     # one role
ansible-playbook site.yml -K --check --diff  # dry run
```

Roles: `base`, `nvidia`, `java`, `docker`, `ai`, `jellyfin`, `devtools`, `dotfiles`, `desktop`
(plus `extrepo`, which the others import to add their apt repos).
Package lists live in `group_vars/all.yml`. That's usually the only file to edit.
GNOME defaults (dark style, window buttons, enabled extensions, terminal fonts) are in `gnome_settings` there.
They're system-wide defaults, so anything you change in Settings wins.
To find a setting's name, change it in Settings while running `dconf watch /`.

Docker starts on first use rather than at boot (`docker.socket`), so containers with a restart policy only come back after the first `docker` command.

Boot shows a Plymouth splash (the Lenovo logo and a spinner) with the GRUB menu hidden: hold Esc right after the logo appears to get the menu.

Nothing checks for package updates in the background (the apt timers and GNOME Software's checks are off), so update by hand.
Firmware metadata from LVFS still refreshes weekly, and a GNOME notification appears (Mondays, or at the next login) when it lists firmware updates.
The NVIDIA driver is held to `nvidia_driver_branch`; another notification (also Mondays) says when NVIDIA moves its production branch on, once its Debian repo has the matching pinning package. Change the variable, rerun the playbook, then `sudo apt full-upgrade`.

```bash
sudo apt update && sudo apt upgrade
flatpak update
fwupdmgr get-updates && fwupdmgr update
```

## Local AI

Models run on the NVIDIA GPU (RTX 3500 Ada, 12 GB VRAM) through [Docker Model Runner](https://docs.docker.com/ai/model-runner/),
which the `ai` role installs. It's llama.cpp in a container Docker manages itself (`docker-model-runner`);
you only deal with the `docker model` commands. The first `docker model` command after boot starts Docker,
and the first prompt to a model is slow while it loads.

### Quick reference

The setup: a cloud model (Claude) plans the work. **`claude-local`** is Claude Code running on Laguna, a local
model, and it executes the steps. Everything below is set up by the `ai` role, so rerun the playbook after a reinstall.

```bash
# Once, after a fresh install (models live on /home, so after a reinstall they're usually still there)
ansible-playbook site.yml -K --tags ai
docker model pull ai/laguna-xs-2.1:q4_K_M

# Day to day
cd ~/src/some-project
claude-local                         # Claude Code on Laguna (allow 20–30 s for the first response)
claude-local -p "make test_foo pass" # one-off, non-interactive
chat-local                           # Open WebUI in the browser, for trying and comparing models

# Checking on it
docker model ps                      # is a model loaded, and until when
nvidia-smi                           # about 11 GB in use while Laguna is loaded
docker model configure show ai/laguna-xs-2.1:q4_K_M   # settings applied? ([] means no)
docker model unload ai/laguna-xs-2.1:q4_K_M           # free the GPU and RAM, e.g. on battery
```

If something's wrong:

| Symptom | Fix |
|---|---|
| `not enough GPU memory to load the model (CUDA)` | The model's settings weren't applied. Run `sudo systemctl restart docker-model-configure` (`claude-local` also does this itself) |
| Claude Code warns the model is unrecognized and assumes 1M tokens | You ran `claude` or `docker model launch claude`, not `claude-local` |
| Claude Code exits saying input is needed with `--print` | Same: `docker model launch claude` doesn't work; use `claude-local` |
| A reply fails in Open WebUI; `docker model logs` shows `cudaMalloc failed: out of memory` | Another model is still loaded. `docker model unload --all`, then try again |
| Responses very slow, `nvidia-smi` shows nothing | It's running on the CPU. Check `docker model logs`, then rerun `--tags ai` |
| Changing the model, context size or GPU split | Edit `ai_model_configs` / `ai_claude_model` in `group_vars/all.yml` and rerun `--tags ai`. See [Model settings](#model-settings-context-size-and-gpu-split) |

### Which model

The main model is Poolside's [Laguna XS 2.1](https://poolside.ai/blog/introducing-laguna-xs-2-1)
(`ai/laguna-xs-2.1`). It's for executing engineering tasks that a bigger cloud model has planned.
It's a mixture-of-experts model built for agentic coding: 33B parameters, of which about 3B are used per token.
Its Q4_K_M build is 20.3 GB, so about 10 GB sits on the GPU and the rest in system RAM (see Model settings below).

What limits the choice (as of December 2026):

- **12 GB of VRAM.** Dense models of 20B or more slow down badly once they spill out of VRAM.
  Mixture-of-experts models that use about 3B parameters per token tolerate spilling well.
- **62 GB of RAM**, of which about 15 GB should stay free for the desktop and IDE.
- **Disk space:** models are stored on `/home` (see below), which has plenty.

| Model | Q4 size | Notes |
|---|---|---|
| **`ai/laguna-xs-2.1`** (33B, 3B active) | 20.3 GB | **Main model.** Built for agentic coding. SWE-bench Verified 70.9%, Terminal-Bench 2.0 37.5% (vendor-reported). |
| `ai/qwen3.6` 35B-A3B (3B active) | 23 GB | The best all-rounder in this class. Use it if general Q&A matters more than coding. |
| `ai/gemma4:12b` | 7.3 GB | Fits entirely on the GPU, so it's fast. Good for quick general questions. |
| `ai/qwen3-coder-next` (80B, 3B active) | 48.5 GB | Scores about the same as Laguna for 2.5× the size, so not worth it. |
| `ai/qwen4` 35B-A3B (3B active) | 36 GB | Newest Qwen, but heavy, and its coding scores aren't comparable yet. |
| `ai/devstral-small-2` (24B dense) | 15.2 GB | About 3 GB spills to the CPU, so it's slow. |

Most of these scores are vendor-reported. Check a model on your own tasks before relying on it.
Docker Hub also has some tags that are far too small for their model (e.g. `ai/qwen4:35b-a3b-q8_0` at 2.9 GB).
Compare a tag's size before pulling it.

### Getting models

```bash
docker model pull ai/laguna-xs-2.1:q4_K_M      # the main model
docker model pull ai/gemma4:12b                # optional: a small, fast model for general Q&A
docker model pull hf.co/<user>/<repo>-GGUF     # any GGUF from Hugging Face
docker model ls                                # what's downloaded
docker model rm ai/gemma4:12b                  # delete one
```

Models are stored in `/home/docker-model-runner` (`ai_models_dir`), not on the small root LV.
The `ai` role makes the runner's `docker-model-runner-models` volume a bind to that directory.
Because `/home` survives reinstalls, so do the models: after a reinstall, the playbook points a new volume
at the same directory and `docker model ls` lists them again.
The files there belong to the container's `modelrunner` user (uid 995), so manage models with `docker model`
rather than editing the directory.

### Model settings (context size and GPU split)

Docker Model Runner tries to put every layer of a model on the GPU. A model bigger than the 12 GB of VRAM
then fails with `not enough GPU memory to load the model (CUDA)`. For mixture-of-experts models such as Laguna,
the fix is llama.cpp's `--n-cpu-moe N`, which keeps the expert weights of the first N layers in system RAM.

An executor also needs a large context window (32K tokens or more), because it works through a plan over many steps.
The context cache takes VRAM too.

The runner forgets these settings whenever it restarts, which happens at every reboot.
So they live in `ai_model_configs` in `group_vars/all.yml`, and a `docker-model-configure` service applies them
each time Docker starts. Laguna's entry:

| Setting | Value | Result |
|---|---|---|
| `context_size` | 65536 | Room for an agent harness's own prompt (Claude Code's tool definitions are about 20K tokens) |
| `runtime_flags` | `--n-cpu-moe 26` (of 40 layers) | 11.1 GB VRAM, about 61 tokens/s generating |
| (for comparison) | 32K context with `--n-cpu-moe 24` | 10.7 GB VRAM, about 65 tokens/s |
| (for comparison) | `--cpu-moe` (all experts in RAM) | 3.2 GB VRAM, about 46 tokens/s |
| (for comparison) | `--n-cpu-moe 24` at 64K, or 21 at 32K | doesn't fit, fails to load |

To tune a model or try a new one, set it by hand first. Then copy what works into `ai_model_configs` and rerun
`ansible-playbook site.yml -K --tags ai`.

```bash
docker model unload ai/laguna-xs-2.1:q4_K_M
docker model configure --context-size 131072 ai/laguna-xs-2.1:q4_K_M -- --n-cpu-moe 30   # e.g. trying 128K (untested)
docker model configure show ai/laguna-xs-2.1:q4_K_M      # current settings ([] means none)
```

A bigger context needs a larger N. Lower N until the model fails to load, then go back up a step.
If a model in `ai_model_configs` was pulled after Docker started, or the runner was restarted on its own,
reapply the settings with `sudo systemctl restart docker-model-configure`.

### Chatting

For trying models out and comparing them, use Open WebUI in the browser with **`chat-local`**, which the `ai` role installs:

```bash
chat-local          # start Open WebUI (if needed) and open http://127.0.0.1:3000
chat-local stop     # stop it; chats are kept
chat-local update   # pull a newer Open WebUI, then start
```

The model picker lists every pulled model (`docker model ls`). Some details:

- **One model at a time.** Only one model fits in the 12 GB of VRAM (Laguna takes about 11 GB, and so does
  Gemma at its default 128K context). The runner doesn't unload one model to make room for another; the reply
  just fails. Unload before switching with `docker model unload --all`, or wait 5 idle minutes. For the same reason,
  *+* (two models side by side on one prompt) doesn't work with these models: compare them one after the other.

- **It starts on demand.** It runs only after `chat-local` (no restart policy), like Docker itself. The first start
  pulls the image (about 5 GB, on root) and takes about 30 s; later starts take a few seconds.
- **No login**: it's single-user and published on 127.0.0.1 only. Chats and settings are in `/home/open-webui`
  (`ai_webui_data_dir`), so they survive reinstalls.
- **It uses the runner's OpenAI-compatible API**, so a model gets the context size and GPU split from `ai_model_configs`.
  A model that isn't in there loads with the runner's defaults (every layer on the GPU), so a big one fails to load.
  Set it by hand first (see [Model settings](#model-settings-context-size-and-gpu-split)).
- **Fewer background requests:** follow-up suggestions, tags and autocomplete are turned off, because each one is
  another request to the model after every reply. Chat titles are still generated. These defaults only apply
  on the first start; after that, change them in *Admin Panel → Settings → Interface*.

Or from the terminal:

```bash
docker model run ai/laguna-xs-2.1:q4_K_M "Write a bash one-liner that lists the 10 largest files under /var"
docker model run ai/laguna-xs-2.1:q4_K_M      # interactive chat; /bye to quit
```

### Claude Code on the local model (`claude-local`)

Docker Model Runner only serves the model. To have it execute tasks, run Claude Code against it with `claude-local`,
which the `ai` role installs:

```bash
cd ~/src/some-project
claude-local                 # interactive, like claude
claude-local -p "..."        # one-off, non-interactive (arguments go straight to claude)
```

It runs Claude Code with the model in `ai_claude_model` (Laguna). Before starting, it makes sure Docker and the
runner are up and reapplies the model settings. It also sets the environment Claude Code needs for a local model:

- `ANTHROPIC_BASE_URL` points at the runner's Anthropic-compatible API, with a placeholder `ANTHROPIC_API_KEY`.
- `ANTHROPIC_DEFAULT_HAIKU_MODEL` and `CLAUDE_CODE_SUBAGENT_MODEL` point at Laguna too. Otherwise background tasks
  and subagents would ask the runner for Claude models it doesn't have.
- `CLAUDE_CODE_MAX_CONTEXT_TOKENS` is the model's context size. Without it, Claude Code assumes 1M tokens.

`docker model launch claude` does the first of these only. It also doesn't connect Claude Code to the terminal,
so Claude Code falls into `--print` mode and exits.

What to expect:

- **Slow start:** the first response of a session takes 20–30 s. Laguna has to load (after 5 idle minutes it
  unloads), and it reads Claude Code's own prompt (about 12K tokens of the 64K context) at about 800 tokens/s.
  Later turns are quicker.
- **Warnings at startup:** one says claude.ai connectors are disabled. That's because of the placeholder API key,
  and only applies to this session. Another notice concerns auto mode. In auto mode, the permission checks also
  run on Laguna, a much weaker judge than Claude, so prefer the default mode, which asks you before acting.
- **Write tasks to suit a small model:** give it small, explicit steps with clear success criteria, such as
  "make this test pass" or "run this command", and let the cloud model check the results.

Other tools can use the OpenAI-compatible API at `http://localhost:12434/engines/v1` (no API key), with the model name
that `docker model ls` shows:

```bash
curl http://localhost:12434/engines/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "ai/laguna-xs-2.1:q4_K_M", "messages": [{"role": "user", "content": "hello"}]}'
```

### Managing it

```bash
docker model ps                                # models loaded right now
docker model unload ai/laguna-xs-2.1:q4_K_M    # free the VRAM and RAM
docker model status                            # is the runner up?
docker model logs                              # runner logs, e.g. when a model fails to load
nvidia-smi                                     # check the model really is on the GPU
```

The dGPU stays powered while a model is loaded, which matters on battery. Unload models when you're done with them.

With Laguna loaded, `nvidia-smi` should show about 11.1 GB in use. If it shows nothing while the model answers,
the model is running entirely on the CPU. `docker model logs` should say why, and rerunning
`ansible-playbook site.yml -K --tags ai` reinstalls the CUDA runner. Do the same if `docker model status` says the runner is missing.

## Blender from the shell

`blender` runs the Flatpak, so scripts can generate assets without opening a window:

```bash
blender -b --factory-startup --python make_assets.py -- ~/assets      # your script's own arguments follow '--'
```

`-b` means no window, and `--factory-startup` ignores your saved settings, so every run starts the same. A script
that raises an error makes `blender` exit with status 1. To render with Cycles on the GPU, the script has to
select it, because factory settings use the CPU:

```python
import bpy
prefs = bpy.context.preferences.addons["cycles"].preferences
prefs.compute_device_type = "OPTIX"
prefs.refresh_devices()
for device in prefs.devices:
    device.use = device.type == "OPTIX"
bpy.context.scene.render.engine = "CYCLES"
bpy.context.scene.cycles.device = "GPU"
```

Unload any local model first (`docker model unload ai/laguna-xs-2.1:q4_K_M`): it takes most of the VRAM.

## Watching on the TV (Jellyfin)

[Jellyfin](https://jellyfin.org) serves the videos in `/home/media` to the Fire Stick in the living room, so the
normal TV remote works and no HDMI cable is needed. It only plays video files; for Netflix, iPlayer and so on,
use the Fire Stick's own apps.

```bash
jellyfin-tv         # start it (if needed) and print the address for the TV
jellyfin-tv stop    # stop it and let the laptop sleep again
```

Both may ask for your password. Each time: plug the laptop in, run `jellyfin-tv`, and leave it somewhere ventilated
(the lid can be closed). Then open Jellyfin on the TV. Run `jellyfin-tv stop` afterwards.

### Adding videos

Copy them from a USB drive or your downloads into `/home/media`. These names let Jellyfin find the artwork:

```
/home/media/Films/Paddington (2014)/Paddington (2014).mkv
/home/media/Shows/Bluey (2018)/Season 01/Bluey S01E01.mkv
```

If new videos don't appear, choose *Dashboard → Libraries → Scan All Libraries*.

### Setting up the server (once, and after a reinstall)

1. Run `ansible-playbook site.yml -K --tags jellyfin`, then `jellyfin-tv`.
2. Open <http://localhost:8096> and follow the wizard:
   - create your admin account with a proper password;
   - add a *Movies* library for `/home/media/Films` and a *Shows* library for `/home/media/Shows`;
   - leave remote connections allowed, because the TV counts as one.
3. In *Dashboard → Users*, add a `kids` user without admin rights. Without a password it's easier to use from the
   remote, but anyone on the Wi-Fi can then sign in as `kids` too.
4. If some videos stutter, choose Intel QuickSync (QSV) in *Dashboard → Playback → Transcoding*.

### Setting up the Fire Stick (once)

1. Connect it to the same Wi-Fi as the laptop, not a guest network.
2. Install **Jellyfin for Fire TV** from the Appstore. It needs a Fire OS stick (*Settings → My Fire TV → About*);
   Vega OS ones can't run it.
3. Open it and pick `artisia`. If it isn't listed, enter the address `jellyfin-tv` printed.
4. Sign in as `kids`.

### Good to know

- **The laptop can't sleep while Jellyfin runs**, on battery too: `jellyfin-awake.service` blocks idle and lid-close suspend.
- **The TV can't connect any more?** Check that both are on the same Wi-Fi and run `jellyfin-tv` again. If the address
  has changed, enter the new one in the app, and reserve the laptop's address in the router to stop it changing.
- **It's open to the home network** (port 8096) while it runs, protected only by the Jellyfin accounts. Don't start it on
  public Wi-Fi.
- **Videos survive a reinstall, accounts and watch history don't**: those are in `/var/lib/jellyfin` and `/etc/jellyfin` on root.
- Logs: `sudo journalctl -u jellyfin`.

## What's where

Third-party apt repos come from Debian's [extrepo](https://salsa.debian.org/extrepo-team/extrepo-data)
list (extrepo name in brackets). If a vendor rotates its key, run `sudo extrepo update <name>`.

| Thing | Source |
|---|---|
| OpenJDK 25, Maven, Ptyxis (default terminal), ansible-lint, Stow, gitleaks | Debian main |
| NVIDIA driver (production branch, open kernel modules) | developer.download.nvidia.com (`nvidia-cuda`), pinned to `nvidia_driver_branch` |
| Docker CE, Docker Compose, Docker Model Runner | download.docker.com (`docker-ce`) |
| Open WebUI (`chat-local`) | ghcr.io/open-webui/open-webui, `main` tag, pulled on first start |
| NVIDIA Container Toolkit | developer.download.nvidia.com (`nvidia-cuda`) |
| Jellyfin (`jellyfin-tv`) | repo.jellyfin.org (`jellyfin`) |
| VS Code | packages.microsoft.com (`vscode`) |
| Claude Desktop | downloads.claude.ai (`anthropic-claude-desktop`) |
| Claude Code CLI | downloads.claude.ai, stable channel (`anthropic-claude-code`) |
| GitHub CLI (`gh`) | cli.github.com (`github-cli`) |
| Firefox | packages.mozilla.org, pinned over ESR (`mozilla`) |
| Spotify, Foliate, Papers, Flatseal, VLC, LocalSend, Blender | Flathub |
| IntelliJ | JetBrains Toolbox |
| Shell, git and Claude Code config | [delimited/dotfiles](https://github.com/delimited/dotfiles) in `~/src/dotfiles`, linked with Stow |
| Knowledge base, Claude Code router and skills | delimited/brain (private) in `~/src/brain`, linked with Stow |
| JetBrainsMono Nerd Font (Ptyxis, GNOME Terminal) | Nerd Fonts GitHub release, pinned by checksum |
