Welcome to the nd-0067-c1-building-a-server-project-starter wiki!

## Typescript

### Best practices

Use strong checks to prevent developer errors

    One way to do this is to use noImplicitAny in tsconfig.json to prevent errors created by Typescript assuming Any type.
    Turn on all strict checking by setting strict to true in your tsconfiig.json settings.

Pay attention to when to use Implicit vs Explicit typing

const

    Typing: Implicit
    Value is immutable so type can't be changed

let

    Typing: Explicit
    Value and type can be changed

Function with controlled inputs

    Typing: Implicit
    Output is controlled and code is simpler

Single-line arrow function

    Typing: Implicit
    Simpler code

Longer function

    Typing: Explicit
    Easier to read

Use the Latest EcmaScript Features

TypeScript is great at staying up to date with what's available in EcmaScript, just make sure to check which version of TypeScript is in use for your project.


### Migration Strategies

    Look at the project structure
    Decide whether to migrate all at once or file-by-file.
    Add Typescript to each service if project uses microservice architecture.
    For monolithic architecture, move to a src/dist to keep working files separate from complied Javascript.
        Check if this affects any of the other paths within the project, as they might not be automatically updated (although most IDEs do).
        If it doesn't automatically update, you can use a path module.
    To exclude folders you don't want to be migrated, utilize the configuration file.

Third-party Module Type Definitions

    To find the definitions, search through dependencies and dev-dependencies going through each dependency and adding definitions for each. If a dependency doesn't have definitions, you can create your own.

Typescript Migration Strategies

Typescript Migration Strategies

By setting allowJS to true in the config file, you. can follow the following approaches:

    Work for nested files to main files
        Use file extension to track which files are migrated
        Fewer errors in the console and IDE
    Work from main files to nested:
        Main parts migrated first
        More errors in console and IDE
    Update all files to .ts
        Code will compile, but run with errors.



## Unit testing

Expert Approach to Testing

    Start with the simplest tests to identify any major failures early on
    Add tests for more complex situation and edge cases
    Test for graceful error handling
    Add more tests as needed

