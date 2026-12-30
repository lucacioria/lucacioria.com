# lucacioria.com

Run [deploy.sh](deploy.sh) from the VPS checkout on main. Check the incoming
changes first. The script pulls main, runs the production Compose build and
recreation, checks HTTPS and prunes dangling Docker images.

For a targeted refresh without a Git pull or global pruning, run the following
from the repository root after tagging the current image for rollback.

```sh
docker compose -f docker-compose.prod.yml config --quiet
docker compose -f docker-compose.prod.yml build --pull
docker compose -f docker-compose.prod.yml up -d --no-build --wait
curl -fsS -o /dev/null https://lucacioria.com/
curl -sSI 'https://www.lucacioria.com/example?q=1'
```

Check that the last request returns 301 to `https://lucacioria.com/example?q=1`.
Compose escapes the dollar sign in the redirect replacement. Verify the
HTTP response before interpreting a difference in the serialized configuration.
The site directory and nginx.conf are read-only bind mounts. Restoring an
older image alone does not roll back changes to these files.
