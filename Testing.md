<a id="#"> </a>

## Unit Testing
Unit testing is a core part of the PASS development cycle. If you're not familiar with unit testing, or you want to know more about how unit testing is used in PASS, you're in the right place.

PASS requires tests to be included with every non-trivial PR, and we aim for 95% code coverage.

### Getting Started
 If you've never done unit testing or test-driven development before, we highly recommend dipping your toes in. Unit testing can seem strange at first, but learning how to unit test will make you a better developer, and will make your code more stable. There are tons of resources online that can help you get started. A good one is [this video by Fireship](https://www.youtube.com/watch?v=Jv2uxzhPFl4).

**NOTE**: A unit test checks a unit of _behavior_, not a unit of code. You want to focus on _what_ your program does, regardless of how it does it.

PASS uses two main libraries for unit testing:
- [Vitest](https://vitest.dev/) is our testing harness
- [React Testing Library](https://testing-library.com/) is used to make testing React component behavior easier

### Vitest
Vitest is a newer testing framework in the javascript ecosystem. It uses ES modules natively, making it very easy to configure out of the box.

You can find Vitest's [Getting Started Guide here.](https://vitest.dev/guide/)

Vitest is also backwards compatible with [Jest](https://jestjs.io/), currently the most popular Javascript testing library. If you're wondering how to do something in vitest, and you're having trouble finding advice online, chances are you can look up the same question for Jest and get the right answer.

### React Testing Library
[React Testing Library](https://testing-library.com/docs/) is our main utility library for dealing with UI behavior and the DOM. It believes that tests are stronger if they deal with DOM nodes and HTML, rather than react components, because HTML is closest to what the user actually _uses_.

### Writing Tests
You should write tests for any PRs more complex than a trivial UI change. Tests go in the `test` folder, and should match their corresponding file in the `src` folder. And they are suffixed with `.test.js[x]`. So if you create a new component called `src/components/MyCoolNewComponent.jsx`, you should also have a test file `test/components/MyCoolNewComponent.test.jsx`.

### Running Tests
You can run tests with the command `npm run test`. This will launch vitest in `watch` mode, so it will rerun tests as you edit files, making it really easy to get into the "red-green-refactor" loop.

If you find that `npm run test` takes a bit too long, and you only want to run a few specific files, you can do `npx vitest path/to/my/file.js` to run just one. You can add wildcards to run multiple.

### Test Coverage
You can check the code coverage of your tests by running the command `npm run coverage`. You can read more about [code coverage here](https://v8.dev/blog/javascript-code-coverage). Note that 100% code coverage simply means that your tests hit every line of your code. It does not mean your code is free of bugs.

<img width="1172" alt="Screenshot 2024-03-02 at 10 11 33 AM" src="https://github.com/codeforpdx/PASS/assets/37914436/e33c24ff-c720-4ff3-b23e-22719ddb6503">

We generate our reports using [v8](https://v8.dev/blog/javascript-code-coverage), which is provided by vitest. The report preesents 4 columns: 
1. The percentage of statements in tested files that the tests hit
2. The percentage of logical branches in tested files that the tests hit
3. The percentage of functions
4. A list of specific lines that weren't covered by tests

We are working to raise all these numbers to 100%. Our only requirement for testing coverage at this time is that your PR does not cause test coverage to go down.
[Top of page ⬆️](#)

