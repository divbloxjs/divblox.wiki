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

## Data model components

Every entity will have the following files generated as reusable components in the `/src/lib/components/data-model/entity-name` folder. An example for the entity `userSession` is shown below.

![image](https://github.com/divbloxjs/divblox/assets/60684710/870c0f79-7b72-4744-993b-5d60148c6962)

### Schema 

The `entity-name.schema.js` file (`user-session.schema.js` in this example) defines your [zod](https://zod.dev/) schemas that determine the validation parameters for the entity attributes. Zod is a popular validation library that handles form validation on both the frontend and the backend. By default, you have the same schema generated for both create and update forms. You can customise the included attributes and their validation accordingly.

![image](https://github.com/divbloxjs/divblox/assets/60684710/548b53f5-cde4-4067-99ec-a6b0f542a159)

