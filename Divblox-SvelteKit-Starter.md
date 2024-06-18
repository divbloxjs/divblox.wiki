This starter project aims to simplify the developer experience when using Divblox and SvelteKit. It is basically SvelteKit, with batteries included.

A basic understanding of what Divblox offers is essential. Read the Divblox documentation [here](https://github.com/divbloxjs/divblox/wiki). 

This starter project provides for:
- [Data Modelling](https://github.com/divbloxjs/divblox/wiki/Divblox-Data-Models) and [Database Integration](https://github.com/divbloxjs/divblox/wiki/Divblox-Sync) via the Divblox CLI
- Basic Authentication using sessions and user roles
- Starter pages for:
  - Registration
  - Login
  - Password Reset
  - Profile

## Getting started

1. Download or fork the starter project [here](https://github.com/divbloxjs/dx-sveltekit-starter)
2. run `npm install`
3. Create a Divblox project on [divblox.app](https://web.divblox.app) and configure a Divblox API key [Read more](https://github.com/divbloxjs/divblox/wiki/Divblox-Configuration#divblox-api-key)
4. Spin up or connect to a local database (More information below)
5. run `npx divblox -s` to synchronise your data model with your database
6. Insert all relevant environment variables (More information below)
7. run `npm run dev` to start your development server
8. run `npm run seedUsers` (More information below)

### Integration with [Divblox](https://web.divblox.app)
The project comes preconfigured with a dxApi key which allows you to pull the core [Divblox data model](https://github.com/divbloxjs/divblox/wiki/Divblox-Data-Models). You can use this key to get started, but you should create your own Divblox project as soon as possible to create a new dxApi key.

### Configuration & setup
There is an example `.env` file in the root of your project called `.example.env`. This file contains an example of all the required environment variables. Create a file named `.env` in the root of your project and configure these variables accordingly in there.

### Database setup
The starter comes with a `docker-compose.yml` file in the divblox folder that you can use for a local database. Simply run `docker compose up` to get a MySQL database server that is already configured to match your project configuration. If you choose not to use this, just remember to update the database connection details in `divblox/configs/database.config.js` accordingly.

### Before initial run
Finally, run `npm run seedUsers` to add the 'User' and 'Admin' user roles, with 'user@example.com' and 'admin@example.com' accounts with default passwords 'password'. User roles are required in the database for registration to work.

### Deployment
The project comes with a Dockerfile that will build the project using SvelteKit's node adaptor. If you have specific deployment requirements, simply refer to [SvelteKit's documentation relating to deployment](https://kit.svelte.dev/docs/building-your-app)




