


`npx divblox --datamodel push/pull` is used to retrieve or update your visual data model in divblox.app.

This is useful for prototyping your data model visually, and then easily being able to synchronise your database using the generated configuration JSON file.

It converts the visual data model created in Divblox.app:

![image](https://github.com/divbloxjs/divblox/assets/60684710/9c6b6e8e-9fbc-4fbe-b904-f72a15efe82c)

Into a JSON schema definition :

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

You can also add relationships between your tables:

![image](https://github.com/divbloxjs/divblox/assets/60684710/4a0a8756-cd34-43a7-9716-6a9ddadb9e36)

This translates to the following section of the configuration object:

```js
"assignedTeam": {
    "relationships": {
        "team": ["teamId"],
        "assignedProjectRole": ["assignedProjectRoleId"]
    }
},
```

### Indexes

You can also configure indexes on the entities:

![image](https://github.com/divbloxjs/divblox/assets/60684710/ac84a253-ae63-4d5d-95af-c91e24c9ac61)

The available index options are shown below:

```js
    const expectedIndexDefinition = {
        attribute: "The name of the attribute (The column name in the database) on which to add the index",
        indexName: "The unique name of the index",
        indexChoice: '"index"|"unique"|"spatial"|"fulltext"',
        type: '"BTREE"|"HASH"',
    };
```

