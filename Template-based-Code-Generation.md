# Introduction

Divblox uses predefined templates to generate all of your components, from entity-based CRUD components, to the routes that are needed to access them.

Several templates are available to the developer and can be modified to meet the developer's requirements.

These templates are located in the `divblox/templates` folder of your project as shown below.

![image](https://github.com/divbloxjs/divblox/assets/60684710/fdb56187-b12a-44db-a593-aedd752f50eb)

This folder is made up of templates for:
- the routes that are needed
- entity-specific UI and logic
- helper functions and partial UI components that are used in the CRUD components

# Token-based Generation

Components are generated from the templates specified above, by replacing certain tokens with the relevant entity information.

The tokens used are listed below:

- `__entityName__` : The entity name in camelCase
- `__entityNamePascalCase__` : The entity name in PascalCase
- `__entityNameKebabCase__` : The entity name in kebab-case
- `__entityNameSqlCase__` : Either 'snake_case', 'camelCase' or 'PascalCase' based on your dx configuration
- `__dataModelComponentsPathAlias__` : The aliased path for data model components configured in dx.config.js
- `__uiComponentsPathAlias__` : The aliased path for UI components configured in dx.config.js

### Related and Associated entities

<img width="583" alt="image" src="https://github.com/divbloxjs/divblox/assets/60684710/25e3ad36-3e08-4fe9-9d1f-ddaad2000492">

In the image above, the entity `userSession` **has a relationship** to the entity `userAccount`. The entity `userAccount` **is associated with** the entity `userSession`. 

To deal with associated data, the following tokens are provided:

- `__associatedEntitiesAssignment__`
- `__getAssociatedEntityArrayFunctionDeclarations__`

To deal with related data, the following tokens are provided:

- `__relationshipsOptionsAssignment__`
- `__getRelatedEntityOptionsFunctionDeclarations__`

