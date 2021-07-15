This document aims at giving a general overview of the inner-workings of the Altarborn API. We will go through the high-level routing from its entry point to responses, describe how the data and routes are structured and look at the currently supported features for this API.

## General Purpose

The purpose of the API is to provide an entry point for requests on the Altarborn game data. This API would be the single entry point towards game data and we would define sets of calls that can be made to create, delete, read and update this data. For this reason, the scope of this API will be very broad and the amount of calls and collections should quickly become quite large.

## Routing mechanism

Once the API and database are running and connected, the role of the API will be to receive and process calls.

On the current setup, a given call goes through the following steps for processing : 
  1. Request is received.

  1. The body of the request is being parsed into JSON by `express`.

  1. We set security headers onto the response.

  1. We check for certain session values (session ID, current user)

  1. We log the request information and session values through `morgan`. This is shown in the console logs of the process which is running the API.

  1. We check for all the routes we have defined in the `/config/routes` file and run the request through those.

  1. a. Any route we have defined ourselves should either throw an error or send the response with a status 200. <br/>
b. Any error occurring in previous steps is routed down until this step where the error message is sent with a the error's status or 500.<br/>
c. Any route which was called but does not exist is routed down until this step where we send a response with 404 status.


## Overall structure 

- Souls

Souls are Altarborn's player characters. They are stored in a `souls` collection on the database and validated by a specific model schema.
