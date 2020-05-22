## Libraries 

We use three main libraries in this project, Apollo server, TypeGraphQL, and TypeORM.

### Apollo server

Apollo server is a GraphQL server. 
It handles receiving all the graphql requests and transmissions. 
It helps us expose the queries and mutations to the frontend.

### TypeGraphQL

TypeGraphQL is a library that makes it a lot easier to write GraphQL API's. 
They are written as objects with decorators and helps make the process of working with GraphQL enjoyable. 
It also makes us work faster by being very simple to use.

### TypeORM

TypeORM is our ORM of choice. 
It maps up the database and creates it. 
It supports TypeScript so we get typechecking all the way.


## Folder and file structure

The backend is divided into entities, modules and the root folder.

### Entities

In this folder, all database entities from TypeORM are placed. 
This folder only includes entities and is used to map objects to the database.

### Modules

This folder holds all things related to TypeGraphQL. 
It contains all the graphql objecttypes that are used in the project, the same ones as the entities.
It also contains all the resolvers for all the fields, queries and mutations that are possible.
The folders are structured so that they contain all the queries, mutations and field resolvers that act on that object type, for example, all queries on tournaments are in the tournament folder.

### Root folder

The root folder contains all the files that are not TypeGraphQL or TypeORM specific.
For example, the code to generate a tournament from a list of teams is in this folder.
Another example is the code for finalizing a match, which could be used in several mutations, is placed here.