# Introduction

Code generation is done by running the following command: `npx divblox -g entityName` (Replace entityName with the specific entity name you are generating for).

Once executed, you should see some new files in your project. Following along with the default pathing configuration, you should see:

A folder in `src/lib/components` called `data-model`. 

![image](https://github.com/divbloxjs/divblox/assets/60684710/fa4aca25-56cf-444a-8538-7ebf489c3a0f)

This folder will contain generic helper functions and partial components, as well as a folder per entity housing that entity's CRUD components and logic.


You will also have a new folder named `your-entity-name` in the `/routes/(web)` folder. 

![image](https://github.com/divbloxjs/divblox/assets/60684710/dded1b7c-5bd0-40ce-a241-57138b45deec)

The available routes are:
- /your-entity-name (Returns a list of rows for the entity)
- /your-entity-name/[id]
    - Configured actions for creating, updating and deleting an entity instance


## Data model components

Every entity will have the following files generated as reusable components:

![image](https://github.com/divbloxjs/divblox/assets/60684710/870c0f79-7b72-4744-993b-5d60148c6962)

### Schema 

![image](https://github.com/divbloxjs/divblox/assets/60684710/548b53f5-cde4-4067-99ec-a6b0f542a159)

This file defines your [zod](https://zod.dev/) schemas for the entity instance. By default you have the same schema generated for both create and update forms. You can customise the included attributes and their validation accordingly.
