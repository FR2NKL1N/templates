# FR2NKL1N Portainer App Templates

A personal catalogue of Docker Compose applications for Portainer CE.

## Add to Portainer

1. Open Portainer as an administrator.
2. Go to **Settings** and find **App Templates** (the exact label may vary by version).
3. Set the template URL to:

   `https://raw.githubusercontent.com/FR2NKL1N/templates/main/templates.json`

4. Save, then open **App Templates** and refresh the list if needed.

## Safety defaults

- Web interfaces are bound to `127.0.0.1` on the VPS by default.
- Reach them through an SSH tunnel rather than exposing management ports publicly.
- Set strong unique passwords for every template that requests one.
- Review each Compose file before deploying, and back up persistent volumes.

## Catalogue

30 templates across monitoring, dashboards, automation, storage, development, databases, media, productivity, privacy, web and backup.

Templates use Portainer's JSON app-template format. Compose files are stored under `stacks/<app>/docker-compose.yml`.
