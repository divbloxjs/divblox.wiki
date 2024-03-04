Divblox facilitates the creation of data models that visually represent the data structure of a project. These data models typically serve as the starting point for most data-driven software projects. The Divblox CLI enables the developer to interact with these data models in their local development environment.

Data models are created and managed by using the <a href="https://web.divblox.app" target="_blank">Divblox web environment</a>, divblox.app. See a quick getting started guide for divblox.app [here](Divblox web environment).

To access data model functionality through the Divblox CLI, run the following: `npx divblox --datamodel` or `npx divblox -dm`.

`npx divblox -dm pull` retrieves a project's data model from the Divblox web environment.

`npx divblox -dm push` updates  a project's data model in the Divblox web environment.

Both commands take an optional parameter that specifies an alternative data model to pull/push if needed. 

`npx divblox -dm pull [data_model_guid]`

This guid can be retrieved from the web-based Divblox Data Modeller.

Pulling a data model converts it from its visual form in the Divblox web environment into a JSON schema definition. This definition is stored in your local project and then used by Divblox CLI.

Below is an example of a Divblox visual data model:

![image](https://github.com/divbloxjs/divblox/assets/60684710/9c6b6e8e-9fbc-4fbe-b904-f72a15efe82c)

Below is a snippet of the above data model converted into a JSON schema definition:

```json
{
  "team": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "teamName": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": false,
        "lengthOrValues": 250
      },
      "description": {
        "type": "TEXT",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "colourHexCode": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      }
    },
    "relationships": {
      "organisation": ["organisationId"]
    },
    "dataModellerCoordinates": {
      "x": 3032.8511203964263,
      "y": 1275.1804186132329
    }
  },
  .
  .
  .
  "organisation": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "imageUrl": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      },
      "description": {
        "type": "TEXT",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "organisationName": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      }
    },
    "relationships": {},
    "dataModellerCoordinates": {
      "x": 3042.428891114424,
      "y": 1655.2380719641094
    }
  }
}
```


### Data Model Supported Configurations

Below is a table of all the supported configurations for entity attributes:

|  Type   |  LengthOrValues example   | Nullable   | IsUnique    |
| --- | --- | --- | --- |
|   CHAR  |   1  |   [true/false]  |   [true/false]  |
|   VARCHAR  |  250   |   [true/false]  |   [true/false]  |
|   TEXT  |  N/A   |   [true/false]  |   [true/false]  |
|   MEDIUMTEXT  |  N/A   |   [true/false]  |   [true/false]  |
|   LONGTEXT  |   N/A  |   [true/false]  |   [true/false]  |
|   ENUM  | "'IsActive', 'Suspended'"    |   [true/false]  |   [true/false]  |
|   SET  |   N/A  |   [true/false]  |   [true/false]  |
|   TINYINT  |  N/A   |   [true/false]  |   [true/false]  |
|   MEDIUMINT  |   N/A  |   [true/false]  |   [true/false]  |
|   DECIMAL  |   "10,0"  |   [true/false]  |   [true/false]  |
|   FLOAT  |   N/A  |   [true/false]  |   [true/false]  |
|   INT  |   N/A  |   [true/false]  |   [true/false]  |
|   SMALLINT  |  N/A   |   [true/false]  |   [true/false]  |
|   BIGINT  |   N/A  |   [true/false]  |   [true/false]  |
|   DOUBLE  |   N/A  |   [true/false]  |   [true/false]  |
|   DATE  |   N/A  |   [true/false]  |   [true/false]  |
|   DATETIME  | N/A    |   [true/false]  |   [true/false]  |
|   TIMESTAMP  |   N/A  |   [true/false]  |   [true/false]  |
|   YEAR  |  N/A   |   [true/false]  |   [true/false]  |
|   TIME  |  N/A   |   [true/false]  |   [true/false]  |
|   JSON  |   N/A  |   [true/false]  |   [true/false]  |


### Relationships

The Divblox Data Modeller allows you to manage relationships between entities:

![image](https://github.com/divbloxjs/divblox/assets/60684710/4a0a8756-cd34-43a7-9716-6a9ddadb9e36)

This translates to the following section of the JSON schema:

```js
"assignedTeam": {
    "relationships": {
        "team": ["teamId"],
        "assignedProjectRole": ["assignedProjectRoleId"]
    }
},
```

### Indexes

The Divblox Data Modeller allows you to manage indexes on entities:

![image](https://github.com/divbloxjs/divblox/assets/60684710/ac84a253-ae63-4d5d-95af-c91e24c9ac61)

Available index options are shown below:

```js
    const expectedIndexDefinition = {
        attribute: "The name of the attribute (The column name in the database) on which to add the index",
        indexName: "The unique name of the index",
        indexChoice: '"index"|"unique"|"spatial"|"fulltext"',
        type: '"BTREE"|"HASH"',
    };
```

