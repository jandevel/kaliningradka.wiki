## Commit Message Guidelines

The header has a special format that includes a type, a scope and a subject:

`<type>(<scope>): <subject>`

### Type
Must be one of the following:

- ci: Changes to CI configuration files and scripts
- docs: Documentation only changes
- feat: A new feature
- fix: A bug fix
- perf: A code change that improves performance
- refactor: A code change that neither fixes a bug nor adds a feature
- style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- test: Adding missing tests or correcting existing tests

### Scope
The scope should be the name of the domain affected.

The following is the list of supported scopes:
- data (data collection and processing existing data)
- model (building and refining ML models)
- dev (software engineering tasks)
- eda
- infrastructure

### Subject
The subject contains a succinct description of the change:
- use the imperative, present tense: "change" not "changed" nor "changes"
- don't capitalize the first letter
- no dot (.) at the end