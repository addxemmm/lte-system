[English](RELEASING.md) | [简体中文](RELEASING.zh-CN.md)

# Automated releases

## Current contract

Current version remains **2.1**. The user has approved **Public** visibility for Docker Hub repository **addxemmm/lte-system**; the GitHub source repository may remain private. Existing Secrets are `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`; Repository variable is `DOCKERHUB_IMAGE=addxemmm/lte-system`. Every run re-verifies login, the target repository's actually granted pull/push scope and public visibility, rather than inferring permissions from screenshots or Secrets names.

[`release.yml`](../.github/workflows/release.yml) is the actual workflow; this document does not assert that any particular run has completed. Publication is successful only when the workflow succeeds and both the Hub remote digest and GitHub Release can be verified. The old Web test image retains its original worktree provenance and cannot masquerade as a build of a new commit.

**First formal publication completed:** the [2.1 acceptance record](releases/2.1-automation-acceptance.md) contains successful runs, the public image digest, Release attachments and evidence that repeated resume does not mutate artifacts.

## Four modes

GitHub → **Actions → release → Run workflow**, default `main`, mode default `verify`.

| mode | Behavior |
|---|---|
| `verify` | Check exact source, version notes, login/permissions/public status only; no build or upload |
| `build` | After verify, full tests, full build, management smoke, retain Actions build artifacts; no Hub upload or Release creation |
| `publish` | After full build, upload image and complete the bilingual GitHub Release; refuse to overwrite existing image version tags |
| `resume` | No rebuild; recover an interrupted publication from existing Release evidence and matching remote image |

CLI examples (first confirm the CLI is logged in to the correct GitHub account):

The main commands below apply to a prepared, unpublished commit. 2.1 is already published; documentation follow-up commits on main that retain VERSION=2.1 are intentionally blocked by version identity from re-publishing from a different commit. Check an existing release using `resume` at its original tag.

```bash
gh workflow run release.yml --repo addxemmm/lte-system --ref main -f mode=verify
gh workflow run release.yml --repo addxemmm/lte-system --ref main -f mode=build
# This publishes a PUBLIC Docker image and creates a GitHub Release.
gh workflow run release.yml --repo addxemmm/lte-system --ref main -f mode=publish
gh run list --repo addxemmm/lte-system --workflow release.yml
# Verify legacy 2.1 after its SHA alias migration (read-only by default):
gh workflow run cleanup-legacy-21-tag.yml --repo addxemmm/lte-system --ref main -f delete_alias=false
```

Ordinary main pushes only run `ci.yml`. Pushing a `v*` tag matching version rules automatically runs publish; treat creating a version tag as a public image publication action. All release executions serialize and do not cancel in-progress uploads.

## Version iteration

`VERSION` becomes the single source of runtime metadata via Go embed. Release Git tags must equal `v` + VERSION; **Docker Hub creates only the VERSION tag per release**, no `sha-<commit>` or latest. The full commit continues to be recorded in OCI revision, Release metadata and the evidence bundle; image content is verified by digest. 2.1 is the only two-component historical exception; use three-component versions thereafter, such as `2.1.1`, `2.2.0`, and prereleases support `2.2.0-rc.1` (also alpha/beta). Published tags are not overwritten; historical 2.1 is not a future movable minor alias. New versions do not automatically delete old version tags.

Each iteration:
1. Update VERSION, add `docs/releases/<VERSION>.md` (containing `## 中文` and `## English`), and update CHANGELOG.
2. Test, review and commit to main. Set `LTE_VERSION` and `LTE_IMAGE` for local Compose builds; for direct docker build explicitly pass `OCI_VERSION`, `OCI_REVISION`, and values must match VERSION. Old 2.1 defaults remain for compatibility; future versions missing parameters fail the build rather than mislabel.
3. First manually verify/build, then publish; or push a version tag on the exact commit. Never move an existing tag.
4. Inspect Actions, Hub Tags, GitHub Release and attachments; deployment is confirmed separately.

## Implemented gates

