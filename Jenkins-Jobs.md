The project has three jobs on [Eclipse Jenkins](https://ci.eclipse.org/agentic-ai/).
Each is a multibranch pipeline defined by a Jenkinsfile under
[`ci/`](https://github.com/jakartaee/agentic-ai/tree/main/ci) in this
repository, so a change to a job is a pull request like any other.

| Job | Jenkinsfile | Started by | Publishes |
|---|---|---|---|
| [`agentic-ai-snapshot-publish`](https://ci.eclipse.org/agentic-ai/job/agentic-ai-snapshot-publish/job/main/) | `ci/snapshot-publish/Jenkinsfile` | Every push to `main` | Snapshot jars and the snapshot TCK zip |
| [`agentic-ai-staging`](https://ci.eclipse.org/agentic-ai/job/agentic-ai-staging/job/main/) | `ci/staging/Jenkinsfile` | A committer | A tagged release in Eclipse staging, a GitHub release and the TCK zip |
| [`agentic-ai-release`](https://ci.eclipse.org/agentic-ai/job/agentic-ai-release/job/main/) | `ci/release/Jenkinsfile` | A committer | The staged release on Maven Central |

Every job also indexes pull request branches. On a branch other than `main`,
or when the build was started by branch indexing rather than a person, the
publishing stages are skipped, so a pull request's run only shows that its
Jenkinsfile still parses.

To run the staging or release job, sign in to Jenkins with your Eclipse
account, open the job's **`main`** branch, choose **Build with Parameters**,
fill in the parameters and start the build. Always use `main`. The staging job
releases from the branch it runs on and pushes back to it.

## Snapshot publishing

`agentic-ai-snapshot-publish` runs after each push to `main`. It waits for a
one-hour quiet period and runs at most once an hour, so a burst of pushes
produces one build. If the version on `main` ends in `-SNAPSHOT`, it

- deploys the parent pom, the API and the TCK to the
  [Central Portal snapshot repository](https://central.sonatype.com/repository/maven-snapshots/), and
- copies the TCK zip and its SHA-256 to
  `https://download.eclipse.org/agentic-ai/<version>-SNAPSHOT/`, replacing the
  previous snapshot, so implementations can try the distribution itself before
  a release.

It needs no attention and takes no parameters.

## Staging

`agentic-ai-staging` turns the current `main` into a release candidate for
every channel at once. Nothing it publishes is final until the release job
promotes it.

| Parameter | Example | Meaning |
|---|---|---|
| `RELEASE_VERSION` | `1.0.0-RC1`, `1.0.0` | The version to release. It becomes the git tag. |
| `DEVELOPMENT_VERSION` | `1.0.0-SNAPSHOT`, `1.0.1-SNAPSHOT` | The version `main` moves to afterwards. After a milestone or release candidate it is usually the same snapshot as before. |
| `SPEC_STATUS` | `Draft`, `Final Release` | The status stamped on the specification document. `Final Release` also makes the GitHub release a full release instead of a pre-release. |

The job runs three stages.

1. **Stage API to Eclipse Nexus.** It sets the version, commits
   `[Jenkins staging job] Preparing release <version>`, tags it, and deploys
   the parent pom, the API and the TCK to the
   [`ee4j-staging`](https://repo.eclipse.org/repository/ee4j-staging/jakarta/agentic-ai/)
   repository (the project's `agentic-ai-maven2-staging`, signed with the
   project's GPG key). It then sets the development version, commits
   `[Jenkins staging job] Preparing next development iteration`, and pushes
   `main` and the tag. The build page keeps the specification documents and
   the TCK zip as artifacts.
2. **Publish Spec to GitHub Release.** It creates the
   [GitHub release](https://github.com/jakartaee/agentic-ai/releases) for the
   tag, with generated release notes, and attaches the specification HTML and
   PDF (`jakarta-agentic-ai-<version>.html` and `.pdf`), the API Javadoc jar,
   the TCK zip (`agentic-ai-tck-<version>.zip`) and its `.sha256`.
3. **Publish TCK to download.eclipse.org.** It copies the same zip and
   `.sha256` to `https://download.eclipse.org/agentic-ai/<version>/` and checks
   the checksum on the server. This is the URL a certification request and the
   release review cite, while the API is still in staging.

If a run fails, fix the cause and run it again with the same parameters. The
GitHub release and download stages replace whatever an earlier run uploaded,
and the tag is moved to the new commit.

## Release

`agentic-ai-release` promotes a staged version to Maven Central. For a final
release, run it only after the Specification Committee ballot has passed.

| Parameter | Example | Meaning |
|---|---|---|
| `RELEASE_VERSION` | `1.0.0-RC1` | A version the staging job staged. Its tag must exist. |
| `DRY_RUN` | `true` | Rehearse the run without changing download.eclipse.org or publishing to Maven Central. |

The job runs two stages.

1. **Check TCK on download.eclipse.org.** It confirms that the zip on
   download.eclipse.org matches the checksum attached to the GitHub release,
   which is the zip implementations certified with. For a final release it
   then removes the `<version>-SNAPSHOT` directory there.
2. **Promote Staged API to Maven Central.** It checks out the tag, confirms the
   tag builds `RELEASE_VERSION`, and runs the EE4J parent's `promote-stage`
   profile for the parent pom, the API and the TCK. That downloads them from
   Eclipse staging, signs and bundles them, uploads the bundle to the Central
   Portal and publishes it once Central has validated it.

**Check the log, not just the result.** The Central plugin logs a failed
publication without failing the build, so a green build is not proof. A
successful run logs `Publication OK for module` and, a few minutes later,
`https://repo1.maven.org/maven2/jakarta/agentic-ai/jakarta.agentic-ai-api/<version>/`
exists. The staged copies stay in Eclipse staging afterwards.

## Credentials

The jobs use credentials held by the Eclipse Jenkins instance, so no committer
needs keys of their own.

| Credential | Used for |
|---|---|
| `secret-subkeys.asc`, `gpg-passphrase` | Signing artifacts |
| `github-bot-ssh` | Pushing the release commits and tag |
| `github-bot-token` | Creating GitHub releases and reading their assets |
| `projects-storage.eclipse.org-bot-ssh` | Writing to `download.eclipse.org/agentic-ai/` as `genie.agentic-ai` |

`genie.agentic-ai` can create directories under `/agentic-ai/` only. After a
final release, the Specification Committee publishes the signed TCK under
`download.eclipse.org/jakartaee/agentic-ai/`, which the project never writes to.
