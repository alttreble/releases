# Releasing the home app

The app lives in the private repo `tedraykov/home`. This repo only holds the
stack definition (`docker-compose.yml`) that Portainer deploys as **stack 17
(`home`)** on VM 100. Secrets are Portainer stack variables, never files here.

## Flow

1. **Push to `main` in `tedraykov/home`.** The `Release` GitHub Action runs
   `go test`, builds the image and pushes it to
   `ghcr.io/tedraykov/home:<short-sha>` (7-char commit SHA). It deploys nothing.
2. **Bump the tag here.** Edit `home/docker-compose.yml`, set the `server`
   service to `image: ghcr.io/tedraykov/home:<short-sha>`, commit and push to
   `trunk`. The commit is the release record, and reverting it is the rollback.
3. **Redeploy stack 17** in Portainer (Stacks, home, "Pull and redeploy"), or:

   ```sh
   # token: POST /api/auth with the admin credentials in /opt/stacks/portainer/.admin-credentials
   curl -sk -X PUT "https://192.168.1.100:9443/api/stacks/17/git/redeploy?endpointId=1" \
     -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
     -d '{"env":[...existing stack env...],"prune":false,"pullImage":true,"repositoryReferenceName":"refs/heads/trunk"}'
   ```

   (Take `env` from `GET /api/stacks/17` so the stack variables are kept.)
4. **Check:** `docker ps --filter name=^home$` shows the new tag, and
   `https://home.tedraykov.me/` loads. The Postgres data is a bind mount
   (`/opt/stacks/home/pgdata`), so a redeploy keeps it. Schema migrations run on
   startup and are not rolled back by reverting the tag.

The image tag must exist in GHCR before step 2, so wait for the Action to go
green. Find the SHA with `git rev-parse --short=7 HEAD` in the home repo.

## One-time setup (before the first GHCR release)

- Portainer, Registries: add GitHub Container Registry with a GitHub token that
  has only `read:packages`, so VM 100 can pull the private image.
- In `home/docker-compose.yml`, change `server.image` from `local/home:<sha>` to
  the `ghcr.io/tedraykov/home:<sha>` form and **remove `pull_policy: never`**,
  otherwise Portainer will not pull.

## Until that is done: the manual local build

Releases so far were built on VM 100 from a checkout of the home repo:

```sh
docker build -t local/home:<short-sha> .
```

then set the tag in `docker-compose.yml` (keep `pull_policy: never`), push and
redeploy as in steps 2 and 3. Last released this way: `59eee71`.
