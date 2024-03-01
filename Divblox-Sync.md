**Usage**: `npx divblox -s` or `npx divblox --sync`

Synchronizes the provided data model with a given database server.

If a valid dxApiKey is provided - will retrieve the project's core data model and synchronize that.
- Can provide a `accept-all` flag to accept all user prompts.
- Can provide a `skip-pull` flag to NOT pull latest data model from divblox.app (even if dxApiKey exists)

Divblox uses the `mysql2` nodeJS adapter to synchronise an underlying MYSQL database. Currently - ONLY MYSQL databases are supported.

|  Supp   |  LenghOrValues   | Nullable   | IsUnique    |
| --- | --- | --- | --- |
|   CHAR  |   1  |   [true/false]  |   [true/false]  |
|   VARCHAR  |  250   |   [true/false]  |   [true/false]  |
|   TEXT  |     |   [true/false]  |   [true/false]  |
|   MEDIUMTEXT  |     |   [true/false]  |   [true/false]  |
|   LONGTEXT  |     |   [true/false]  |   [true/false]  |
|   ENUM  | "'IsActive', 'Suspended'"    |   [true/false]  |   [true/false]  |
|   SET  |     |   [true/false]  |   [true/false]  |
|   TINYINT  |     |   [true/false]  |   [true/false]  |
|   MEDIUMINT  |     |   [true/false]  |   [true/false]  |
|   DECIMAL  |   "10,0"  |   [true/false]  |   [true/false]  |
|   FLOAT  |     |   [true/false]  |   [true/false]  |
|   INT  |     |   [true/false]  |   [true/false]  |
|   SMALLINT  |     |   [true/false]  |   [true/false]  |
|   BIGINT  |     |   [true/false]  |   [true/false]  |
|   DOUBLE  |     |   [true/false]  |   [true/false]  |
|   DATE  |     |   [true/false]  |   [true/false]  |
|   DATETIME  |     |   [true/false]  |   [true/false]  |
|   TIMESTAMP  |     |   [true/false]  |   [true/false]  |
|   YEAR  |     |   [true/false]  |   [true/false]  |
|   TIME  |     |   [true/false]  |   [true/false]  |
|   JSON  |     |   [true/false]  |   [true/false]  |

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
