# Runbook: deploy an Umbraco project to Umbraco Cloud with this action

Audience: an engineer or AI agent adding a GitHub Actions deployment to an
Umbraco site that is hosted on Umbraco Cloud and uses the CI/CD Flow v2 API.
Every value in angle brackets is a placeholder you must fill in from the target
project.

## 0. Plan first, then ask (do this before changing anything)

Every Umbraco Cloud project is built and released differently. The template in
this runbook is a starting point, not a prescription. Do not create or edit any
file, secret, variable or setting until the user has approved a plan.

1. **Investigate, read-only.** Inspect the repository: existing workflows in
   `.github/workflows`, the `.umbraco` file, solution and web project layout,
   target .NET version, whether there is an npm frontend and how it builds,
   private NuGet feeds in `NuGet.config`, versioning tooling (GitVersion,
   semantic-release, `Directory.Build.props`), branch naming and existing
   release flow, tests, and any other deployment mechanism for the same
   environment.
2. **Write a short plan** covering: what you found, which workflow files you
   would add or change, the trigger branch to Cloud environment mapping, how
   versions will be produced, how the frontend and private feed will be handled,
   and which secrets and variables the user must create.
3. **Present options where the project allows more than one way**, each with a
   one-line trade-off and your recommendation. Typical decisions:
   - One workflow per environment, or one workflow that picks the alias from the
     branch.
   - Which branches deploy to which environment, and whether `workflow_dispatch`
     is enough for production.
   - Versioning: keep what the repository already uses, or add a simple
     run-number version.
   - Frontend: build in the workflow and merge into the ZIP, or commit built
     assets.
   - Private feed: a Cloud secret reference (recommended), or none needed.
   - Fix PRs on failure: enabled with the default token, a custom token, or off.
   - Extras: tests, format checks, a post-deploy verification job.
4. **Ask the user** for anything you cannot discover: the project ID and
   environment alias, which branches should deploy where, and who creates the
   API key and secrets. Never ask for the key itself in chat: the user adds it
   to GitHub directly.
5. **Wait for approval of the plan**, then follow sections 1 to 8 in order. If
   you find something unexpected mid-way, stop and re-plan with the user rather
   than improvising.

The action itself (`mattou07/Our.UmbracoCloudAction`) only does the last mile:
upload a zipped site, start the deployment, poll it, and on failure explain why
and optionally open a fix pull request. Building the site and producing the ZIP
is your workflow's job.

## 1. What you need before you start

| Item                    | Where it comes from                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| Cloud project ID        | Umbraco Cloud portal → project → Configuration → CI/CD Flow                                       |
| Cloud API key           | Same page, "create API key". Shown once, so copy it immediately                                   |
| Environment alias       | The Cloud environment you deploy to, e.g. `dev`, `stage`, `live`, or a flexible-environment alias |
| `.umbraco` file         | Repository root. Must exist and contain a `base = "<path to web project>"` line                   |
| Admin on the repository | To create secrets, variables and environments                                                     |
| Private NuGet feed?     | Only if the site restores private packages. Needs a read-only token (see section 3)               |

Check the repository first:

1. A `.umbraco` file at the root. If it is missing, the action fails.
2. The web project path that `.umbraco` points at builds locally with
   `dotnet build -c Release`.
3. The repository does not already deploy through Umbraco Cloud's own Git remote
   or another pipeline for the same environment. Two deployers fight each other.

## 2. Create the GitHub secrets and variables

Repository → Settings → Secrets and variables → Actions.

| Kind     | Name                       | Value                                                               |
| -------- | -------------------------- | ------------------------------------------------------------------- |
| Secret   | `UMBRACO_CLOUD_API_KEY`    | The API key from the portal                                         |
| Variable | `UMBRACO_CLOUD_PROJECT_ID` | The project ID (not sensitive)                                      |
| Variable | `PATH_TO_FRONTEND`         | Only if there is an npm frontend: its folder, e.g. `src/Web/Client` |
| Variable | `PACKAGE_FEED_URL`         | Only for a private NuGet feed: the feed's `index.json` URL          |

Never put the API key or any token in the workflow file or in a variable.

If the project has several Cloud environments with different keys or project
IDs, use GitHub Environments (Settings → Environments, e.g. `Development`,
`Preview`, `Production`) and store the per-environment values there. Reference
the environment from the job with `environment: { name: '<Environment>' }`.

