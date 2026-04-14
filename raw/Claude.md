### Available scopes

|Scope|Location|Who it affects|Shared with team?|
|---|---|---|---|
|**Managed**|Server-managed settings, plist / registry, or system-level `managed-settings.json`|All users on the machine|Yes (deployed by IT)|
|**User**|`~/.claude/` directory|You, across all projects|No|
|**Project**|`.claude/` in repository|All collaborators on this repository|Yes (committed to git)|
|**Local**|`.claude/settings.local.json`|You, in this repository only|No (gitignored)|
