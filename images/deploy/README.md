# keepsuit/gitlab-ci-deploy

Deploy image with kubectl, helm, yq and the Sentry CLI baked in. Replaces
`dtzar/helm-kubectl`: same tools, ready at process start, no `mise install`.

| Tags     | Contents                                                                |
| -------- | ----------------------------------------------------------------------- |
| `latest` | kubectl, helm, yq, sentry, git, curl, jq, envsubst, ssh (Debian trixie) |

## Usage

```yaml
deploy:
  image: keepsuit/gitlab-ci-deploy
  script:
    - kubectl config use-context keepsuit/gitlab-configuration:k8s-1
    - helm upgrade --install myapp ./chart
```

The image runs as the non-root `user`, which has passwordless `sudo`.

## Sentry

The image ships the new Sentry CLI ([cli.sentry.dev](https://cli.sentry.dev)),
whose command is `sentry`. The legacy `sentry-cli` (v3) is not installed and
there is no alias, because commands and flags changed. Configure it through
environment variables (`SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT`):
`--auth-token` and `--url` flags, `sentry.properties` and `.env` files are no
longer read. Telemetry is disabled through `SENTRY_CLI_NO_TELEMETRY=1`.

Common CI commands after the migration (checked against `sentry --help` of the
pinned version):

| `sentry-cli` v3                                     | `sentry`                                         |
| --------------------------------------------------- | ------------------------------------------------ |
| `sentry-cli releases new $VERSION`                  | `sentry release create $VERSION`                 |
| `sentry-cli releases set-commits $VERSION --auto`   | `sentry release set-commits $VERSION --auto`     |
| `sentry-cli releases finalize $VERSION`             | `sentry release finalize $VERSION`               |
| `sentry-cli releases deploys $VERSION new -e prod`  | `sentry release deploy $VERSION prod`            |
| `sentry-cli sourcemaps upload ./dist ./other`       | `sentry sourcemap upload ./dist` (one directory) |
| `--wait-for 600`                                    | `--wait=600`                                     |
| `--allow-failure`                                   | `... \|\| true`                                  |

In CI, `sourcemap upload` waits for server processing by default (up to 300
seconds); pass `--no-wait` to skip it. It also fails when it finds no JS +
sourcemap pairs; pass `--allow-empty` for directories that may legitimately be
empty. Full list: [migrating from v3](https://cli.sentry.dev/migrating-from-v3/).

## Updating tools

Tool versions are build args with defaults in the Dockerfile. Dependabot does
not track them: bump the default and commit. kubectl must stay within one minor
version of the clusters.

## Building locally

```bash
docker build -t gitlab-ci-deploy:local images/deploy
```

| Build arg         | Default  |
| ----------------- | -------- |
| `DEBIAN_VERSION`  | `trixie` |
| `KUBECTL_VERSION` | `1.37.3` |
| `HELM_VERSION`    | `4.3.2`  |
| `YQ_VERSION`      | `4.54.3` |
| `SENTRY_VERSION`  | `4.0.1`  |
