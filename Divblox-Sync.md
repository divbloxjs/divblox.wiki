**Usage**: `npx divblox -s` or `npx divblox --sync`

Synchronizes the provided data model with a given database server.

If a valid dxApiKey is provided - will retrieve the project's core data model and synchronize that.
- Can provide a `accept-all` flag to accept all user prompts.
- Can provide a `skip-pull` flag to NOT pull latest data model from divblox.app (even if dxApiKey exists)

Divblox uses the `mysql2` nodeJS adapter to synchronise an underlying MYSQL database. Currently - ONLY MYSQL databases are supported.

|  Type   |  LenghOrValues   | Nullable   | IsUnique    |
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

And finally synchronises the database
