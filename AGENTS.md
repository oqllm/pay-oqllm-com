# AGENTS.md — oqllm/pay-oqllm-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-oqllm-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/oqllm.com/pay-oqllm-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
