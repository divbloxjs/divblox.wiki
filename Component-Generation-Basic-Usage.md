# Introduction

Code generation is done by running the following command: `npx divblox -g entityName` (Replace entityName with the specific entity name you are generating for).

Once executed, you should see some new files in your project. Assuming the default pathing configuration, you should see:

A folder in `src/lib/components` called `data-model` shown below. This folder will contain generic helper functions and partial components, as well as a folder for each generated entity, containing that entity's CRUD components and logic.

![image](https://github.com/divbloxjs/divblox/assets/60684710/fa4aca25-56cf-444a-8538-7ebf489c3a0f)

You will also have a new folder named `your-entity-name` in the `/routes/(web)` folder with generated routes for:
- /your-entity-name (A data table-based overview)
- /your-entity-name/[id]
    - A component for creating, updating and deleting a single entity instance

![image](https://github.com/divbloxjs/divblox/assets/60684710/dded1b7c-5bd0-40ce-a241-57138b45deec)

# Data model components

Every entity will have the following files generated as reusable components in the `/src/lib/components/data-model/entity-name` folder. An example for the entity `userSession` is shown below.

![image](https://github.com/divbloxjs/divblox/assets/60684710/870c0f79-7b72-4744-993b-5d60148c6962)

## Schema 

The `entity-name.schema.js` file (`user-session.schema.js` in this example) defines your [zod](https://zod.dev/) schemas that determine the validation parameters for the entity attributes. Zod is a popular validation library that handles form validation on both the frontend and the backend. By default, you have the same schema generated for both create and update forms. You can customise the included attributes and their validation accordingly.

![image](https://github.com/divbloxjs/divblox/assets/60684710/548b53f5-cde4-4067-99ec-a6b0f542a159)

## Server

The `entity-name.server.js` (`user-session.server.js` in this example) contains all of the backend logic required to perform CRUD operations on the entity:

- loading many instances of data
- loading a single instance
- creating a new instance
- updating an existing instance
- deleting an instance

When loading a single instance of the entity you also have to option to retrieve a list of:
-  related entities (Useful for when populating dropdowns for relationships).
-  associated entities (Useful for displaying associated data in a table for example)

The functions below handle all of this.

![image](https://github.com/divbloxjs/divblox/assets/60684710/9b9851a9-b9ca-4fef-9d9a-2385a446d926)

## CRUD UI components

Divblox generates the following UI components (for the entity `userSession` in this example):

- `user-session-crud.svelte`: Wrapper that handles switching between list and table views
- `user-session-data-list.svelte`: Mobile-friendly data list
- `user-session-data-table.svelte`: Desktop data table with search, filter and sort functionality
- `user-session-form-create.svelte`: Used to create a single instance of the entity
- `user-session-form-update.svelte`: Used to update/delete a single instance of the entity

There are also partial components in the `data-series` subfolder which provide granular control over your data-series (data-series refers to both data tables and data lists). 

- `user-session-data-table.config.js`: Configuration file for the data table, which allows you to customise the list of attributes, their order and column heading
- `user-session-data-table-row.svelte`: Customisable row component used by the data table component
- `user-session-data-table-cell.svelte`: Customisable cell component allowing you to format each cell based on its type, or any other custom logic
- `user-session-data-list-row.svelte`: Customisable row component used by the data list component

# Routes

![image](https://github.com/divbloxjs/divblox/assets/60684710/e63052a4-2fcd-4b63-8586-df2298d33c63)

For each entity you generate CRUD for, you will also have two routes created.

- `/entity-name` (Overview route that renders the data list/table)
- `/entity-name/[id] (Instance specific route that handles creating/updating/deleting

### Overview route






