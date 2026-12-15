Every push and pull request to `main` runs the **Java Build** workflow in [`.github/workflows/build.yml`](https://github.com/hossain8078/Programming_Concept_Java/blob/main/.github/workflows/build.yml). CI means continuous integration: GitHub builds the code on a clean computer, so I know it works outside my own laptop.

[![Java Build](https://github.com/hossain8078/Programming_Concept_Java/actions/workflows/build.yml/badge.svg)](https://github.com/hossain8078/Programming_Concept_Java/actions/workflows/build.yml)

```mermaid
flowchart LR
    A["Push or<br/>pull request"] --> B["Get the code"] --> C["Set up<br/>Java 17"] --> D["Compile all<br/>18 projects"] --> E["Run the<br/>in-class examples"] --> F["Lab 4<br/>save and load"] --> G["Lab 6<br/>sort order"] --> H["Final project<br/>server accepts<br/>a client"]
```

## What each step checks

| Step | What it does | Fails when |
| --- | --- | --- |
| Compile every project | Finds each `src` folder and compiles it on its own with `javac --release 17` | There is a compile error. It still compiles the rest, so I see all the errors at once. |
| Run the in-class examples | Runs Derivation and Composition | The expected text is not printed |
| Check Lab 4 | Creates a small data file, deposits 100 and saves | The new balance or date in the file is wrong |
| Check Lab 6 | Displays all accounts | The ten account numbers are not in order |
| Check the server | Starts the final project server and connects to port 3202 | The server does not accept the client |

## Good to know

- **Why each project is compiled alone:** many labs use the same class names, so they can not be compiled together.
- **The drafts:** the two final project drafts were saved without `Client.java`, so the build gives them the file from the version they match.
- **No database:** GitHub does not have my SQL Server, so the SQL in Lab 7 and the final project is compiled but not run.

## Reading the result

Open the [Actions tab](https://github.com/hossain8078/Programming_Concept_Java/actions). A green check means everything passed. For a red X, open the run, then the step with the X. Compile errors also show the project name.

I can also start it by hand there: **Java Build → Run workflow**.
