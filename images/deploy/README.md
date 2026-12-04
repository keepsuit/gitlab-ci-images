# keepsuit/gitlab-ci-deploy

Deploy image with kubectl, helm, yq and the Sentry CLI baked in. Replaces
`dtzar/helm-kubectl`. Runs as the non-root `user`, which has passwordless `sudo`.

```yaml
deploy:
  image: keepsuit/gitlab-ci-deploy
  script:
    - kubectl config use-context keepsuit/gitlab-configuration:k8s-1
    - helm upgrade --install myapp ./chart
```

Tool versions are pinned in the Dockerfile and bumped by hand. kubectl must stay
within one minor version of the clusters.

## Sentry

The image ships the new Sentry CLI (`sentry`), not the legacy `sentry-cli`.
Configure it through `SENTRY_AUTH_TOKEN`, `SENTRY_ORG` and `SENTRY_PROJECT`:
the `--auth-token` and `--url` flags and `sentry.properties` are gone.

| `sentry-cli` v3                                    | `sentry`                                         |
| -------------------------------------------------- | ------------------------------------------------ |
| `sentry-cli releases new $VERSION`                 | `sentry release create $VERSION`                 |
| `sentry-cli releases set-commits $VERSION --auto`  | `sentry release set-commits $VERSION --auto`     |
| `sentry-cli releases finalize $VERSION`            | `sentry release finalize $VERSION`               |
| `sentry-cli releases deploys $VERSION new -e prod` | `sentry release deploy $VERSION prod`            |
| `sentry-cli sourcemaps upload ./dist ./other`      | `sentry sourcemap upload ./dist` (one directory) |
| `--allow-failure`                                  | `... \|\| true`                                  |

In CI, `sourcemap upload` waits up to 300 seconds for server processing; pass
`--no-wait` to skip it. Full list:
[migrating from v3](https://cli.sentry.dev/migrating-from-v3/).
