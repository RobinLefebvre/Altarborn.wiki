This document describes the routes specific to the Souls collections on the API.

The base path for these routes is `/souls/`. 


***

| Route  | Request Type |  Expected Input (param/body) | Expected Output | 
| ------------- | ------------- |----|----|
| `/souls/create`  | POST | body : { name : String, pass : String } | {Object} created Soul | 
| `/souls/delete`  | POST | null | null |
| `/souls/login`  | POST | body : { name : String, pass : String } | {Object} Cookie & Soul data |
| `/souls/logout`  | POST | null | null |
| `/souls/get`  | GET | param : name : String | {Object} Queried Soul |
| `/souls/all`  | GET | null | {Array} List of Souls |
| `/souls/updateRelationship`  | POST | body : { action: String, name: String } | {Object} Updated Soul |
