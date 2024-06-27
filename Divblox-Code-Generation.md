The Divblox CLI provides you with a robust templating system to allow you to generate fully functional CRUD components, with relevant routes from your data model with a single CLI command.

## Generated Code

Upon initiating Divblox in your project (or alternatively, if you start with our dx-sveltekit-starter) You will have a folder full of templates which are used to generate your data model CRUD.

![image](https://github.com/divbloxjs/divblox/assets/60684710/fdb56187-b12a-44db-a593-aedd752f50eb)

This folder is split into templates for:
- the routes needed
- entity-specific UI and logic
- helper functions and partial UI components used in the CRUD components

In the file `dx.config.js`, you have an object of properties which allow you to customise the generation process.

![image](https://github.com/divbloxjs/divblox/assets/60684710/c94e5880-104c-45b0-8a48-11dc1db55ab7)

Divblox provides code-generation for the followingUI implementations:

- 'none' (Barebones HTML and CSS, with no UI framework)
- 'tailwindcss' (Barebones HTML but using vanilla tailwindCSS for styling)
- 'shadcn' (tailwindCSS, with shadcn being used as a UI component library on top of it)

The preferred option is shadcn, as it comes with most of the components you would need to further your project.

You also have the ability to configure the location of where generated components should be created. This is split between routes and components. You can also add an alias, for cleaner looking paths. (Note: this alias must be declared in your `svelte.config.js` file).

The `datamodel-ui.config.js` is basically the 'frontend version' of your datamodel.json schema. It regenerates all the needed entities and attributes when `npx divblox -s` is run (syncronising your database). Once generated, you can edit the configuration to render attributes with whatever inputs you like. 

Below is an example:

```js
"firstName": {
	"type": "text",
	"displayName": "First name",
	"placeholder": "firstName",
	"default": ""
},
```

The possible types catered for are: 

- text (basic text input)
- textarea (textarea input for longer format text)
- number (Numeric input)
- select (select input with dynamic data)
- select-enum (select input with static data)

The `displayName` is the human-readable version of the attribute name which will be used as a label.
The `placeholder` is the placeholder for the input
The provided 'default` value will be pre-populated into the input upon the component loading.





