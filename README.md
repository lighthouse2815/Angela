# Deferred Angela modules

This directory is `/home/lighthouse2815/Projects/Angela/dev-in-future`, beside the `angela` Git repository.
It is local storage outside that repository. GitHub retains the previous code in commit `d4e6d03`.

- `apps/stage-pocket`: Capacitor mobile application.
- `apps/ui-server-auth`: hosted account UI and desktop OIDC callback pages.
- `apps/component-calling`: standalone component demo.
- `server/apps/auth`: hosted Better Auth and OIDC service.
- `server/dev` and `server/docker-compose.yaml`: optional backend routing and container stack.
- `server/api-production`: Railway deployment configuration.
- `deploy/openpanel`: hosted analytics deployment guide.
- `catalog.yaml`: dependency versions needed by deferred modules.

Desktop, local AI, voice, memory, computer use, avatars, and Telegram remain in `../angela`.
The API and shared contracts stay there because desktop imports their types.
The web application stays because audio tooling and Nix use it.

## Resume development

Move the selected module back into the matching directory in `../angela`.
Restore its catalog entries from `catalog.yaml` under the root workspace catalog.
Update relative paths to match its restored location, then run `pnpm install`, typecheck, build, and tests.
Do not add this external directory to the default workspace.

The source configurations currently point to shared resources in the sibling `airi` directory.
Native Capacitor dependency paths need `cap sync` after activation.
Docker cannot copy this external Auth source through the `airi` build context.
Restore Auth, its catalog, and deployment paths inside the repository before building the deferred backend stack.
The default root backend shortcut is removed until that restoration.

The complete dependency audit and original restoration guide remain in Git commit `d4e6d03`.
