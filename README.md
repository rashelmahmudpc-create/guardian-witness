# guardian-witness

The watchdog that watches the watchdog.

Everything else in this stack lives in one Cloudflare account. If that account
is suspended, a bad deploy lands, or Workers has an outage, Guardian Omega, the
proxy, and the cron all stop together — and nothing is left to notice.

GitHub Actions runs elsewhere, so it survives exactly the failure the other
layers cannot. Every 10 minutes it asks Guardian Omega for /status; if that
fails or any box is unhealthy it opens one issue (and comments instead of
opening more). It never restarts anything: a witness that takes action becomes
another thing that can be wrong.

Status: https://guardian-omega.admissionhub.workers.dev/status