- **Source:** only main or a version tag exactly matching VERSION; resolve full SHA, must be in fetched main history, and an existing tag must point to the same SHA. Source working tree clean; release notes must be bilingual.
- **Credential isolation:** verify/build/publish three jobs. Build has no Hub Secrets; only publish receives contents:write (downloading this run's artifact also needs actions:read). Pin official Action commit SHAs, checkout does not persist credentials; credential requests must not redirect.
- **Full build:** GitHub isolated Linux runner, full Dockerfile, no incremental upgrade from old server images. Go/vet/race, Python/JS, shell, FPGA hashes, and Dockerfile seven CTests all gate. Currently linux/amd64 only.
- **Image smoke:** no USB/privileges/host ports, network none, read-only root, temporary data; skip hardware entrypoint and start Go directly, check 18081, default 8081 closed, shared auth after enabling, metadata, version label and corresponding source.
- **Same artifact:** tested `docker save` compressed artifact passed across jobs, verify archive SHA-256 and image ID before push; no second build.
- **Publishing order:** first create draft and upload build evidence, then push the single version tag; record remote digest, version tag points to the exact image and anonymous pull works before completing the Release.
- **No automatic deployment:** no SSH to server, no cell start, no GSM changes, no on-server image or data deletion.

## Failure recovery

Build/test failures: no image published, fix and rerun. If a Hub version tag already exists: do not publish again to overwrite; select `resume` with the original version tag as ref; if no tag yet, main must still be the original commit. Recovery requires intact original build attachments, complete checksum coverage, consistent version digest with records, matching OCI version/commit, and remote image ID equal to original smoke result. An existing complete Release is only verified, not modified. Legacy `source_tag` in historical evidence is retained only as an old record; new publications generate neither that field nor an alias.

### Legacy 2.1 tag migration

The old scripts in `v2.1` still require two tags; do not update it by moving the Git tag or overwriting the published image. After deleting the SHA alias, old `v2.1` `resume` rejects the missing alias; use main's `cleanup-legacy-21-tag` workflow to read-only verify this completed version. That workflow defaults `delete_alias=false` and only allows verifying the pinned 2.1 Release, commit and digest; explicit true deletes only the exact old SHA alias, retaining 2.1 and not deleting the shared manifest. If the token lacks Delete permission the operation fails; manually delete the alias in Hub or configure credentials with delete permission separately; do not delete the whole image. Future versions use the new single-tag resume.

If the evidence bundle is uploaded but the first image push has not yet completed, resume downloads the same tested-image archive from the original build run, verifies it and continues; that transport archive is retained only three days, and after expiry restore the original artifact manually rather than rebuilding under the same version to overwrite. Partial attachments, missing original evidence or digest conflicts stop and require manual reconciliation, not masking failure by deleting/overwriting the version. Release remains draft until publication completes. The same repo's workflow concurrency lock does not constrain external manual docker push; restrict external writers and protect main/version tags; do not claim these GitHub/Hub account rules are automatically configured.

## Evidence, licensing and limits

The immutable `build-evidence-<SHA>.zip` is uploaded once before the first push, containing original build evidence and complete SHA256SUMS, never overwritten when updating digest; recovery verifies the whole bundle before reading. Finally `release.json` and its checksum are attached separately. Evidence includes `release.json` (source SHA, version, original build link, remote digest), bilingual notes, exact Git source archive, Debian package list, smoke results, tested image ID, image archive hash and SHA256SUMS. GitHub Release/source may remain private; public image users can obtain matching patched srsRAN source, pySIM source and build materials within the image; see [third-party notices](../THIRD_PARTY_NOTICES.md).

Do not label the whole image MIT or claim vendor firmware redistribution permission was automatically obtained. Publishers must retain corresponding license/authorization records. The current package inventory is not a standard SBOM; signing/provenance are not yet generated, and vulnerability database scanning is not yet integrated. Go formal builds/CI use 1.22; Web-upgrade helper uses 1.26.8; base images and apt/pip still have floating inputs, traceability does not equal bit-for-bit reproducibility. These are follow-up hardening items, not pretense of passed gates.

Actions evidence is retained 14 days, and large image transport archives 3 days to control storage; formal Release attachments and Hub formal tags are retained independently, not relying on short-lived Actions artifacts. The server continues to follow the requirement not to retain local rollback images; subsequent digest pulls or deployments require separate operations.

## Official references

- [Docker GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
- [Test before push](https://docs.docker.com/build/ci/github-actions/test-before-push/)
- [Registry authentication/scopes](https://docs.docker.com/reference/api/registry/auth/)
- [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [GitHub Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
