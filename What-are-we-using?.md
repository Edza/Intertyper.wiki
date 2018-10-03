There are numerous JS libraries. What do these below do? Are we using these?

-  vue-test-utils - shallowMount, wrapper and typescript support, binds everything together ([useful commands](https://vue-test-utils.vuejs.org/api/wrapper/#findall-selector))
- Mocha - runner and results display
- Chai - assertion library

Not using (alternative way to set up tests)
- Jest - runner/other stuff
- Jasmine - runner/other stuff

# Guide for JS testing (not in this project):
[Test tool type reference](https://medium.com/welldone-software/an-overview-of-javascript-testing-in-2018-f68950900bc3)
* Provide a testing structure (Mocha, Jasmine, Jest, Cucumber)
* Provide assertions functions (Chai, Jasmine, Jest, Unexpected)
* Generate, display, and watch test results (Mocha, Jasmine, Jest, Karma)
* Generate and compare snapshots of component and data structures to make sure changes from previous runs are intended (Jest, Ava)
* Provide mocks, spies, and stubs (Sinon, Jasmine, enzyme, Jest, testdouble)
* Generate code coverage reports (Istanbul, Jest, Blanket)
* Provide a browser or browser-like environment with a control on their scenarios execution (Protractor, Nightwatch, Phantom, Casper)