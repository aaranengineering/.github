# Aaran Engineering

Aaran Engineering is an organization for shared tools, automation, and
engineering infrastructure.

## Repository map

```mermaid
graph TD
    org["aaranengineering"]

    org --> github[".github"]
    org --> management["Github-Management"]

    github --> profile["Organization profile"]
    github --> workflows["Reusable workflows"]
    github --> community["Community defaults"]

    management --> automation["GitHub organization automation"]

    classDef hub fill:#DDF4FF,stroke:#0969DA,color:#1F2328
    classDef repo fill:#D8B9FF,stroke:#8250DF,color:#1F2328
    classDef purpose fill:#F6F8FA,stroke:#57606A,color:#1F2328

    class org hub
    class github,management repo
    class profile,workflows,community,automation purpose
```

## Repositories

| Repository | Purpose |
| --- | --- |
| [`.github`](https://github.com/aaranengineering/.github) | Organization profile, shared configuration, community defaults, and reusable GitHub Actions workflows. |
| [`Github-Management`](https://github.com/aaranengineering/Github-Management) | Automation and configuration for managing the GitHub organization. |

## Keeping this map current

When repositories are added, renamed, archived, or given a new purpose:

1. Update the Mermaid diagram.
2. Update the repository table.
3. Link to the repository and briefly describe what belongs there.