For the fix-PR feature, also enable Settings → Actions → General → "Allow GitHub
Actions to create and approve pull requests", or pass a `github-token` input
holding a PAT or app token with `contents: write` and `pull-requests: write`.

## 3. Private NuGet feed (skip if all packages are public)

Umbraco Cloud's build agent restores packages itself, so it needs credentials
for any private feed. The action injects a feed entry into `NuGet.config` inside
the ZIP. Only one private feed is supported.

1. Create a token with read access to the feed (for GitHub Packages, a classic
   PAT with `read:packages`).
2. In the Umbraco Cloud portal, add a project **secret** named e.g.
   `PACKAGE_VIEW_TOKEN` holding that token.
3. Pass it to the action as `nuget-source-password: '%PACKAGE_VIEW_TOKEN%'`. The
   `%NAME%` form is a reference that Cloud resolves. A literal token here is
   committed in clear text to the Cloud Git repository.
4. For the GitHub runner's own restore step, authenticate with the workflow's
   `secrets.GITHUB_TOKEN` (or a PAT if the feed is in another organisation).
   That is separate from the Cloud-side secret.

## 4. Choose the branch-to-environment mapping

Decide which branch deploys to which Cloud environment, and write one workflow
per target. Reference setups use:

| Workflow file                   | Trigger branch               | `targetEnvironmentAlias` |
| ------------------------------- | ---------------------------- | ------------------------ |
| `umbraco-cloud-development.yml` | e.g. `release/<dev-branch>`  | `dev` (flexible env)     |
| `umbraco-cloud-preview.yml`     | e.g. `release/<main-branch>` | `preview` / `stage`      |

Keep the build steps identical between files; only the trigger, the alias and
the optional GitHub Environment change. Always include `workflow_dispatch` so a
deployment can be re-run by hand.

Use a `concurrency` group per workflow and ref. Do **not** set
`cancel-in-progress: true` on deploy workflows: Umbraco Cloud cannot stop a
deployment that is already running, so cancelling the GitHub run only abandons
the polling.

## 5. Write the workflow

Create `.github/workflows/umbraco-cloud-<environment>.yml`. The workflow has
four jobs: `setup`, `build-fe` (optional), `build-be`, `publish`. Start from the
template below and remove what the project does not need.

