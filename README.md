# fabrica

Shared GitHub Actions workflows for building container images, deploying them to staging and production (or straight to production), and rolling production back. Each application keeps its `Dockerfile` and short workflows saying when to run; the logic lives here.

## About the name

_Fabrica_ is Latin for "workshop".

## How it works

GitHub Actions builds the image once, GHCR keeps it as `<image>:sha-<commit>`, and the moving tags `staging` and `prod` point at one of those images. A deploy moves the tag, calls a webhook of the hosting platform (which must answer HTTP 200 and then pull the tag) and waits until the app reports the new commit.

An application needs:

- A `Dockerfile` at the repository root that accepts a `VERSION` build argument.
- An endpoint, `/version` by default, returning `{"version":"<VERSION>"}`.
- An image on `ghcr.io` that its workflows can push to.

## Deploy status

Every deploy that calls the webhook publishes a [commit status](https://docs.github.com/en/rest/commits/statuses) on the deployed commit, `deploy/staging` or `deploy/prod`, whether it comes from a release, a comment or a rollback.

| State | When | Link |
| --- | --- | --- |
| `pending` | The deploy started | Environment |
| `success` | The app reported the new version | Environment |
| `failure` | The deploy failed | Workflow run |
| `error` | The deploy was cancelled | Workflow run |

A skipped deploy (no webhook secret, `production-only` skipping staging, or production held because staging was not deployed) publishes nothing. A status records the last deploy of that commit, not what is live now: after a rollback, the newer commit keeps its `success`. If GitHub refuses the status, the run shows a warning and the deploy carries on.

The calling job must grant `statuses: write`. Without it GitHub does not start the run, so add it when you upgrade from v1.0.0. It reaches only the deploy job, which never checks out code.

## Usage

Replace `<sha>` with the full commit SHA of the release you use (see [Versioning](#versioning)). Each calling job must grant the permissions shown, because a called workflow cannot raise them.

### Deploy a pull request to staging from a comment

`reusable-comment-deploy.yml` deploys the head of a pull request after the repository owner comments the command on it. Forks, closed pull requests, branches behind the default branch and commits pushed after the comment are refused. It replies on the pull request with the result.

```yaml
on:
  issue_comment:
    types: [created]

permissions: {}

jobs:
  staging:
    if: >-
      github.event.issue.pull_request != null &&
      github.event.comment.body == 'deploy-staging' &&
      github.event.comment.user.login == github.repository_owner
    permissions:
      contents: read
      packages: write
      statuses: write
      pull-requests: write
    concurrency:
      group: deploy-staging-pr-${{ github.event.issue.number }}
      cancel-in-progress: false
    uses: doguskysilva/fabrica/.github/workflows/reusable-comment-deploy.yml@<sha> # v1.2.0
    with:
      image: ghcr.io/${{ github.repository }}
      base-url: ${{ vars.STAGING_URL }}
    secrets:
      webhook: ${{ secrets.DEPLOY_WEBHOOK_STAGING }}
```

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `image` | yes | | Image name without a tag |
| `base-url` | yes | | Public URL of staging |
| `command` | no | `deploy-staging` | Exact comment body that triggers the deploy |

| Secret | Required | Description |
| --- | --- | --- |
| `webhook` | no | Staging webhook. Without it the image is tagged and nothing is deployed |

### Release on push to the default branch

`reusable-release.yml` builds once, deploys to staging and, only after staging is verified, deploys the same digest to production. For an app without staging, see [Without staging](#without-staging).

```yaml
on:
  push:
    branches: [main]

permissions: {}

concurrency:
  group: deploy-${{ github.event_name }}
  cancel-in-progress: false

jobs:
  release:
    permissions:
      contents: read
      packages: write
      statuses: write
    uses: doguskysilva/fabrica/.github/workflows/reusable-release.yml@<sha> # v1.2.0
    with:
      image: ghcr.io/${{ github.repository }}
      staging-url: ${{ vars.STAGING_URL }}
      prod-url: ${{ vars.PROD_URL }}
    secrets:
      webhook-staging: ${{ secrets.DEPLOY_WEBHOOK_STAGING }}
      webhook-prod: ${{ secrets.DEPLOY_WEBHOOK_PROD }}
```

| Input | Required | Description |
| --- | --- | --- |
| `image` | yes | Image name without a tag |
| `staging-url` | unless `production-only` | Public URL of staging |
| `prod-url` | yes | Public URL of production |
| `production-only` | no | Default `false`. Skip staging and deploy production right after the build |

| Secret | Required | Description |
| --- | --- | --- |
| `webhook-staging` | no | Without it nothing is deployed, production included, unless `production-only` is set |
| `webhook-prod` | no | Without it the production deploy is skipped |

#### Without staging

Set `production-only: true`. The image is built, deployed to production and verified, with the `deploy/prod` status. Only this input skips staging: a missing staging secret or URL still holds production. Run your checks in the caller, before this workflow, because nothing else stands between a push and production.

```yaml
jobs:
  release:
    permissions:
      contents: read
      packages: write
      statuses: write
    uses: doguskysilva/fabrica/.github/workflows/reusable-release.yml@<sha> # v1.2.0
    with:
      image: ghcr.io/${{ github.repository }}
      production-only: true
      prod-url: ${{ vars.PROD_URL }}
    secrets:
      webhook-prod: ${{ secrets.DEPLOY_WEBHOOK_PROD }}
```

Rolling back works as below.

### Roll production back

`reusable-rollback.yml` points `prod` at the image of an earlier commit of the default branch and deploys it. Database migrations are not reverted. It has not been exercised in real use yet.

```yaml
on:
  workflow_dispatch:
    inputs:
      sha:
        description: Commit on main to roll production back to
        required: true
        type: string

permissions: {}

jobs:
  rollback:
    if: github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
      statuses: write
    uses: doguskysilva/fabrica/.github/workflows/reusable-rollback.yml@<sha> # v1.2.0
    with:
      image: ghcr.io/${{ github.repository }}
      sha: ${{ inputs.sha }}
      base-url: ${{ vars.PROD_URL }}
    secrets:
      webhook: ${{ secrets.DEPLOY_WEBHOOK_PROD }}
```

| Input | Required | Description |
| --- | --- | --- |
| `image` | yes | Image name without a tag |
| `sha` | yes | Commit to roll back to, 7 to 40 characters |
| `base-url` | yes | Public URL of production |

| Secret | Required | Description |
| --- | --- | --- |
| `webhook` | no | Production webhook. Without it the tag moves and nothing is deployed |

### Building blocks

The three workflows above use these two, which can also be called directly.

`reusable-image.yml` builds one commit and optionally pushes it as `sha-<commit>`. It receives no deploy secret. The caller grants `contents: read`, plus `packages: write` to push.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `image` | yes | | Image name without a tag |
| `sha` | yes | | Commit to build |
| `push` | yes | | Push the image to GHCR |
| `cache-write` | no | `false` | Update the build cache. Only for trusted code from the default branch |

Output: `digest`.

`reusable-deploy.yml` moves an environment tag, calls the webhook and verifies the version. It never checks out code. The caller grants `contents: read`, `packages: write` and `statuses: write`.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `environment` | yes | | Environment name, also used as the image tag |
| `image` | yes | | Image name without a tag |
| `sha` | yes | | Commit the image was built from |
| `digest` | no | resolved from `sha-<commit>` | Image digest |
| `base-url` | yes | | Public URL of the environment |
| `version-path` | no | `/version` | Path returning the running version |
| `timeout-seconds` | no | `600` | How long to wait for the new version (below 900) |
| `require-up-to-date-with` | no | | Refuse if the commit is behind this branch |
| `hold-reason` | no | | When set, move the tag but do not call the webhook |

Secret: `webhook` (optional). Output: `deployed`, `true` when the new version was seen live.

## Versioning

Releases follow [semantic versioning](https://semver.org). Each release has a tag such as `v1.0.0`, and the major tag `v1` moves to the newest compatible release. Breaking changes get a new major tag.

Reference a release by its full commit SHA with the version in a comment. GitHub calls this [the safest option for stability and security](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows), and Dependabot (`package-ecosystem: github-actions`) updates both the SHA and the comment. `@v1` also works if you prefer to follow releases automatically and trust every future change.

To release, merge into `main` with CI green, then:

```bash
git tag v1.2.0 && git tag -f v1
git push origin v1.2.0 && git push -f origin v1
gh release create v1.2.0 --generate-notes --verify-tag
```

## Security rules

Taken from GitHub's [secure use reference](https://docs.github.com/en/actions/reference/security/secure-use), [reusable workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) and [release management](https://docs.github.com/en/actions/how-tos/create-and-publish-actions/manage-custom-actions) documentation.

- Least privilege: top-level permissions are empty or read-only, and jobs get only what they need. `reusable-image.yml` declares none, so that its caller decides whether it may push.
- Actions are pinned to a full commit SHA from their own repository, and Dependabot updates them.
- Nested workflows are called with `$/`, so they come from the same commit as the workflow that calls them.
- No untrusted value is interpolated into a script. Scripts receive values through environment variables and quote them.
- Secrets are declared and passed by name, never with `secrets: inherit`, and reach only the job that uses them.
- Pull request code never gets deploy secrets and never writes the build cache used by the default branch.
- `pull_request_target` and `workflow_run` are not used. The comment trigger is limited to the repository owner and same-repository branches.
- Checkouts do not persist credentials.
- Every job that runs steps has a timeout, and deploys to an environment run one at a time.
- Downloaded tools are pinned to a version and verified by checksum.
- No self-hosted runners.
- Releases use semantic version tags and a moving major tag.
- Private vulnerability reporting is enabled.
