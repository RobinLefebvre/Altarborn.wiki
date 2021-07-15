Want to help in the development of Altarborn ? Here's how to do it !

## Hosting and installation

- **Local environment**

In order to contribute to this project, you will need the ability to reproduce a local environment with this repo in it.

For this, we recommend that you rely on a Windows 10 machine, although any operating system with GUI should do the trick.
Although the only "real" dependencies are git (which we assume you're familiar with from your reading of this page), [node](https://nodejs.org/en/download/) and [MongoDB community server](https://www.mongodb.com/download-center/community) (none of which require GUI), we strongly recommend to develop using software like [PostMan](https://www.postman.com/product/api-client/) and [Mongo Compass](https://www.mongodb.com/products/compass). This is why we would recommend Windows 10 or any product compatible with the recommended software.

For testing purposes, we recommend having a recent browser installed on your machine. Certain [Client](https://github.com/RobinLefebvre/Altarborn/tree/main/Clients) or [DevKit](https://github.com/RobinLefebvre/Altarborn/tree/main/Clients) applications may have additional requirements, which should be documented in their relevant folders.

- **Hosting environment**

For actual hosting of your clone (which we encourage), please be mindful of the requirements specific to the API as well as for each of the [Client](https://github.com/RobinLefebvre/Altarborn/tree/main/Clients) and [DevKit](https://github.com/RobinLefebvre/Altarborn/tree/main/Clients) applications which you may want to host. We will describe here (when applicable) the solutions we opted for when hosting the Staging and Production environments of the game. 

Forwarding the local ports of the environment you have defined locally is an option, although not one which is supported currently.

##### - API hosting -
1. We recommend for hosting the API that you rely on a simple Linux server, operating under either of the systems compatible with Node.js and MongoDB.

2. You should then proceed with installing git, [node](https://nodejs.org/en/download/) and [MongoDB community server](https://www.mongodb.com/download-center/community) on the machine. 

3. Once this is done, ensure that MongoDB is running. The API is designed to do database initialization at startup, so there is no setup.

4. Clone this repository in a folder belonging to whichever user will own the API processes on the machine.

5. Head to the API folder and run the remaining [API installation steps](https://github.com/RobinLefebvre/Altarborn/tree/main/API%20v0.01).
