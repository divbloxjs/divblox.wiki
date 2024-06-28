# Introduction

The Divblox CLI provides a robust templating system to allow you to generate fully functional CRUD (Create/Read/Update/Delete) components. It also handles generation of the relevant routes needed to access this CRUD functionality.

Code generation is done by running the following command: `npx divblox -g entityName` (Replace entityName with the specific entity name you are generating for).

After initiating Divblox in your project (or alternatively, if you start with [dx-sveltekit-starter](https://github.com/divbloxjs/dx-sveltekit-starter)), you will have a folder of templates which are used to generate your data model CRUD.

You can read more about how to modify these templates to suite your needs [[here|Template‐based Code Generation]].

# Configuration

In the file `dx.config.js`, you have an object of properties which allows you to customise the generation process (Highlighted below).

<img width="1201" alt="image" src="https://github.com/divbloxjs/divblox/assets/60684710/b4b90af7-c998-4ec9-8004-59b8d9630a2a">


### uiImplementation

Divblox provides code-generation for the following UI implementations:

- 'none' (Barebones HTML and CSS, with no UI framework)
- 'tailwindcss' (Barebones HTML but using vanilla tailwindCSS for styling)
- 'shadcn' (tailwindCSS, with shadcn being used as a UI component library on top of it)

The preferred option is `shadcn`, as it comes with a variety of the components you would need to build your project.

### dataModelUiConfigPath

This property refers to the file `datamodel-ui.config.js`. This is basically the 'frontend' version of your `datamodel.json` schema and is used to define how attributes are rendered.

It regenerates all the needed entities and attributes when `npx divblox -s` is run (Refer to [[synchronising your database|Divblox Sync]]). Once generated, you can edit the configuration to render attributes with whatever inputs you like.

Below is an example of:

```js
{entityName:
    "attributeName": {
	    "type": "text",
	    "displayName": "First name",
	    "placeholder": "Type your name here...",
	    "default": ""
    }
}
```

The possible types catered for are: 

- text (basic text input)
- textarea (textarea input for longer format text)
- checkbox (checkbox input)
- number (Numeric input)
- select (select input with dynamic data - used for relationship dropdowns)
- select-enum (select input with static data)

The `displayName` is the human-readable version of the attribute name which will be used as a label.

The `placeholder` is the placeholder for the input.

The provided 'default` value will be pre-populated into the input upon the component loading.

### componentsPath & routesPath

You also have the ability to configure the location of where generated components should be created. This is split between routes and components. You can also add an alias, for cleaner looking paths. (Note: this alias must be declared in your `svelte.config.js` file).

# Basic Usage

To generate CRUD for an entity, just run `npx divblox -g 'yourEntityName'`. Upon completion, you should see some files appear in your project. Following along with the default pathing configuration, you should see:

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

### Server

![image](https://github.com/divbloxjs/divblox/assets/60684710/9b9851a9-b9ca-4fef-9d9a-2385a446d926)

This file contains all of the logic required to perform CRUD operations on the entity:

- loading many instances of data
- loading a single instance
- creating a new instance
- updating an existing instance
- deleting an instance

When loading a single instance of the entity you also have to option to retrieve a list of related entities as well (Think populating dropdowns for relationships)

### CRUD UI components

You also have the components:

- crud (Wrapper that handles switching between list and table views)
- data-list (Mobile-friendly data list)
- data-table (Desktop data table with search, filter and sort functionality)
- form-create
- form-update

There are also partial components in the data-series folder which provide granular control over your data-series (data-series refers to both data tables and data lists). 

- data-table.config.js (Configuration file for you data table which allows you to customise which attributes in what order with what title get rendered.)
- data-table-row.svelte (Customisable row component used by the data table)
- data-table-cell.svelte (Customisable cell component allowing you to format each cell based on it's type, or any other custom logic)
- data-list-row.svelte (Customisable row component used by the data list)


# Routes

![image](https://github.com/divbloxjs/divblox/assets/60684710/e63052a4-2fcd-4b63-8586-df2298d33c63)

For each entity you generate CRUD for, you will also have two routes created.

- `/entity-name` (Overview route that renders the data list/table)
- `/entity-name/[id] (Instance specific route that handles creating/updating/deleting

### Overview route




