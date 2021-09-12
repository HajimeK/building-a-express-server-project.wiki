Welcome to the nd-0067-c1-building-a-server-project-starter wiki!

## Typescript

### Init project for TypeScript

To Complete This Exercise:

Note: some of these steps have already been completed for you if you are doing the exercise in the classroom workspace.

Move index.js to src/index.ts

```
mv ./index.js ./src/index.tx
```

Initialize npm and add your details

```
npm init -y
```

Add typescript, ts-node and @types/node definitions to dev dependencies.

```
npm i @types/node
npm i --save-dev typescript
npm i --save-dev ts-node 
npm i --save-dev @types/node
```

Add the default TypeScript configuration file.

```
npx tsc --init
```

Add a build script to your package.json file

```
    "build": "npx tsc"
```

Check the configuration file tsconfig.json and apply the following settings:

```
"target": "es5",
"lib": ["ES6"],
"outDir": "./build",
"strict": true,
"noImplicitAny": true
```

and exclude checking of node modules by adding an "exclude" parameter after the "compilerOptions"

```
"exclude": ["node_modules", "./dist", "build", "spec"]
```

Run the build script

```
npm run build
```

Run the completed index file

```
node build/.
```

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
For monolithic architecture, move to a src/dist to keep working files separate from complied JavaScript.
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

### Expert Approach to Testing

- Start with the simplest tests to identify any major failures early on
- Add tests for more complex situation and edge cases
- Test for graceful error handling
- Add more tests as needed

### Test Design

#### Test Design Best Practices

- Test file structure and file names should match the app.
- Describe and name the tests to be easy to read and maintain.
- Design app features with pseudo code to inform tests.
-- Pseudo code provides an overview of the application complexity and finds the easiest pieces of the test to write, build, refactor, and reiterate.

#### DRY (Don't Repeat Yourself)

    Write short tests that allow you to pinpoint why the test is failing.
        Try writing short, uncomplicated tests by first starting with an object with data that should pass and test each value in the object.
        Try this again with an object with data that should fail unless the appropriate error is passed to ensure error handling is a standard, not an afterthought.

#### Tests should be reliable

    Tests should only fail when there are bugs in the tested code.
    Avoid conflicts with other tests.
    Call the correct objects for each test. The wrong objects may have the wrong input and create an error.
    Import the correct file for the test to avoid errors.

### Setting up Jasmine

Install Jasmine:

To install Jasmine run:

```
npm i jasmine 
```

Add a reporter for outputting Jasmine results to the terminal:

```
npm i jasmine-spec-reporter
```
   
Add type definitions for Jasmine with :

```
npm i --save-dev @types/jasmine
```

For express, user supertest additionally.

```
npm i -D supertest
npm i -D @types/supertest
```

Add Testing Scripts:
Find the scripts object in the package.json and add the following to run jasmine:

```
"jasmine": "jasmine --config=spec/jasmine.json"
```

#### Test script

Define unit test as below.
```
describe(“suite description”, () => {
    it(“describes the spec”, () => {
        const myVar = true;
        expect(myVar).toBe(true);
    });
}); 
```

Comparisons

Can compare strings, numbers, objects, or arrays
```
.toEqual(expected value)checks if the tested object is the same object
```
Test Types
Truthiness
```
    .toBeTruthy()passes when
        The expectation has any non-zero value
        The expectation evaluates to true
    .toBeFalsy()passes when the value is:
        0
        '' (an empty string)
        undefined
        null
        NaN
    If you just need the Boolean value of false, use .toEqual()
```

Numerical Matchers
```
    .toBeCloseTo(expected value, precision)
        Passes if a value is within a specified precision of the expected value
        Precision is optional and is represented the number of decimal points to check (defaults to 2)
    .toBeGreaterThan(expected value)
    .toBeLessThan(expected value)
    .toBeGreaterThanOrEqual(expected value)
    .toBeLessThanOrEqual(expected value)
```

Negating Other Matchers
```
    In JavaScript, use the ! to negate
    In TypeScript, use not
    In Jasmine, use .not
```

Exceptions
```
    .toThrow(expected value)
    .toThrowError(expected value, expected message) (expected value and expected message are optional)
```

Other Matchers
```
    .toContain(expected value)
    .toMatch(expected value)
    .toBeDefined()
    .toBeUndefined()
    .toBeNull()
    .toBeNan()
    Custom matchers https://jasmine.github.io/tutorials/custom_matcher
```


```
describe(“suite description”, () => {
    it(“describes the spec”, () => {
        const myVar = true;
        expect(myVar).toBe(true);
    });
}); 
```

#### Testing with asynchronous code

Testing Asynchronous Code

The key to testing async code is letting Jasmine know when it’s ready to be tested.

##### Using async/await syntax makes testing easier

        Jasmine syntax mimics JavaScript syntax
        Add async before the asynchronous function call
        Add await before the return
        Testing occurs after the return

#####    Using promise syntax with Jasmine

        Promise values are included in the return statement
        Test is run in the .then() statement that is chained to the return value

#####    Testing promise resolution and rejection with ES6 Promise Matchers Library

        .toBeResolved() tests if a promise is resolved and will return true if the promise is resolved
        .toBeRejected() tests if a promise is rejected and will return true if the promise is rejected
        .toBeRejectedWith(expected value) tests if the expected error is returned

#### End Point Testing

Adding a Framework for Endpoint Testing

Endpoint testing is not native to Jasmine and requires a third-party framework, like Supertest to test the status of responses from servers.
Setting Up Endpoint Testing

Install Supertest as a dependency.

```
$ npm i supertest
```

Add type definition to allow the code to compile without TypeScript errors.

```
$ npm i --save-dev @types/supertest. 
```

Import SuperTest in the spec file.

```
import supertest from 'supertest';
import app from '../index';

const request = supertest(app);
describe('Test endpoint responses', () => {
    it('gets the api endpoint', async (done) => {
        const response = await request.get('/api');
        expect(response.status).toBe(200);
        done();
    }
)});
```

Create and Run Tests

### Express server development with TypeScript

```
npm init
```

After setting up tests and others as stated above, run below.

```
npm i express
npm i --save-dev @types/express
npm i --save-dev nodemon
```

#### middleware for express

morgan for logging
helmet for secure headers.

```
npm install --save morgan
npm install --save @types/morgan
npm install --save helmet
npm install --save @types/helmet
npm install --save cors
npm install --save @types/cors
npm install --save express-rate-limit
npm install --save @types/express-rate-limit
```