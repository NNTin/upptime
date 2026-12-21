# nntin.xyz status

Checks the public services on nntin.xyz from GitHub, outside the server. Built with [Upptime](https://upptime.js.org).

- **Outage:** a GitHub issue is opened, a message goes to Discord, and the issue closes once the service is back.
- **Timing:** checks are scheduled every 5 minutes, but GitHub often runs them later.
- **Add or change a service:** edit `sites` in `.upptimerc.yml`. The address must be public and answer without a login.

## Live status: <!--live status--> **checking**

<!--start: status pages-->
<!--end: status pages-->

## Maintenance

Files in `api`, `graphs` and `history`, and the table above, are written by the workflows.

The Discord webhook is the repository secret `NOTIFICATION_DISCORD_WEBHOOK_URL`. This repository is public, so never write it anywhere else.
