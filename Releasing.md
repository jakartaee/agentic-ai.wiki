Every release, from a milestone to the final one, goes through the same two
Jenkins jobs, described on [Jenkins Jobs](Jenkins-Jobs). A final release also
goes through the Specification Committee's release review under the
[Eclipse Foundation Specification Process](https://www.eclipse.org/projects/efsp/).

Versions follow the pattern `1.0.0-M1` for a milestone, `1.0.0-RC1` for a
release candidate and `1.0.0` for the final release. A milestone or release
candidate needs no review or ballot.

## A milestone or release candidate

1. **Check `main`.** The latest
   [Main build](https://github.com/jakartaee/agentic-ai/actions) is green and the
   snapshot job has published from the current commit.
2. **Stage it.** Run `agentic-ai-staging` on `main` with the new
   `RELEASE_VERSION`, the current snapshot as `DEVELOPMENT_VERSION`, and
   `SPEC_STATUS` set to `Draft`.
3. **Check what was staged.**
   - The API and TCK POMs exist under
     `https://repo.eclipse.org/repository/ee4j-staging/jakarta/agentic-ai/`.
   - The GitHub release is a pre-release with five assets.
   - `https://download.eclipse.org/agentic-ai/<version>/agentic-ai-tck-<version>.zip.sha256`
     matches the `.sha256` on the GitHub release.
4. **Tell the implementations.** Send them the TCK URL, its SHA-256 and the
   release link, and let them run against the staged version.
5. **Publish it.** Run `agentic-ai-release` with `DRY_RUN` set to `true`, read
   the log, then run it again with `DRY_RUN` set to `false`. Confirm the
   publication as [Jenkins Jobs](Jenkins-Jobs#release) describes.
6. **Update the published pages.**
   - Open a pull request against
     [jakartaee/specifications](https://github.com/jakartaee/specifications)
     that adds the release's HTML and PDF to `agentic-ai/1.0/`, replaces
     `apidocs/` with the release's unpacked Javadoc (without `META-INF`), and
     points `_index.md` at the new documents, TCK and Maven coordinates. Keep
     earlier milestones' documents so existing links keep working, and keep
     the page titled "(under development)". The API sample on the page follows
     the one in this repository's `README.md`.
   - On `gh-pages`, update the banner and the "Get it" version in
     `content.html` as soon as the release is on Maven Central.
   - Once the specification pull request is merged and live, point the
     specification cards in `content.html` and the specification links in
     `tutorial/index.html` at the new documents.
   - Update the version named in `examples/README.md`.
7. **Announce it** on [agentic-ai-dev@eclipse.org](https://accounts.eclipse.org/mailing-list/agentic-ai-dev).

## The final release

### Before staging

- The project's [release record](https://projects.eclipse.org/projects/ee4j.agentic-ai)
  for the version exists in the Eclipse PMI. A project lead creates it from
  the Committer Tools panel. The release review links to it, and the
  specification page links to its plan.
- The TCK Reference Guide explains how to run the TCK against each compatible
  implementation used for the release, as the
  [TCK Process](https://jakarta.ee/committees/specification/tckprocess/)
  requires.
- Every dependency in `DEPENDENCIES` is `approved`. The Main build fails
  otherwise.
- At least one compatible implementation passes the TCK from a recent snapshot
  or release candidate, all tests with `Skipped: 0`.

### Staging and certification

1. Run `agentic-ai-staging` on `main` with `RELEASE_VERSION` set to the final
   version, the next snapshot as `DEVELOPMENT_VERSION`, and `SPEC_STATUS` set to
   `Final Release`.
2. Each compatible implementation runs the TCK from
   `https://download.eclipse.org/agentic-ai/<version>/` against the staged API,
   publishes a results summary, and files a
   [certification request](https://github.com/jakartaee/agentic-ai/issues/new?template=certification.yml)
   whose SHA-256 matches the staged zip.

### Release review

1. Open a pull request against
   [jakartaee/specifications](https://github.com/jakartaee/specifications)
   from the
   [release review template](https://github.com/jakartaee/specifications/blob/master/.github/PULL_REQUEST_TEMPLATE/04_release_review.md).
   It adds `jakarta-agentic-ai-spec-1.0.pdf` and `.html` (the GitHub release
   assets, renamed), the Javadoc as `apidocs/`, and an `_index.md` with the
   final links uncommented and the milestone links removed. The template also
   asks for the staging repository URL, the staged TCK URL, the certification
   request and the release record.
2. Email [emo@eclipse.org](mailto:emo@eclipse.org) with a link to the pull
   request to start the review, and ask the PMC for approval at
   [ee4j-pmc@eclipse.org](mailto:ee4j-pmc@eclipse.org).
3. The Specification Committee runs the ballot.

### After the ballot passes

The committee's mentor merges the specification pull request, publishes the
signed TCK under `https://download.eclipse.org/jakartaee/agentic-ai/1.0/`, and
opens an issue in this repository with the remaining checklist. Then

1. run `agentic-ai-release` for the version, a dry run first, and confirm the
   publication,
2. approve the certification requests,
3. check every link on the specification page,
4. point the site and the tutorial at the final documents and update
   `examples/README.md`,
5. close the version's GitHub milestone, and
6. announce the release.

A later service release (`1.0.1`) needs no release review. Its specification
pull request uses the
[service release template](https://github.com/jakartaee/specifications/blob/master/.github/PULL_REQUEST_TEMPLATE/05_service_release.md)
and adds a change log page.
