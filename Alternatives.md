# Alternatives

- **gnus-delay**, part of Gnus. Delayed messages wait in a Gnus group and go
  out when Gnus next checks for news, so Gnus has to be running.
- **mu4e-send-delay** and **mu4e-delay**. They keep the message as a draft with
  a header saying when to send it, and a timer in Emacs sends it, so Emacs has
  to be running then.
- **Scheduled send on the server.** Gmail, Fastmail and Outlook offer it in
  their web apps. It needs no computer of yours, but can't be reached over
  SMTP, so mu4e can't use it.
- **msmtpq**, msmtp's queue, holds mail while you are offline. There is no send
  time: a different problem.
