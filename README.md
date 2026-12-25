# DotNetHelloWorld

A tiny ASP.NET Core app that returns a Hello World message at `/`.

## Run locally

Requires the .NET 10 SDK.

```bash
dotnet restore
dotnet run --urls http://localhost:8081
```

Open:

http://localhost:8081

Expected response:

Hello World from .NET!

## Run inside a Docker container

To make the app reachable through a published container port, bind to all interfaces:

```bash
dotnet run --urls http://0.0.0.0:8081
```

If using Docker, publish the port with `-p 8081:8081`.
