# CLAUDE.md

Webtools fork of the AWS sample "Cognito User Profiles Export Reference Architecture". It backs up Cognito user pools (users, groups, memberships) to a DynamoDB global table and can restore them into a new pool in a secondary region.

## Branches

- `disable-mfa-requirement` is the branch we maintain and deploy from. Base all work and PRs on it, not on `main`.
- `main` tracks the upstream AWS repo and is not deployed.
- Always branch from `origin/disable-mfa-requirement` after a `git fetch`; the local branch of the same name is often stale because dependency PRs are merged on GitHub.

## What the fork changes versus upstream

- MFA check commented out in `source/custom-resources/stack-checker.js` and `source/workflow-export/check-user-pool-config.js` (and their specs), so pools with MFA enabled are supported. Keep these when syncing upstream.
- `SendAnonymousData: "No"` in `deployment/cognito-user-profiles-export-reference-architecture.yaml`.
- Daily export schedule is `cron(0 13 * * ? *)` (overnight NZT) in `deployment/stack-set-template.yaml`.
- `uuid` replaced with `crypto.randomUUID`.
- Lambda runtime `nodejs24.x` in both templates (search `Runtime:`; some lines have two spaces after the colon).
- `.github/workflows/release.yml`: release-driven build, S3 upload and consumer template PRs (see Deployment).
- `update-and-audit.sh` plus `.github/workflows/update-dependencies.yml`, which runs on the 1st and 15th, updates packages within their semver ranges, runs tests and opens a PR against `disable-mfa-requirement`. It does not do major version bumps.

## Layout

- `source/utils`, `custom-resources`, `workflow-common`, `workflow-export`, `workflow-import`: one npm package each, each with its own lockfile and jest tests in `test/`.
- `source/utils` is copied into every Lambda zip by `package:dist` and required as `../utils/...`.
- `deployment/*.yaml`: the main template and the StackSet template deployed in each region.
- `deployment/build-s3-dist.sh`: builds zips and templates into `deployment/regional-s3-assets` and `global-s3-assets` (both gitignored).

## Dependencies

- `@aws-sdk/*` clients are devDependencies on purpose: Lambda functions use the SDK v3 that ships with the Node.js runtime. Only packages listed under `dependencies` (for example `axios`, `moment`, `@smithy/node-http-handler`) are bundled into the zips.
- `npm audit --omit=dev` should report 0 vulnerabilities in every package. Remaining `npm audit` findings are in jest's own dependency tree (`minimatch` via `glob`/`test-exclude`, `deepmerge` via `jest-config`), dev only, not shipped, with no upstream fix as of Nov 2026. `npm audit fix --force` would downgrade jest; do not run it.
- Because `update-and-audit.sh` runs a full `npm audit`, those dev-only findings make it exit 1, so every automated dependency PR carries the "Vulnerabilities detected" warning. When reviewing one, check `npm audit --omit=dev` instead.
- Lambda handlers must stay `async`. The `nodejs24.x` runtime removed callback handlers and `context.done/succeed/fail`, and does not wait for un-awaited promises after the handler returns.

## Commands

Run from the repo root with Node 24:

```bash
./update-and-audit.sh
```

```bash
cd deployment && ./run-unit-tests.sh
```

```bash
cd deployment && ./build-s3-dist.sh webtools-health-aws-solutions cognito-user-profiles-export-reference-architecture <VERSION>
```

`run-unit-tests.sh` and `build-s3-dist.sh` run `npm install` (not `npm ci`) and can rewrite lockfiles; check `git status` afterwards.

## Deployment

Releases are automated by `.github/workflows/release.yml`. Publishing a GitHub Release with a `vX.Y.Z` tag on `disable-mfa-requirement` is the deployment trigger:

1. Checks the tag format and that the tag commit is on `disable-mfa-requirement`.
2. Runs `npm audit --omit=dev` per package, `run-unit-tests.sh` and `build-s3-dist.sh` with `VERSION` = tag without the `v` (`v1.0.19` → `1.0.19`).
3. Assumes an IAM role in the Shared-Webtools AWS account via GitHub OIDC. Its trust policy only accepts this repo on `refs/tags/v*`; it can only `PutObject`/`ListBucket` under the solution prefix.
4. Fails if `s3://webtools-health-aws-solutions-<region>/cognito-user-profiles-export-reference-architecture/<VERSION>/` already exists. Never reuse a version: CloudFormation only updates the Lambdas when the S3 key changes.
5. Uploads `deployment/regional-s3-assets/` to the `ap-southeast-2` and `ap-southeast-4` buckets and attaches the files to the GitHub Release.
6. The `update-consumers` job opens an `infra:` PR (branch `infra/cognito-backup-<tag>`) in each consumer repo, replacing that repo's copy of the nested template. One failing repo does not stop the others.

This repo is public, including its Actions logs. Keep the role ARN (it contains the AWS account ID) and the names of the private consumer repos out of tracked files, PR descriptions and logs. They are repo secrets, which are masked in logs:

- `AWS_RELEASE_ROLE_ARN`: the role from step 3.
- `CONSUMER_REPOS`: JSON list, `[{"repo": "owner/name", "path": "path/to/cognito-user-profiles-export-reference-architecture.template"}]`. Add an entry to add a consumer.
- `ACTIONS_PAT`: token with Contents and Pull requests write on the consumer repos.

If `ACTIONS_PAT` or `CONSUMER_REPOS` is missing, consumer PRs are skipped with a notice. Do not turn `update-consumers` back into a matrix: matrix values are not masked.

Merging and deploying the consumer PRs is done in those repos by a person. To re-run a release, use "Run workflow" and select the tag; a consumer PR branch that already exists must be deleted first.

Do not publish releases, push `v*` tags, upload to S3 or deploy unless asked. The previous manual process is in Confluence: https://webtoolsnz.atlassian.net/wiki/spaces/PAX/pages/2584051714/Updating+Cognito+Backup+Solution

## Known upstream quirks

- `source/workflow-import/update-new-users.js` passes its `NodeHttpHandler` as a second constructor argument to the SDK clients. SDK v3 ignores that argument, so the intended 5 second timeouts are not applied. Fixing it means passing `{ ...getOptions(), requestHandler }`.
- The import workflow only runs during a restore, so it is rarely exercised in production. Test a restore after runtime or SDK changes.
