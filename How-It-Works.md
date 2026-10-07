# How It Works

## Overview

```mermaid
flowchart TD
    subgraph you["Your Emacs"]
        draft["Draft in mu4e or org-msg"] -->|"C-c C-j, pick a time"| send["message-send renders it:<br/>headers, HTML, MIME"]
        send -->|"message-send-mail-function<br/>swapped for enqueue"| check["Trial run of a background Emacs<br/>can it send?"]
    end

    check -->|ok| queue[("Queue<br/>~/.local/state/mu4e-send-later/<br/>message, settings, Sent copy")]
    queue --> arm["Arm one wake-up for the next message due"]
    arm --> sched{"Scheduler"}
    sched -->|GNU/Linux| systemd["systemd user timer"]
    sched -->|macOS| launchd["launchd job"]
    sched -->|elsewhere| timer["Emacs timer<br/>only while Emacs runs"]

    systemd & launchd & timer -->|due time| batch["emacs --batch -Q<br/>takes the queue lock"]
    batch --> try["Mark 'sending', call your<br/>send function with the saved settings"]
    try -->|sent| file["File the Sent copy, remove from queue"]
    try -->|failed| retry["Retry in 2, 5, 15, 60 min,<br/>then mark failed and notify"]
    file & retry --> arm

    queue -.->|"file watch"| mirror["Scheduled maildir in mu4e<br/>one copy per queued message"]
```

You schedule in the Emacs you are using. Sending happens in a separate
background Emacs that the operating system starts, so your Emacs need not be
running then. The queue directory is the only thing the two share.

## Queuing

Every `message-mode` client sends through one pluggable step,
`message-send-mail-function`, which receives the finished message: headers
generated, org-msg's HTML rendered, MIME encoded. `mu4e-send-later` does a
normal send with that step replaced by "store in the queue". With the message
it stores your send function and the settings it reads
(`mu4e-send-later-variables`), as they are at that moment. A message composed
in a mu4e context is therefore sent with that context's settings.

Before anything is queued, a trial run of the background Emacs checks that it
can find your send function (and `sendmail-program`, unless you send by
SMTP). With systemd the trial runs as a user service, in the scheduler's own
environment.

## Sending

At the due time the scheduler starts `emacs --batch -Q` with this package
loaded. It restamps the `Date:` header and calls the stored send function with
the stored settings. Your init file is not loaded, so the result does not
depend on the state of your interactive session.

## The Sent copy

The copy for your Sent folder (`Fcc:`) waits too, when mu4e files it (as it
does unless you have changed `message-fcc-handler-function`). It is made when
you schedule and filed once the message has gone out, dated when it was sent.
A cancelled message leaves nothing in Sent. Once mu4e is running, it is told
about the copy, and the message you replied to is marked replied (or passed,
for a forward).

Any other Fcc (an mbox, a pipe) is filed when you schedule, as message.el
would file it.

## Backends

| Backend   | Where                                 | Sends while Emacs is closed | After a reboot      |
| --------- | ------------------------------------- | --------------------------- | ------------------- |
| `systemd` | GNU/Linux with a systemd user manager | yes                         | when the mode starts |
| `launchd` | macOS                                 | yes                         | when the mode starts |
| `emacs`   | anywhere else                         | no                          | when the mode starts |

`auto`, the default, picks the first that works. One timer is set, for the
next message due, and moved whenever the queue changes; an empty queue has
none. Transient systemd timers don't survive a reboot, so mail that fell due
while the computer was off goes out when `mu4e-send-later-mode` next starts
(with the Doom setup in the README, when mu4e loads).

launchd has minute resolution, so on macOS mail goes out up to a minute late.

## Scheduled mail in mu4e

Each queued message is also copied into `mu4e-send-later-maildir`, dated when
it is due, and added to mu's index; the copy goes once the message is sent,
edited or cancelled. Only your interactive Emacs touches that maildir. It
catches up when mu4e starts, after each change you make, and, since it watches
the queue, when the background sender sends something.

The copy is only a view: deleting or moving it in mu4e does not cancel the
send. Use `mu4e-send-later-cancel` on it.
