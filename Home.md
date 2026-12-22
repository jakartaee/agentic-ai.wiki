Jakarta Agentic AI is a vendor-neutral Jakarta EE API for building, deploying
and running AI agents. This wiki holds the project's operational documentation,
for committers who build, stage and release it. Everything about using the API
lives on the [project site](https://jakartaee.github.io/agentic-ai/) and in the
[specification](https://jakarta.ee/specifications/agentic-ai/1.0/).

## Pages

| Page | What it covers |
|---|---|
| [Jenkins Jobs](Jenkins-Jobs) | The three Eclipse Jenkins jobs, their parameters and what each one publishes |
| [Releasing](Releasing) | Step-by-step procedures for a milestone or release candidate and for a final release |

## Where things are

| What | Where |
|---|---|
| Source | [jakartaee/agentic-ai](https://github.com/jakartaee/agentic-ai) (`main`), with the site on the `gh-pages` branch |
| Project site and tutorial | https://jakartaee.github.io/agentic-ai/ |
| Specification page | https://jakarta.ee/specifications/agentic-ai/1.0/, from [jakartaee/specifications](https://github.com/jakartaee/specifications/tree/master/agentic-ai) |
| Releases | [GitHub releases](https://github.com/jakartaee/agentic-ai/releases), with the specification HTML and PDF, the Javadoc and the TCK |
| API and TCK jars | [Maven Central](https://central.sonatype.com/namespace/jakarta.agentic-ai), `jakarta.agentic-ai:jakarta.agentic-ai-api` and `jakarta.agentic-ai:jakarta.agentic-ai-tck` |
| TCK distribution | https://download.eclipse.org/agentic-ai/, one directory per version |
| Jenkins | https://ci.eclipse.org/agentic-ai/ |
| Eclipse project | [ee4j.agentic-ai](https://projects.eclipse.org/projects/ee4j.agentic-ai) |
| Mailing list | [agentic-ai-dev@eclipse.org](https://accounts.eclipse.org/mailing-list/agentic-ai-dev) |

## TCK challenges and certification

Implementations certify through the issue templates in this repository. A
[TCK challenge](https://github.com/jakartaee/agentic-ai/issues/new?template=tck-challenge.yml)
gets the `challenge` label, and a
[certification request](https://github.com/jakartaee/agentic-ai/issues/new?template=certification.yml)
gets the `certification` label. The TCK Reference Guide in the distribution
explains both.
