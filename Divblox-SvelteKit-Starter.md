This starter project aims to simplify the developer experience when using Divblox and SvelteKit. It is basically SvelteKit, with batteries included.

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

## Getting started

1. Download or fork the starter project [here](https://github.com/divbloxjs/dx-sveltekit-starter)
2. run `npm install`
3. Configure a Divblox API key [Read more](https://github.com/divbloxjs/divblox/wiki/Divblox-Configuration#divblox-api-key)
4. Insert all relevant environment variables (More information below)
5. Spin up or connect to a local database (More information below)

The project comes preconfigured with an dxApi key which allows you to pull the core [Divblox data model](https://github.com/divbloxjs/divblox/wiki/Divblox-Data-Models). You can use this key to get started, but you should create your own Divblox project as soon as possible to create a new dxApi key.

There is an example env file in the root of your project (`.example.env`) - which has all the required environment variables. Create an .env file in the root of your project and configure these variables accordingly.

The starter comes with a `docker-compose.yml` file in the divblox folder that you can use for a local database. Simply run docker compose up to get a MySQL database server that is already configured to match your project configuration. If you choose to not use this, just remember to update the database connection details in `divblox/configs/database.config.js` accordingly.

Finally, you can run `npm run seedUsers` to add the 'User' and 'Admin' user roles, with 'user@example.com' and 'admin@example.com' accounts with default passwords 'password'.




