**Usage**: `npx divblox -s` or `npx divblox --sync`

Synchronizes the provided data model with a given database server.

If a valid dxApiKey is provided - will retrieve the project's core data model and synchronize that.
- Can provide a `accept-all` flag to accept all user prompts.
- Can provide a `skip-pull` flag to NOT pull latest data model from divblox.app (even if dxApiKey exists)