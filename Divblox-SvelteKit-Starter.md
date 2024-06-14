This starter kit aims to simplify the developer experience when using Divblox and SvelteKit. 

Prerequisite understanding of what Divblox offers is essential. You can see what the web platform offers [here](https://github.com/divbloxjs/divblox/wiki/Divblox-web-environment). 

This starter project provides for:
- [Database Integration](https://github.com/divbloxjs/divblox/wiki/Divblox-Sync)
- [Data Modelling](https://github.com/divbloxjs/divblox/wiki/Divblox-Data-Models)
- Basic Authentication using sessions and user roles
- Starter pages for:
  - Registration
  - Login
  - Password Reset
  - Profile

1. Fork the repository (link)
2. run `npm install`
3. Configure Divblox API key
4. Insert all relevant environment variables
5. Spin up or connect to a local database

The project comes preconfigured with an dxApi key which allows you to pull the core Divblox data model. You can use this to get started, but should create your own Divblox project as soon as possible, create a dxApi key that gives access to your Divblox data model and update it in your starter project.

There is an example `.example.env` file in the root of your project - which has every environment variable you will need given. Update them with your own details.

The starter comes with a `docker-compose.yml` file that you can use for a local database. If you choose to not use this, just remember to update the database connection details in `divblox/configs/database.config.js` accordingly.

Finally, you can run `npm run seedUsers` to add the 'User' and 'Admin' user roles, with 'user@example.com' and 'admin@example.com' accounts with default passwords 'password' 




