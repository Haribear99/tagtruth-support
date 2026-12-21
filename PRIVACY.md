# TagTruth privacy policy

Effective 21 December 2026 · Forge evaluation build for Jira Cloud

The TagTruth developer, [Haribear99](https://github.com/Haribear99), provides this app for evaluating release checks. Use a dedicated test project with public sample data. Avoid sensitive or confidential content.

## What the app processes and why

- To compare Jira with a release, TagTruth reads project and version information, issue keys, summaries, fields such as status and Fix versions, issue relationships, and relevant repository links. It processes tags, branches, commit identifiers and messages, and pull or merge request metadata. These fields can contain personal information. Provider responses may also include author details and code changes.
- To check permissions, identify who connected a repository, track setup and changes, run jobs and deliver exports, TagTruth processes Atlassian account IDs. It stores IDs with some configuration, sample, run and edit records.
- The sample loader creates issues and versions in Jira. A person can confirm a Fix versions change under their own Jira permissions. Checks use the app's access. TagTruth filters issue results for the viewer and uses the repository connection's visibility settings for commit details. This visibility setting does not check each viewer's Git account. Project viewers can receive repository settings and the connector's account ID.
- Optional integrations use repository credentials and a CI signing secret. A signed CI request may supply repository, tag and project information. The built-in public sample requires no personal repository credential.

## Where information goes

TagTruth runs on Atlassian Forge and uses Forge hosted storage, including secret storage for supplied repository credentials and the CI signing secret. It sends Jira queries and updates to Atlassian. Repository requests go to the relevant provider, GitHub, Bitbucket Cloud or GitLab.com. Requests may include the repository path, tags, branch, commit or review identifiers and authentication information. The provider processes these requests under its own policies.

If you use Rovo or an external MCP client, that service can receive the question and permitted results, including issue and commit details. Check the service's data practices before sharing. Anyone who receives a downloaded report can keep a copy. Operational logs may include project keys, version and run identifiers, counts, status and error codes. Support requests on GitHub are public.

## How long information stays

Temporary check chunks have a two-day expiry and the app attempts earlier cleanup. Multi-part export snapshots expire after ten minutes. Settings, account references, published results, evidence, indexes and sample state can persist for the installation without a fixed app-level expiry. The project's recent edit list holds up to 100 entries. Trimming a list does not erase the underlying reports.

Disconnecting a repository requests removal of its stored credential. Revoke credentials at the provider as well. Disconnecting does not erase historical reports, undo Jira edits or remove sample records. Jira records remain subject to site controls. Atlassian controls the lifecycle of Forge storage after uninstall. See [Forge hosted storage](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

## Your choices and requests

Ask your site administrator about permissions, disabling integrations, removing sample data in Jira or uninstalling the app. For access, correction, deletion or privacy questions, [contact TagTruth support](https://github.com/Haribear99/tagtruth-support/issues/new) and request a private follow-up. Do not include personal details, credentials or project content in a public issue. Requests may require verification and coordination with your site administrator. There is no self-service, account-wide erasure button in this build.
