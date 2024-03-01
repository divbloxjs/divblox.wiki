The Divblox Sync operation synchronizes the provided data model with a configured database. This alters the configured database by:
- Ensuring tables for every data model entity are present
- Ensuring table structures match entity definitions

> [!CAUTION] 
> This process is destructive when removing or renaming existing entities/attributes.

**Usage**: `npx divblox -s` or `npx divblox --sync`

If a valid dxApiKey is provided within the [[Divblox configuration|Divblox Configuration]] (`dx.config.js`), Divblox will retrieve the project's core data model from the Divblox web environment before proceeding with synchronization.

`npx divblox -s accept-all` will accept all user prompts automatically.

`npx divblox -s skip-pull` will NOT pull the core data model from Divblox web environment before syncing.

> [!NOTE]
> Divblox currently only supports MYSQL databases.
