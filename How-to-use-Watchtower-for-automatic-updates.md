[Watchtower](https://containrrr.dev/watchtower/) is a docker service that can watch other services and if there is a newer image available then it will stop the container, get the new image, restart the container based on the new image.

Here is a minimal `docker-compose.override.yml` to add Watchtower:
```yaml
services:
  node:
    labels:
      - "com.centurylinklabs.watchtower.scope=quilibrium"

  watchtower:
    image: containrrr/watchtower
    restart: unless-stopped
    labels:
      - "com.centurylinklabs.watchtower.enable=false"
    environment:
      - WATCHTOWER_POLL_INTERVAL=3600
      - REPO_USER=<git-username>
      - REPO_PASS=<git-access-token>
      - WATCHTOWER_SCOPE=quilibrium
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
```

Just drop this file next to `docker-compose.yml`, take the compose down then up again and now there should
be a watchtower service.

Check the watchtower service logs:
```shell
docker compose logs watchtower
```

It should show when the next check is scheduled.

If the image is pulled from a private registry then you have to add the credentials as env vars, this is why
`REPO_USER` and `REPO_PASS` are needed. If you are using a public registry then these two env vars are not needed.
There are more secure ways to provide credentials, see
[Private registries](https://containrrr.dev/watchtower/private-registries/).

The polling interval is specified in seconds, the default value is `86400`, that's 24 hours. The example above
sets it to 1 hour.

To run the update once:
```shell
docker compose exec watchtower /watchtower -R
```

Notes:
- using a Watchtower scope (`quilibrium` in the example above) prevents conflicts with other Watchtower instances that other project might be running on the same host, see [Running multiple instances](https://containrrr.dev/watchtower/running-multiple-instances/)
- Watchtower by default tries to upgrade itself as well, but it's own repository is public and it does not require credentials, this conflicts with providing credentials for the Quilibrium repo, the `com.centurylinklabs.watchtower.enable=false` label prevents the Watchtower container from being upgraded and prevents errors in the logs