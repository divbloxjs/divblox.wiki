**Usage**: `npx divblox -s` or `npx divblox --sync`

Synchronizes the provided data model with a given database server.

If a valid dxApiKey is provided - will retrieve the project's core data model and synchronize that.
- Can provide a `accept-all` flag to accept all user prompts.
- Can provide a `skip-pull` flag to NOT pull latest data model from divblox.app (even if dxApiKey exists)

Divblox uses the `mysql2` nodeJS adapter to synchronise an underlying MYSQL database. Currently - ONLY MYSQL databases are supported.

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
  "ticket": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "guid": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": false,
        "lengthOrValues": 250
      },
      "tagIds": {
        "type": "JSON",
        "default": null,
        "allowNull": false,
        "lengthOrValues": null
      },
      "ticketName": {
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
      "dueDateTime": {
        "type": "datetime",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "actualEffort": {
        "type": "DOUBLE",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "startDateTime": {
        "type": "datetime",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "estimatedEffort": {
        "type": "DOUBLE",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      }
    },
    "relationships": {
      "project": ["projectId"]
    },
    "dataModellerCoordinates": {
      "x": 1453.0694564574703,
      "y": 1664.767646014293
    }
  },
  "project": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "description": {
        "type": "TEXT",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "projectGuid": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      },
      "projectName": {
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
      "x": 2073.8373170779487,
      "y": 1749.2898143016198
    }
  },
  "ticketTag": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "tagName": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": false,
        "lengthOrValues": 250
      },
      "colourHexCode": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      }
    },
    "relationships": {
      "project": ["projectId"]
    },
    "dataModellerCoordinates": {
      "x": 2067.0336197817755,
      "y": 2216.058942618222
    }
  },
  "projectRole": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "roleName": {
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
      "permissions": {
        "type": "JSON",
        "default": null,
        "allowNull": false,
        "lengthOrValues": null
      }
    },
    "relationships": {
      "project": ["projectId"]
    },
    "dataModellerCoordinates": {
      "x": 2076.742569109224,
      "y": 1366.7245976721983
    }
  },
  "userAccount": {
    "module": "main",
    "indexes": [
      {
        "type": "BTREE",
        "attribute": "loginName",
        "indexName": "userAccount_loginName",
        "indexChoice": "unique"
      }
    ],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "password": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      },
      "loginName": {
        "type": "VARCHAR",
        "default": "",
        "allowNull": false,
        "lengthOrValues": 250
      },
      "emailAddress": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      },
      "isAccessBlocked": {
        "type": "BOOLEAN",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "isEmailVerified": {
        "type": "BOOLEAN",
        "default": 0,
        "allowNull": true,
        "lengthOrValues": null
      },
      "profilePictureUrl": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      }
    },
    "relationships": {},
    "dataModellerCoordinates": {
      "x": 3415.3934022048597,
      "y": 0
    }
  },
  "assignedTeam": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "note": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      }
    },
    "relationships": {
      "team": ["teamId"],
      "assignedProjectRole": ["assignedProjectRoleId"]
    },
    "dataModellerCoordinates": {
      "x": 2625.8130862226553,
      "y": 1175.2789321928424
    }
  },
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
  },
  "assignedTicket": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "note": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": true,
        "lengthOrValues": 250
      }
    },
    "relationships": {
      "ticket": ["ticketId"],
      "assignedProjectRole": ["assignedProjectRoleId"]
    },
    "dataModellerCoordinates": {
      "x": 1458.6344625181675,
      "y": 1248.1433391972305
    }
  },
  "ticketAttachment": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "fileType": {
        "type": "ENUM",
        "default": null,
        "allowNull": false,
        "lengthOrValues": "'file','image'"
      },
      "baseFileUrl": {
        "type": "TEXT",
        "default": null,
        "allowNull": true,
        "lengthOrValues": null
      },
      "savedFileName": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": false,
        "lengthOrValues": 250
      },
      "displayFileName": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": false,
        "lengthOrValues": 250
      }
    },
    "relationships": {
      "ticket": ["ticketId"]
    },
    "dataModellerCoordinates": {
      "x": 1449.1278250035684,
      "y": 2215.540935928944
    }
  },
  "assignedProjectRole": {
    "module": "main",
    "indexes": [],
    "options": {
      "isAuditEnabled": true,
      "enforceLockingConstraints": true
    },
    "attributes": {
      "status": {
        "type": "ENUM",
        "default": null,
        "allowNull": false,
        "lengthOrValues": "'Pending','Active','Suspended'"
      },
      "isActive": {
        "type": "BOOLEAN",
        "default": 0,
        "allowNull": false,
        "lengthOrValues": null
      },
      "userAccountReference": {
        "type": "VARCHAR",
        "default": null,
        "allowNull": false,
        "lengthOrValues": 250
      }
    },
    "relationships": {
      "projectRole": ["projectRoleId"],
      "userAccount": ["userAccountId"]
    },
    "dataModellerCoordinates": {
      "x": 2046.0332587579408,
      "y": 868.4545179790264
    }
  }
}

```

And finally synchronises the database