```yaml
name: Build and deploy to Umbraco Cloud <Environment>

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}

on:
  push:
    branches: ['<deploy-branch>']
  workflow_dispatch:

jobs:
  setup:
    name: Setup
    runs-on: ubuntu-latest
    outputs:
      artifact-prefix: ${{ steps.set-artifact-prefix.outputs.ARTIFACT_PREFIX }}
      dotnet-base-path: ${{ steps.get-base-path.outputs.PATH_TO_BASE }}
      semver: ${{ steps.set-version.outputs.version }}
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0 # full history, needed for versioning

      - name: Set artifact key prefix
        id: set-artifact-prefix
        env:
          REPO_NAME: ${{ github.event.repository.name }}
        run: |
          output=$(echo "${REPO_NAME// /_}" | tr '[:upper:]' '[:lower:]')
          echo "ARTIFACT_PREFIX=$output" >> "$GITHUB_OUTPUT"

      # Version. Replace with GitVersion or semantic-release if the project
      # already uses one. This fallback is enough to get started.
      - name: Set version
        id: set-version
        run:
          echo "version=0.1.0-build.${{ github.run_number }}" >>
          "$GITHUB_OUTPUT"

      # Required: reads the web project path from the .umbraco file
      - name: Get .NET base project path
        id: get-base-path
        shell: bash
        run: |
          pathToBase=$(grep -oP 'base = "\K[^"]+' "${{ github.workspace }}/.umbraco")
          echo "PATH_TO_BASE=$pathToBase" >> "$GITHUB_OUTPUT"

  # Remove this job, and the "Wait for Frontend", "Download Frontend artifact"
  # and "Combine files" steps in build-be, if there is no npm front end.
  build-fe:
    name: Build and test front end
    needs: setup
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-node@v5
        with:
          node-version: 24
          cache: npm
          cache-dependency-path:
            '${{ vars.PATH_TO_FRONTEND }}/package-lock.json'

      - name: Install dependencies
        working-directory: ./${{ vars.PATH_TO_FRONTEND }}
        run: npm ci

      - name: Build
        working-directory: ./${{ vars.PATH_TO_FRONTEND }}
        run: npm run <production-build-script>

      # Package only the compiled output the site needs
      - name: Zip front end output
        working-directory: ${{ needs.setup.outputs.dotnet-base-path }}
        shell: bash
        run: |
          mkdir output
          cp -r ./wwwroot ./output
          cd output
          zip ./frontend.zip ./ -r

      - uses: actions/upload-artifact@v7
        with:
          name:
            ${{ needs.setup.outputs.artifact-prefix }}.frontend-${{
            github.run_number }}
          path: ${{ needs.setup.outputs.dotnet-base-path }}/output/frontend.zip
          retention-days: 1

  build-be:
    name: Build and test back end
    needs: setup
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0

      # Only for a private feed (runner-side restore)
      - name: Add private NuGet feed
        run: |
          dotnet nuget add source --username USERNAME --password ${{ secrets.GITHUB_TOKEN }} \
            --store-password-in-clear-text --name github ${{ vars.PACKAGE_FEED_URL }}

      - uses: actions/cache@v5
        with:
          path: ~/.nuget/packages
          key: nuget-${{ runner.os }}-${{ hashFiles('**/*.csproj*') }}
          restore-keys: nuget-${{ runner.os }}-

      - uses: actions/setup-dotnet@v5
        with:
          dotnet-version: '<match the project target, e.g. 10.0.x>'

      - name: Restore
        run: dotnet restore ${{ needs.setup.outputs.dotnet-base-path }}

      - name: Build
        run:
          dotnet build ${{ needs.setup.outputs.dotnet-base-path }}
          --configuration Release --no-restore

      # Add dotnet test / dotnet format --verify-no-changes here if wanted

      - name: Wait for front end
        uses: yogeshlonkar/wait-for-jobs@v1
        with:
          jobs: 'Build and test front end'

      - name: Download front end artifact
        uses: actions/download-artifact@v8
        with:
          name:
            ${{ needs.setup.outputs.artifact-prefix }}.frontend-${{
            github.run_number }}
          path: ${{ github.workspace }}/built_frontend

      - name: Combine files
        shell: bash
        run: |
          unzip -o -d ${{ needs.setup.outputs.dotnet-base-path }} ${{ github.workspace }}/built_frontend/frontend.zip
          rm ${{ github.workspace }}/built_frontend/frontend.zip

      # Razor class libraries can carry node_modules that must not be shipped
      - name: Clear node_modules
        shell: bash
        run: find . -name "node_modules" -type d -prune -exec rm -rf '{}' +

      # Keep the zip rooted at the repo root so .umbraco sits at the top level
      - name: Zip solution
        working-directory: ${{ github.workspace }}
        run:
          zip -r ${{ github.workspace }}/cloudsite.zip ./ -x '*.git/*' '*/obj/*'
          '*/bin/*'

      - uses: actions/upload-artifact@v7
        with:
          name: final-cloudsource-${{ github.run_number }}
          path: ${{ github.workspace }}/cloudsite.zip
          retention-days: 1

  publish:
    name: Publish to Umbraco Cloud
    needs: [setup, build-fe, build-be]
    runs-on: ubuntu-latest
    # Only needed so the action can open a fix PR when a deployment fails
    permissions:
      contents: write
      pull-requests: write
    # environment:
    #   name: '<GitHub Environment holding per-environment values>'
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: final-cloudsource-${{ github.run_number }}

      - name: Deploy to Umbraco Cloud
        id: deploy-umbraco
        uses: mattou07/Our.UmbracoCloudAction@v1
        with:
          projectId: ${{ vars.UMBRACO_CLOUD_PROJECT_ID }}
          apiKey: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
          filePath: './cloudsite.zip'
          description: 'Website deployment package'
          version: ${{ needs.setup.outputs.semver }}
          targetEnvironmentAlias: '<environment alias>'
          # Private feed only: password is a reference to a Cloud secret
          nuget-source-name: 'github'
          nuget-source-url: ${{ vars.PACKAGE_FEED_URL }}
          nuget-source-username: 'USERNAME'
          nuget-source-password: '%PACKAGE_VIEW_TOKEN%'
          # Keep unbuilt sources and bin/obj of class libraries out of Cloud's repo
          excluded-paths: '.git/,.github/,<src/Lib/bin>,<src/Lib/obj>,<src/FrontEndSource>'
          noBuildAndRestore: false
          skipVersionCheck: false
          timeoutSeconds: 3200
```

Rules that matter, learned from existing setups:

- Keep the ZIP step and the `publish` job close to the template. The action
  expects the `.umbraco` file at the ZIP root and edits the ZIP in place.
