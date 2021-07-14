This document describes the routes specific to the Souls collections on the API.

The base path for these routes is `/souls/`. 


***

| Route  | Type |  Request | Response | Description |
| ---- | ---- | ---- | ------- | ---- |
| `/souls/create`  | POST | name : String <br/> pass : String  | {Object} <br/>Created Soul | Creates a new Soul on the API |
| `/souls/delete`  | POST | null | null | Deletes a given Soul on the API |
| `/souls/login`  | POST | name : String <br/> pass : String  | {Object} <br/>Cookie & Soul data | Sets the API session to the given Soul |
| `/souls/logout`  | POST | null | null | Destroys the API session |
| `/souls/get`  | GET | name : String | {Object}<br/> Queried Soul | Returns the Soul's data where `name` is found |
| `/souls/all`  | GET | null | {Array} <br/> List of Souls | Returns the list of all available Souls on DB |
| `/souls/updateRelationship`  | POST | action: String <br/> name: String | {Object} <br/>Updated Soul | Lets logged-in Soul update their relationship with the passed `name`. <br/> `action` can be "ally", "removeAlly", "block", "removeBlock", "hostile", "removeHostile" | 