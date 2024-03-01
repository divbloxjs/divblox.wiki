After running `npx divblox -i` a typical Divblox folder structure could look like this:

![image](https://github.com/divbloxjs/divblox/assets/60684710/8a82fe7d-5593-4dd0-8abb-1681131b687e)

A Divblox project is configured by modifying the `dx.config.js` file which lives in the root of your project.

```js
export default {
    dxApiKey: "some_super_secret_key", // Divblox API key used to access resources stored there
    environment: "local", // Current environment,
    dataModelPath: "divblox/configs/datamodel.json", // Path from route to the data model JSON file
    databaseConfigPath: "divblox/configs/database.config.js", // Path from root to the database configuration file
    databaseCaseImplementation: "snakecase", // Allowed options ['snakecase'|'camelcase'|'pascalcase']
    ormImplementation: "prisma", // Supported options ['none','prisma']; If defined, the relevant orm will automatically be installed and used for things like component generation
};
```

### Divblox API Key

Connects a local development environment to the Divblox web environment. Obtained from a project registered on [Divblox.app](https://web.divblox.app/).

The API key can have the following permissions:
* Push Data Model
* Pull Data Model

More operations will become available as further integration with the platform is developed.

### Environment

The current environment of a project. Useful for when needing to inform end-users that they are in testing environments.

### Data Model Path 

The path to the project's `data-model.json` file. This is the data model that will be read when synchronising the database. This wil also be used when pushing/pulling to the web data modeller on [Divblox](https://web.divblox.app/)

### Database Config Path 

The path to the project's `database.config.js` file. This can be left in the project, or completely overwritten by ENV variables. Refer to the generated file for ENV variable naming conventions.

This configuration is used to specify connection settings for the database. Read more [[here|Divblox-Folder-Structure#configuration-folder]]

### Database Case Implementation

The case with which to synchronize the database. Supported options are `snakecase|camelcase|pascalcase`

### Orm Implementation

The ORM you would like to use for this project. Currently only Prisma is supported.