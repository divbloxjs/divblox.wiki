To get started, A [nodeJS](https://nodejs.org/) project with a valid `package.json` file is required.

> [!NOTE] 
> Your project needs to be using ESM imports. Check that your package.json includes the property `"type": "module"`

**Installation**: `$ npm install divblox --save-dev`

**Usage**: `$ npx divblox --help`

## Divblox Init

`npx divblox -i` or `npx divblox --init`

Initializes your project with the default Divblox folders and files.

## Divblox Sync

`npx divblox -s` or `npx divblox --sync`

Synchronizes the provided data model with a configured database. [[Read More.|Divblox Sync]]

## Divblox Data Model

`npx divblox -dm` or `npx divblox --datamodel`

Enables the developer to interact with Divblox data models in their local development environment.

## Divblox Version

`npx divblox -v` or `npx divblox --version`

Returns the currently installed version of the Divblox CLI

## Divblox Help

`npx divblox -h` or `npx divblox --help`

Returns a brief overview of the commands and flags available.

