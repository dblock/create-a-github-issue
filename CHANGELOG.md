### 3.5.2 (Next)

* [#312](https://github.com/dblock/create-a-github-issue/pull/312): Update dependencies - [@dblock](https://github.com/dblock).
* [#315](https://github.com/dblock/create-a-github-issue/pull/315): Upgrade npm-package-release to 0.8.0 and the reusable release workflow tag to `v0.8.0` - [@dblock](https://github.com/dblock).
* [#325](https://github.com/dblock/create-a-github-issue/pull/325): Pin GitHub Actions to commit SHAs, and have Dependabot update npm-package-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* Your contribution here.

### 3.5.1 (2026/11/26)

* [#247](https://github.com/dblock/create-a-github-issue/pull/247): Remove Renovate configuration and Renovate-specific workflow conditions - [@dblock](https://github.com/dblock).
* [#250](https://github.com/dblock/create-a-github-issue/pull/250): Rename the Node CI workflow to Test with Title Case job and step names, and run unit tests on Node 24 (the action runtime) and Node 26 - [@dblock](https://github.com/dblock).
* [#253](https://github.com/dblock/create-a-github-issue/pull/253): Lint TypeScript, JavaScript, and Markdown with ESLint in a Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#258](https://github.com/dblock/create-a-github-issue/pull/258): Speed up CI by cancelling superseded pull request runs, setting job timeouts, and caching npm downloads - [@dblock](https://github.com/dblock).
* [#9](https://github.com/dblock/create-a-github-issue/issues/9): Upload workspace files matching the attachments input as a workflow artifact and expose its link and file list to templates, and publish every built file in releases - [@dblock](https://github.com/dblock).
* [#302](https://github.com/dblock/create-a-github-issue/pull/302): Release with npm-package-release from a manually dispatched Release workflow that tags a build commit containing `dist/` and moves the `vX.Y` and `vX` tags, replacing the Publish workflow - [@dblock](https://github.com/dblock).

### 3.5.0 (2026/10/19)

* [#224](https://github.com/dblock/create-a-github-issue/pull/224): Correct project names and Node.js development instructions in the contribution guide - [@dblock](https://github.com/dblock).
* [#210](https://github.com/dblock/create-a-github-issue/pull/210): Add live CI integration coverage for issue lifecycle, metadata, templating, and failure cases with disposable resource cleanup - [@dblock](https://github.com/dblock).
* [#209](https://github.com/dblock/create-a-github-issue/pull/209): Simplify issue orchestration and failure reporting, and validate front matter field types before API requests - [@dblock](https://github.com/dblock).
* [#213](https://github.com/dblock/create-a-github-issue/pull/213): Remove unreleased Projects v2 support because it requires credentials beyond the default workflow token - [@dblock](https://github.com/dblock).
* [#178](https://github.com/JasonEtco/create-an-issue/issues/178): Quote rendered titles and paginate exact-title duplicate searches, failing safely on incomplete results - [@dblock](https://github.com/dblock).
* [#165](https://github.com/JasonEtco/create-an-issue/issues/165): Resolve Nunjucks includes from the workspace and document adding generated reports to issue bodies - [@dblock](https://github.com/dblock).
* [#170](https://github.com/JasonEtco/create-an-issue/issues/170), [#155](https://github.com/JasonEtco/create-an-issue/issues/155): Document literal Nunjucks syntax and YAML quoting for titles beginning with backticks - [@dblock](https://github.com/dblock).
* [#39](https://github.com/dblock/create-a-github-issue/issues/39): Retry GitHub API rate limits with bounded, header-aware delays - [@dblock](https://github.com/dblock).
* [#162](https://github.com/JasonEtco/create-an-issue/issues/162): Add opt-in reopening of matched closed issues with reopen_existing - [@dblock](https://github.com/dblock).
* [#199](https://github.com/JasonEtco/create-an-issue/issues/199): Support issue types in template front matter - [@dblock](https://github.com/dblock).
* [#8](https://github.com/dblock/create-a-github-issue/issues/8): Support creating, searching for, and updating issues in another repository with the repo input - [@dblock](https://github.com/dblock).
* [#110](https://github.com/dblock/create-a-github-issue/issues/110): Support template variables in front matter assignees and the assignees input - [@dblock](https://github.com/dblock).
* [#190](https://github.com/dblock/create-a-github-issue/pull/190): Updated dependencies while keeping TypeScript compatible with ts-jest - [@dblock](https://github.com/dblock).
### 3.4.1 (2026/10/04)

* [#198](https://github.com/dblock/create-a-github-issue/pull/198): Dependency maintenance release with updated runtime dependencies, development tooling, and CI actions - [@dblock](https://github.com/dblock).

### 3.4.0 (2026/03/28)

* [#175](https://github.com/dblock/create-a-github-issue/pull/175): Upgrade action to run on node24 - [@stefanvanburen](https://github.com/stefanvanburen).
* [#178](https://github.com/dblock/create-a-github-issue/pull/178): Skip changelog check for dependabot and renovate PRs - [@dblock](https://github.com/dblock).

### 3.3.0 (2026/02/04)

* [#168](https://github.com/dblock/create-a-github-issue/pull/168): Upgraded @actions/core to 3.0 with ESM support - [@dblock](https://github.com/dblock).
* [#169](https://github.com/dblock/create-a-github-issue/pull/169): Removed deprecated actions-toolkit, use @actions/core and @actions/github directly - [@dblock](https://github.com/dblock).

### 3.2.0 (2024/04/25)

* [#123](https://github.com/dblock/create-a-github-issue/pull/123): Update action to run on node20 - [@pkwarren](https://github.com/pkwarren).

### 3.1.1 (2022/10/25)

* [#29](https://github.com/dblock/create-a-github-issue/pull/29): Added RELEASING.md - [@dblock](https://github.com/dblock).

### 3.1.0 (2022/10/25)

* [#4](https://github.com/dblock/create-a-github-issue/pull/4): Inserted missing space between `${searchExistingType}` and `issues` - [@PF4Public](https://github.com/PF4Public).
* [#11](https://github.com/dblock/create-a-github-issue/pull/11): Configured Renovate - [@dblock](https://github.com/dblock).
* [#15](https://github.com/dblock/create-a-github-issue/pull/15): Added CHANGELOG verifier CI - [@dblock](https://github.com/dblock).
* [#28](https://github.com/dblock/create-a-github-issue/pull/28): Upgraded to Node 16 - [@dblock](https://github.com/dblock).

### 3.0.0 (2021/12/3)

* [#120](https://github.com/JasonEtco/create-an-issue/pull/120): Sets outputs when an issue is updated or found - [@dblock](https://github.com/dblock).
* [#119](https://github.com/JasonEtco/create-an-issue/pull/119): Adds support for mustache templates in labels - [@dblock](https://github.com/dblock).
* [#118](https://github.com/JasonEtco/create-an-issue/pull/118): Fixes `search_existing=all` - [@dblock](https://github.com/dblock).
* Initial fork from unmaintained [JasonEtco/create-an-issue](https://github.com/JasonEtco/create-an-issue).
