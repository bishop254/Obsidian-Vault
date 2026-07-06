We are way past the good old days where we code from scratch or even code at all (AI has changed the tide of the software engineering "war"). 

Most vibe coders will have the AI model setup everything for them without even knowing if the database synchronization has been flagged as true so when this app is connected to the production database, guess what ... all the data will be cleared(premium tears).

As an individual who wants to work smart and not hard, lets setup a NestJS project that we can be using as a starting point for all our backend needs. Even if we want to vibe our code a bit, the AI has a structure we already started out on.

In this boilerplate we have the backend setup with the main app module, config module for reading our environment variables and finally a database module that will handle the connection management to the database. To add some salt to the injury we will also ensure our postgres DB is setup on docker so that anytime we want to spin up our backend instance we can do so with less that 5 commands on our CLI.

After this now you may build upon the backend service to fine tune based on your needs

Migration - [https://medium.com/@ryanmambou/how-to-generate-and-run-a-migration-using-typeorm-in-nestjs-e0e078baf128](Migrations link)


### MAIN.TS
Lets begin on the `main.ts` file. This is the main entry point of our application.
We setup most of our third party middleware here as well as setup where the application will listen on.

```ts
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.enableCors({
    origin: ['http://localhost:3000', 'http://127.0.0.1:3000'],
    methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
    allowedHeaders: ['Content-Type', 'Accept', 'Authorization'],
  });

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  await app.listen(process.env.PORT ?? 3336);
}

bootstrap();
```

We need to know what we mean by bootstrapping our application. 

*In software, **bootstrap** usually means **the process of bringing a system up from nothing into a running state**.*

1. We initialize the whole application from the AppModule (picks it as the starting point)
2. We enable CORS that will allow us to fine tune which origins should hit our backend and what methods and headers can they add to the request they are sending.
3. We setup global pipes for validation since most of our requests that have a request body will require a data transfer object (DTO) that will be used to check if the payload passed to the controller is valid.
4. We specify a port that our backend service will be listening to.


### APP.MODULE.TS
This is the main module file that is loaded/bootstrapped. Here we mostly provide global configurations that will apply to the whole application considering we will add more modules to the backend system.

On this file we will talk about two standards.
1. Standardized response format
2. Standardized error format

