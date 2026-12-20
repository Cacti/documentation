# Queue Settings

The **Queue** tab configures Cacti's asynchronous message queue transport,
visibility lease, payload limits, and message retention.

![Queue Settings](images/settings-queue.png)

## Asynchronous Queue

- **Default Queue Transport** - Registered transport name used when a queue
  has no explicit route in **Queue Transport Routes** (default `database`).
- **Queue Transport Routes** - JSON object mapping queue names to registered
  transport names (default `{}`).
- **Queue Visibility Lease** - Default duration a reserved database message
  remains hidden from other workers before becoming eligible for retry (default
  `1 Hour`).
- **Maximum Message Size** - Largest encoded message payload producers may
  enqueue and workers will decode (default `256 KBytes`).
- **Completed Message Retention** - Number of days completed database messages
  are retained before cleanup (default `7 Days`).
- **Dead Message Retention** - Number of days dead-letter database messages are
  retained before cleanup (default `90 Days`).

See [Command Line Scripts](Command-Line-Scripts.md) for `cli/queue_admin.php`
and `cli/queue_worker.php`.

---
Copyright (c) 2004-2026 The Cacti Group
