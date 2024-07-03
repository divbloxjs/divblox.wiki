# Introduction

The Divblox CLI provides a robust templating system to allow you to generate fully functional CRUD (Create/Read/Update/Delete) components. It also handles generation of the relevant routes needed to access this CRUD functionality.

Code generation is done by running the following command: `npx divblox -g entityName` (Replace entityName with the specific entity name you are generating for).

After initiating Divblox in your project (or alternatively, if you start with [dx-sveltekit-starter](https://github.com/divbloxjs/dx-sveltekit-starter)), you will have a folder of templates which are used to generate your data model CRUD.

You can read more about how to modify these templates to suite your needs [[here|Template based Code Generation]].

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

This property refers to the file `datamodel-ui.config.js`. This is basically the 'frontend' version of your `datamodel.json` schema and is used to define how attributes are rendered. Read more about [[Divblox data models |Divblox Data Models]].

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

# Usage

More information about how to use component generation can be found [[here|https://github.com/divbloxjs/divblox/wiki/Component-Generation-%E2%80%90-Usage]]









