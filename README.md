# PSP Go Remote

Turn a PSP Go into a wireless remote for your Mac: the analog stick moves the cursor, the buttons are mouse clicks and keyboard shortcuts, and the PSP microphone dictates into [Superwhisper](https://superwhisper.com).

It has two parts:

- **PSP app** (`psp/`): a homebrew EBOOT that reads the controls and the mic.
- **Mac receiver** (`mac/`): a menu bar app that turns them into mouse, keyboard and audio.

They talk over your local Wi-Fi, or from anywhere through an optional Cloudflare Tunnel. Traffic is end-to-end encrypted with a key that only your PSP and your Mac know.

## Requirements

- **PSP Go** with custom firmware that runs homebrew. [ARK-4](https://github.com/PSP-Arkfive/ARK-4) is recommended; the slide-to-lock feature needs it. Other PSP models work too, they just have no slide.
- **Mac** with macOS 13 or later.
- A **2.4 GHz Wi-Fi network** the PSP can join (WPA2-PSK or WPA). WPA3-only networks will not work.
- Optional: [Superwhisper](https://superwhisper.com) for dictation.

## Quick start

### 1. Get the files

Download the latest zip from [Releases](../../releases) and unzip it. It contains `PSP Go Remote.app`, `install-psp.py` and the PSP files in `psp/`.

Prefer to build it yourself? See [Build from source](#build-from-source).

### 2. Start the Mac app

1. Move `PSP Go Remote.app` to `Applications` and open it. The release is not notarized: if macOS blocks it, open **System Settings → Privacy & Security** and click **Open Anyway** (or run `xattr -dr com.apple.quarantine "/Applications/PSP Go Remote.app"`).
2. Allow it in **System Settings → Privacy & Security → Accessibility**. It needs this to move the mouse and press keys.
3. If macOS asks about the local network or the firewall, allow it.

### 3. Set up the PSP

1. On the PSP, save a Wi-Fi connection in **Settings → Network Settings → Infrastructure Mode**.
2. Connect the PSP to the Mac with USB and turn on **Settings → USB Connection**.
3. In Terminal, from the unzipped folder, run:

   ```sh
   python3 install-psp.py "/Volumes/<your PSP>"
   ```

   This creates a fresh random pairing key, saves it on the Mac (`~/Library/Application Support/PSP Go Remote/remote.cfg`), and copies the app, the key and your Mac's local IP to the PSP.
4. Eject the PSP, then quit and reopen **PSP Go Remote** on the Mac so it picks up the key.
5. On the PSP open **Game → System Storage → PSP Go Remote**. It connects by itself.

Using a different Wi-Fi profile than #1? Add `profile=N` to `remote.cfg` on the PSP (`PSP/GAME/PSPGOREMOTE/remote.cfg`), or switch profiles with ← → on the PSP's retry screen.

## Controls

The rule is the same everywhere: **L = Cmd / back / take**, **R = Shift / forward / put**, on the same button.

| Button | Alone | Hold L | Hold R |
|---|---|---|---|
| Stick | Move cursor (snaps to buttons) | Scroll | — |
| × | Left click / drag | Cut | Shift-click |
| ○ | Right click | Copy | Paste |
| □ | Backspace (hold: whole words) | Undo | Redo |
| △ | Dictate with Superwhisper (hold, or tap to lock; tap again to send) | — | — |
| D-pad | Arrow keys | Jump word / start-end of doc | Select |
| START | Return | Cmd + Return | Shift + Return |
| SELECT | Space (tap) · precise cursor (hold) | Close window | — |
| L / R double tap | Previous / next desktop | | |

**L + R** together: D-pad selects words, × = Select all, ○ = Esc.

Desktop switching uses macOS's own shortcuts: you need at least two Spaces, and **Keyboard → Keyboard Shortcuts → Mission Control → Move left/right a space** must be on.

Closing the PSP Go slide (or the HOLD switch) locks the controls. Open it to unlock.

The Mac menu bar icon lets you toggle the magnetic button snap and Superwhisper's live mode.

## Remote access (optional)

To use the PSP away from home, expose the Mac receiver through a [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/):

1. Create a tunnel with a public hostname (for example `psp.example.com`) that points to `http://localhost:45873`.
2. Reinstall with that hostname:

   ```sh
   python3 install-psp.py "/Volumes/<your PSP>" --tunnel psp.example.com
   ```

With `--mode auto` (the default) the PSP tries your LAN first, then the tunnel. Use `--mode lan` or `--mode tunnel` to force one.

## Security

- PSP and Mac authenticate each other with a 256-bit pre-shared key (HMAC-SHA256 challenge with fresh nonces). Every frame is encrypted with AES-256-GCM.
- There is no public-key crypto in the inner layer, so it stays safe against quantum attacks.
- Over the tunnel, the outer TLS to Cloudflare is not certificate-checked by the PSP. The inner layer is what protects you: Cloudflare and anyone in between only see ciphertext.
- `remote.cfg` holds your key. Never share it or commit it. The PSP screen masks your tunnel hostname by default (`privacy=0` in the PSP's `remote.cfg` shows it).

## Build from source

You need [PSPDEV](https://pspdev.github.io) (with `psp-config` on your `PATH`) and Xcode command line tools.

```sh
# PSP app and slide helper
make -C psp/slidebridge
make -C psp

# Mac app (ad-hoc signed; set CODESIGN_IDENTITY to sign with your own certificate)
CODESIGN_IDENTITY=- sh mac/build.sh "dist/PSP Go Remote.app"
```

Then follow [Set up the PSP](#3-set-up-the-psp). `install-psp.py` copies `psp/EBOOT.PBP` and `psp/slidebridge/slidebridge.prx`.

The UI sounds in `psp/sounds.h` are generated by `tools/gen_sounds.py`.

## Troubleshooting

| Problem | Fix |
|---|---|
| PSP says "Missing remote.cfg" | Run `install-psp.py` again with the PSP connected. |
| "Mac LAN unreachable" | Mac and PSP must be on the same network; allow the app in the macOS firewall; check the Mac's IP didn't change (reinstall to update it). |
| "LAN pairing failed" / "Tunnel pairing failed" | The key on the PSP and the Mac differ. Reinstall, then restart the Mac app. |
| Cursor or keys do nothing | Re-enable the app in **Accessibility** (remove and add it again after updating the app). |
| Desktops don't switch | Turn on the Mission Control "Move left/right a space" shortcuts. |
| Slide lock does nothing | Needs ARK-4 custom firmware, and `slidebridge.prx` next to the EBOOT. |

## Let a coding agent set it up

Paste this into Claude Code (or any coding agent with terminal access) from the cloned repo:

```text
Set up PSP Go Remote from this repository on my Mac and my PSP Go.

1. Read README.md first and follow it. Do not invent steps.
2. Check prerequisites: macOS 13+, python3, Xcode command line tools. If I want to build from
   source, check that PSPDEV is installed (psp-config on PATH); otherwise use the latest GitHub release.
3. Build or download the Mac app, put it in ~/Applications, open it, and tell me exactly
   when I must grant Accessibility permission (you cannot click that for me).
4. Ask me to connect the PSP Go by USB (Settings → USB Connection), find its volume under
   /Volumes (it contains PSP/GAME), and run install-psp.py with it. Ask me whether I want
   remote access; if yes, help me create a Cloudflare Tunnel to http://localhost:45873 and pass --tunnel.
5. Eject the PSP safely, restart the Mac app, and tell me how to launch the app on the PSP.
6. Never print, log or commit the pairing key or remote.cfg contents.
7. If connecting fails, read ~/Library/Logs/PSPGoRemote/app.log and the Troubleshooting table,
   then fix the cause.
```

## Credits

Built with [PSPDEV / PSPSDK](https://github.com/pspdev/pspsdk) and [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) (Apache-2.0). Not affiliated with Sony or Superwhisper.

## License

[MIT](LICENSE)
