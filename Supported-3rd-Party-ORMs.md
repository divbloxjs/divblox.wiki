The core Divblox functionality focuses only on aligning a provided data model with an underlying database. However, database interaction is provided for by 3rd party ORMs.

When a 3rd party ORM is defined in the [[Divblox configuration|Divblox Configuration]], Divblox will automatically configure the provided ORM to be available in the project. 

Divblox currently supports the following ORMs: 
- [[Prisma|prisma.io]] (Default)

Below is an example of how a project's root folder looks when using Prisma:

![image](https://github.com/divbloxjs/divblox/assets/60684710/35255841-c31c-4232-a14b-72c18606fc99)

The [[Divblox sync function|Divblox Sync]] automatically runs all the necessary Prisma setup, resulting in a `schema.prisma` file containing all the available models. 

If using VS Code, Prisma provides a first-party plugin that handles auto-completion, formatting and types which is available [here](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma).
