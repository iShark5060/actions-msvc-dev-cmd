# actions-msvc-dev-cmd

Forgejo at `git.darkavianlabs.com/shark5060/actions-msvc-dev-cmd` is the repo. GitHub `iShark5060/actions-msvc-dev-cmd` is the push mirror. Checks stay in `.forgejo/workflows`. Consumers install the action from GitHub at `@v1`. The release workflow is `.github/workflows/release.yml`. This repo has no Forgejo release.

GitHub Actions has no `node26` runtime for JavaScript actions. `runs.using` and the esbuild target stay `node24`. Node 26 is the toolchain.

The runner loads the action with `require`, so the published entry stays `dist/index.cjs`. Source stays ESM.

The `dist/index.cjs` committed on `main` is stale. CI and the release workflow each build their own copy. A pull request leaves that file alone.

`cls` in the vcvars command prints the form feed `setupMSVCDevCmd` splits on. Keep that command.

Newer majors of `actions/upload-artifact` and `actions/download-artifact` failed on Forgejo. Leave the v3 pins in `ci.yml`. `scripts/dependency-update.mjs` writes them back after a dependency update.

Forgejo warns on a `permissions` block in `.forgejo/workflows`. `permissions` belong on the GitHub release workflow.
