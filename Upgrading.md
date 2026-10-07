# Upgrading

## To 0.5

- **The login job is gone.** Overdue mail is sent when `mu4e-send-later-mode`
  starts instead. If you installed one, remove it:
  - GNU/Linux: `systemctl --user disable mu4e-send-later-login.service` and
    delete `~/.config/systemd/user/mu4e-send-later-login.service`.
  - macOS: `launchctl bootout gui/$(id -u)/com.github.jotham-lec.mu4e-send-later.login`
    and delete that `.plist` from `~/Library/LaunchAgents`.
- **Only mu4e's Sent copy waits until the message is sent.** An Fcc to an mbox
  is filed when you schedule. A message scheduled by 0.4 with one is sent as
  usual, and its copy kept in the queue's `unfiled/` directory.
- **The mode binds `C-c C-j` and adds a Scheduled bookmark.** If you had your
  own, set `mu4e-send-later-key` or `mu4e-send-later-bookmark` to `nil`.

## From 0.2

Timers armed by 0.2 keep their old names; they fire once and go away. On
macOS, delete 0.2's `com.github.jotham-lec.mu4e-send-later.<number>.plist`
files in `~/Library/LaunchAgents` by hand. Messages scheduled before
2026-09-28 can't be edited, only cancelled.
