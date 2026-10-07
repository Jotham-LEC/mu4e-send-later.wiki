# Troubleshooting

Everything is logged to `~/.local/state/mu4e-send-later/log` (moved to
`log.old` at 1 MB). On macOS, what the background Emacs prints goes to
`launchd.log` next to it. Errors are signalled as
`mu4e-send-later-backend-error` or `mu4e-send-later-send-error`, both children
of `mu4e-send-later-error`.

## Errors when scheduling

Each of these is an error when you schedule, and the draft stays open:

- No usable scheduler, or the timer wasn't there after it was created.
- The Emacs the timer would run doesn't exist (on Nix, set
  `mu4e-send-later-emacs-program`).
- The trial run can't find your send function, or `sendmail-program` when the
  mail goes through it.
- `send-mail-function` is `sendmail-query-once`, which would ask how to send.
- The draft has an `X-Message-SMTP-Method` header, which makes message.el send
  at once. Not supported yet; remove the header. `message-server-alist` is
  ignored while scheduling for the same reason.
- A setting that would be needed can't be stored.

If a background send is under way, scheduling, rescheduling and cancelling
wait up to 5 seconds, then say `A send is in progress`.

## Passwords

The background Emacs has no access to secrets unlocked in your session.
smtpmail with `~/.authinfo.gpg` needs gpg-agent to have the passphrase cached
(see `default-cache-ttl` in `gpg-agent.conf`) or a graphical pinentry that can
ask. Nothing can answer a prompt in the terminal: a send that asks fails and
is retried. msmtp with `passwordeval` usually just works.

## Failed sends

A failed send is retried after 2, 5, 15 and 60 minutes
(`mu4e-send-later-retry-delays`), with a desktop notification on the first
failure. After the last, the message is marked `failed`, you get an urgent
notification, and it stays in the queue until you send it now or cancel it.
Each time the mode starts it warns about failed messages, which also catches a
timer that never fired.

A sendmail that exits 0 but prints something (a warning from msmtp, say) has
taken the message, so it counts as sent, and the warning is shown.

## Interrupted sends

A message is marked `sending` just before it is handed to your send function.
If the sender dies then (a crash, a power cut), there is no knowing whether
the server took it, so it is never sent again on its own: the next run marks
it failed with "may have been sent, please check", with an urgent
notification. Check with the recipient or your provider's sent mail (Gmail
keeps it), then send it now or cancel it. Editing it is refused until you do.

If a message was sent but its Sent copy couldn't be filed, it isn't sent
again; the copy is kept in the queue's `unfiled/` directory and a notification
says where.

Delivery is at most once as far as this package can know, not absolutely: if
the server took the message but the connection dropped before it said so, the
send looks failed and the retry delivers it twice.

## Limitations

- Cancelled and edited messages stay in the queue's `cancelled/` directory, and
  unfiled copies in `unfiled/`, until you delete them.
- A newly scheduled message appears in an already open Scheduled list only
  once you refresh it (`g`).
- `mu4e-send-later-maildir` must not be uploaded by your mail sync. With
  mbsync, `Patterns *` together with `Create Both` or `Create Far` would upload
  it; exclude it (`Patterns * !scheduled`).
- mu4e is updated through its internal functions `mu4e--server-add`,
  `mu4e--server-remove` and `mu4e--server-move` (as of mu 1.14). If mu4e renames
  them, everything is still written and mu finds it when it next indexes, but
  no message is marked replied.
- A send under way in the background carries on if you quit Emacs.
- launchd's calendar is the Mac's local time. If the time zone moves west after
  you schedule, mail goes out late by the difference unless something re-arms
  the job first (Emacs starting, or `M-x mu4e-send-later-check`).
