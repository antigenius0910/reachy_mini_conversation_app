# Pi 400 headless deployment

Machine-specific systemd units for the Raspberry Pi 400 running a Reachy Mini Lite.
This branch is deploy-only and is never merged upstream.

Both units assume the repo and its `.venv` live at
`/home/yen/repo/reachy_mini_conversation_app-main`. Change `WorkingDirectory` and
`ExecStart` in both files if that path moves.

## Install

```bash
cp deploy/*.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now reachy-mini-daemon.service reachy-mini-conversation.service
loginctl enable-linger yen   # required: starts the robot at boot with nobody logged in
```

## Prerequisite that is easy to miss

`GST_PLUGIN_PATH=/opt/gst-plugins-rs/lib/aarch64-linux-gnu` is set in both units because
the daemon's media server needs the `webrtcsink` element, which ships only in the Rust
`gst-plugins-rs` and is not packaged for Debian. Without it the media pipeline never
builds, the camera socket is never created, and the app fails with a misleading
`[Errno 111] Connection refused`. Build it from Pollen's GStreamer installation guide.

## Restart semantics

The app is `Restart=on-failure`, not `Restart=always`, and must stay that way: "go to
sleep" and the idle timeout exit 0 so the robot stays quiet, while a crash exits
non-zero and comes back. Both units set `StartLimitIntervalSec=0` so repeated early
failures (USB not enumerated, Wi-Fi not up) never leave the robot dead for good.

## Logs

`journalctl --user` reports "No journal files were found" on this machine. Use:

```bash
journalctl --user-unit=reachy-mini-conversation.service -f
```
