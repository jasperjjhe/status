# Working on nwPlus status

Purpose: independent public HTTP availability and incident history, outside the platform application server. Upptime workflows generate history, graphs and the Pages site from `.upptimerc.yml`.

Keep only public targets here. Never commit credentials, authenticated journey scripts or private telemetry. Grafana owns Slack notifications; do not introduce duplicate webhook delivery.

Actions is disabled pending workflow/action/dependency review. Do not enable or deploy merely because configuration parses. Pin reviewed actions, scope workflow permissions, and review automatic workflow regeneration before activation. Run no package installs until dependency and lifecycle-script review.

Validate configuration with `node -e "JSON.parse(require('fs').readFileSync('.upptimerc.yml','utf8'))"`, inspect workflow diffs and check `git diff --check`. Once activation is authorized and reviewed, verify actual check runs, incident history, Pages rendering and HTTPS. No database or shared-server changes are needed.

README.md records activation state; TRANSFER.md records organization migration. Keep both current. Preserve upstream license and attribution.
