Upon successfully running `npx divblox -i` there will be a Divblox folder in the project root which looks like this:

![image](https://github.com/divbloxjs/divblox/assets/60684710/e418f273-00c2-44ae-b54e-4a0aa49e0683)

### Configuration Folder

This folder contains the files: 
* `database.config.js`
* `datamodel.json`

The Database configuration file stores the credentials needed to connect to the configured database. Each of the sensitive fields can be overwritten by node ENV variables.

__database.config.js__
```js
// This file is specific to the environment you are deploying to
export default {
    // The Divblox data modeller uses the concept of modules that allows you
    // to create tables grouped into different schemas on the same database server
    modules: [{ moduleName: "main", schemaName: "dxdatabase" }],
    host: "localhost", // overwritten by DB_HOST
    user: "dxuser", // overwritten by DB_USER
    password: "secret", // overwritten by DB_PASSWORD
    port: 3311, // overwritten by DB_PORT
    ssl: false, // overwritten by DB_SSL
};
```

The `datamodel.json` file will be empty upon initial load - and should be created using the [Data Modeller](https://web.divblox.app/#/data-design) on the Divblox web environment.

### Templates folder

> Under Development

The templates folder will house all the templates needed for generation of functional data-driven UI components based on your data model.

### Generated folder

> Under Development

The generated folder will house all your data-driven generated components - available through your application


