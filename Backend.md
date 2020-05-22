# Backend
The backend is divided into entities, modules and the root folder.

## Entities
In this folder, all database entities from typeorm are placed. 
This folder only includes entities and is used to map objects to the database.

## Modules
This folder holds all things related to type-graphql. 
It contains all the graphql objecttypes that are used in the project, the same ones as the entities.
It also contains all the resolvers for all the fields, queries and mutations that are possible.
The folders are structured so that they contain all the queries, mutations and fieldresolvers that act on that objecttype, for example, all queries on tournaments are in the tournament folder.

## Root folder
The root folder contains all the files that are not type-graphql or typeorm specific.
For example, the code to generate a tournament from a list of teams is in this folder.
Another example is the code for finalizing a match, which could be used in several mutations, is placed here.