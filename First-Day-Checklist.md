# First Day Checklist

> Read the [Wiki Home](Home.md) for more details.

Related pages: [Build, Run, and Test Commands](Build-Run-Test-Commands.md), [How A Request Works](How-A-Request-Works.md)

Use this page as a practical setup guide.

## Step 1: Learn The Map

Read these pages in order:

1. [How-A-Request-Works.md](How-A-Request-Works.md)
2. [Why-We-Use-A-Wrapper.md](Why-We-Use-A-Wrapper.md)
3. [How-The-Database-Step-Works.md](How-The-Database-Step-Works.md)
4. [Architecture-Diagrams.md](Architecture-Diagrams.md)
5. [Repository-Layout.md](Repository-Layout.md)
6. [Build-Run-Test-Commands.md](Build-Run-Test-Commands.md)

## Step 2: Follow One Request In Code

Open these folders/files in this exact order:

1. src/c-sharp/asp.net/Controllers
2. src/c-sharp/asp.net/Services
3. src/c-sharp/asp.net/Pipeline
4. src/c-sharp/asp.net/NativeInterop
5. src/native/wrapper
6. src/native/core
7. src/native/dal

Goal: see how one /banana request moves through the app.

## Step 3: Run The Project

1. Build native.
2. Run unit tests.
3. Run integration tests.
4. Start the API.
5. Open Swagger.
6. Call /banana with sample values.

## Step 4: If Something Fails

- Native load issue: check BANANA_NATIVE_PATH.
- DB issue in native path: check BANANA_PG_CONNECTION.
- Wrong output: inspect pipeline step order.
- 500 response: check middleware mapping and logs.

## Step 5: First Safe Change For New Contributors

1. Add a small test-only improvement.
2. Run all tests.
3. Update wiki wording if behavior changed.

## Simple Mental Model

- Controller receives input.
- Service starts pipeline.
- Steps run in order.
- Wrapper calls native code.
- Core computes values.
- DAL handles native DB work.
