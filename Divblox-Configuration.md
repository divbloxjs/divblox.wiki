After running `npx divblox -i` you will be left with a folder structure looking like this:

![image](https://github.com/divbloxjs/divblox/assets/60684710/8a82fe7d-5593-4dd0-8abb-1681131b687e)

Let's start with the `dx.config.j` file. It lives in the root of your project and is the base configuration for how you will use the Divblox CLI. 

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

### dxApiKey

This is obtained from a project registered on [Divblox.app](https://web.divblox.app/). 

The API key have the following permissions:
* Push Data Model
* Pull Data Model

More operations will become available as further integration with the platform is developed.

