This starter project aims to simplify the developer experience when using Divblox and SvelteKit. It is basically SvelteKit, with batteries included.

A basic understanding of what Divblox offers is essential. Read the Divblox documentation [here](https://github.com/divbloxjs/divblox/wiki). 

This starter project provides for:
- [Data Modelling](https://github.com/divbloxjs/divblox/wiki/Divblox-Data-Models), [Database Integration](https://github.com/divbloxjs/divblox/wiki/Divblox-Sync) and [ORM](https://github.com/divbloxjs/divblox/wiki/3rd-Party-ORMs) via the Divblox CLI
- Basic Authentication using sessions and user roles
- Starter pages for:
  - Registration
  - Login
  - Password Reset
  - Profile
- [[Generation of CRUD functionality|Divblox Component Generation]] and pages based on the provided Data model

## 1. Getting started

- Download or fork the starter project [here](https://github.com/divbloxjs/dx-sveltekit-starter)
- run `npm install`

## 2. Integration with [Divblox](https://web.divblox.app)
Create a Divblox project on [divblox.app](https://web.divblox.app) and configure a Divblox API key [Read more](https://github.com/divbloxjs/divblox/wiki/Divblox-Configuration#divblox-api-key).

The project comes preconfigured with a default public dxApi key which allows you to pull the core [Divblox data model](https://github.com/divbloxjs/divblox/wiki/Divblox-Data-Models). You can use this key to get started, but you should create your own Divblox project as soon as possible to create a new dxApi key.

## 3. Before initial run
### 3.1 Database setup
The starter comes with a `docker-compose.yml` file in the divblox folder that you can use for a local database. Simply run `docker compose up` to get a MySQL database server that is already configured to match your project configuration. If you choose not to use this, just remember to update the database connection details in `divblox/configs/database.config.js` accordingly.

run `npx divblox -s` to synchronise your data model with your database whenever you've made changes to your data model.

### 3.2 Configuration & setup
There is a file in the root of your project called `.example.env`. This file contains an example of all the environment variables that the project requires. Create a new file named `.env` in the root of your project and configure these variables accordingly in there before starting your development server.

### 3.3 Initialising the database
Lastly, before starting your development server for the first time, run `npm run initialise` to add the 'User' and 'Admin' user roles, with 'user@example.com' and 'admin@example.com' accounts with default passwords 'password'. User roles are required in the database for registration to work. This can be changed to initialise any data you would need.

## 4. Development
run `npm run dev` to start the SvelteKit development server. [SvelteKit Docs](https://kit.svelte.dev/)

A typical Divblox development workflow would include:
1. Update your [[data model|Divblox Data Models]]
2. [[Synchronise| Divblox Sync]] your data model with your database
3. [[Generate|Divblox Component Generation]] CRUD components
4. Modify the CRUD components and build custom functionality

## 5. Deployment
The project comes with a Dockerfile that will build the project using SvelteKit's node adaptor. If you have specific deployment requirements, simply refer to [SvelteKit's documentation relating to deployment](https://kit.svelte.dev/docs/building-your-app)




