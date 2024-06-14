This starter kit aims to simplify the developer experience when using Divblox and SvelteKit. 

It provides solutions for:
- database integration
- data modelling
- authentication
- Starter pages for:
  - registration
  - login
  - password reset
  - profile

Prerequisite understanding of what Divblox offers is essential. You can see what the web platform offers [here](https://github.com/divbloxjs/divblox/wiki/Divblox-web-environment)

1. Fork the repository (link)
2. npm install 

The project comes preconfigured with an dxApi key which allows you to pull the core Divblox data model.

You should at your earlier convenience create your own Divblox project, create a dxApi key that gives access to your Divblox data model and update it in your starter project.

The starter comes with a `docker-compose.yml` file that you can use for a local database. If you choose to not use this, just remember to update the database connection details in `divblox/configs/database.config.js` accordingly.

