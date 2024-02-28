[Watchtower](https://containrrr.dev/watchtower/) is a docker service that can watch other services and if there is a newer image available then it will stop the container, get the new image, restart the container based on the new image.

Here is a minimal `docker-compose.override.yml` to add Watchtower:
```yaml
services:
  watchtower:
    image: containrrr/watchtower
    environment:
      - WATCHTOWER_POLL_INTERVAL=3600
      - REPO_USER=<git-username>
      - REPO_PASS=<git-access-token>
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command:
      - node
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

The polling interval is specified in seconds, the default value is `86400`, that's 24 hours. The example above
sets it to 1 hour.

To run the update once:
```shell
docker compose exec watchtower /watchtower -R
```