- Pin the action to a release tag (`@v1`), not a branch.
- Exclude `.git/` and `.github/` always (the action's default). Add
  compiled-away sources (frontend source folders, class library `bin`/`obj`) to
  `excluded-paths` to keep the Cloud repository clean.
- If the repository has a `.cloud_gitignore`, the action swaps it in for every
  `.gitignore` in the artifact.
- Package versions in the ZIP must not be lower than those already running in
  Cloud, or Cloud rejects the deployment. Raise them in the repository.
- Keep `noBuildAndRestore: false` unless you accept skipping Cloud's build
  validation.

### Optional extras seen in real pipelines

- **Version stamping** (GitVersion, semantic-release, or a small script) that
  writes the version into `Directory.Build.props` or `appsettings.json` before
  the build, then passes it as `version`.
- **Format and tests** in `build-be`: `dotnet format --verify-no-changes`,
  `dotnet test`.
- **Post-deploy verification job** after `publish` (`needs: [publish]`), e.g. a
  smoke test or end-to-end suite call against the environment URL, run under the
  matching GitHub Environment.
- **A separate CI workflow** (build and test only, no deploy) on pull requests
  and on `hotfix/**` or `iteration/**` branches.
- Some projects deploy previews to other hosting entirely. That is a different
  workflow and does not use this action.

## 6. First run and verification

1. Commit the workflow to the deploy branch, or merge it, then trigger it with
   Actions → the workflow → Run workflow (`workflow_dispatch`).
2. Expect the jobs in order: `setup`, `build-fe` and `build-be`, then `publish`.
   A no-change deployment completes in about a minute after the upload.
3. In the `publish` log look for the artifact upload, "deployment started", and
   a final state of `Completed`. Outputs are `deploymentState`, `deploymentId`,
   `changes` and, on failure, `pr-url`.
4. In the Umbraco Cloud portal, open the environment's deployment history and
   confirm the new entry and commit message.
5. Browse the environment and confirm the change is live.

For a local dry run of just the action (not the build), see `CLAUDE.md` in this
repository: "Deploying to Umbraco Cloud from a local machine". It performs a
real deployment, so point it at a test environment.

## 7. Troubleshooting

| Symptom                                         | Likely cause and fix                                                                                                                                                      |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "No .umbraco file" or artifact rejected         | ZIP is not rooted at the repository root, or the file is missing. ZIP from `${{ github.workspace }}` with `./`                                                            |
| 401 / 403 from the API                          | Wrong or revoked API key, or the project ID does not match the key                                                                                                        |
| ZIP too large                                   | Cloud limit is 256 MB. Exclude `node_modules`, `bin`, `obj`, media and sources via the ZIP `-x` list and `excluded-paths`                                                 |
| Package downgrade failure                       | The failure output lists versions to raise. The action may open a fix PR with Cloud's patch or version bumps; review it                                                   |
| NuGet restore fails on Cloud, passes on runner  | Cloud secret missing or misnamed, so `%NAME%` did not resolve. Check the secret in the portal and the name in the input                                                   |
| Deployment waits a long time before starting    | Another deployment is already running on that environment. The action waits for it                                                                                        |
| Fix PR was not opened                           | The "create pull requests" repository setting is off, the `publish` job lacks `contents: write` / `pull-requests: write`, or the patch did not apply (details are logged) |
| Timeout                                         | Raise `timeoutSeconds`. Large projects need 3000+                                                                                                                         |
| Site looks wrong after a "Completed" deployment | Check frontend output was merged into the ZIP before zipping, and that excluded paths did not remove needed files                                                         |

For a deeper investigation, set `enable-api-logging: 'true'` temporarily. It
uploads a redacted NDJSON log of the API calls as a workflow artifact that
anyone with read access to the repository can download, so turn it off again
afterwards.

## 8. Done checklist

- [ ] `.umbraco` present at the repository root and the `base` path is correct
- [ ] `UMBRACO_CLOUD_API_KEY` secret and `UMBRACO_CLOUD_PROJECT_ID` variable set
- [ ] Cloud secret created for the private feed password, if one is used
- [ ] Workflow trigger branch and `targetEnvironmentAlias` agree
- [ ] `publish` job has `contents: write` and `pull-requests: write`, and the
      repository allows Actions to create pull requests
- [ ] Action pinned to a release tag
- [ ] A manual run completed with state `Completed` and the change is visible in
      the Cloud environment
- [ ] No tokens, keys or project-specific names committed in the workflow
