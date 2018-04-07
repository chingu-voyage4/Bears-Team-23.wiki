First of all, the testing is done using Jest and Enzyme. Jest is a test-runner and just comes with the react app, but Enzyme has to be added. Enzyme allows "shallow" testing of react components. This means individual components can be subjected to a test without having to involve child components in the test - this vastly simplifies testing.

Setup:

As far as dependencies go, currently Enzyme requires a renderer and an adapter in order to work in Jest:

    "yarn add -D enzyme react-test-renderer enzyme-adapter-react-16"

Enzyme also needs a setup file added to the src folder: src/setupTests.js

It should contain the following:

    import { configure } from 'enzyme';
    import Adapter from 'enzyme-adapter-react-16';

    configure({ adapter: new Adapter() }); 

Test Creation:

First of all, tests need to be created adjacent to the components they are testing. While not critical for functionality, following this convention makes reading the code and the corresponding tests quite a bit easier.

Name your tests "<Component_name>.test.js" or "<Component_name>.spec.js"

A most basic test using Enzyme that just runs the component without any child components and without any assertions (a "smoke test") looks like this:

    import React from 'react';
    import Footer from './Footer';
    import { shallow } from 'enzyme';


    it('Footer renders without error', () => {
      shallow(<Footer />);
    });

Test running:

Cd into the client folder and run

    "yarn test"

This runs all of the available tests and provides pass/fail output with error messages and assert messages.

**To run the tests a subsequent time, enter 'a' and all the tests will be run.**

Tests will run every time changes are saved.

To stop the test runner, just enter "q."


Adding tests:

Once the smoke tests are set up and running, additional tests can be added to the existing .test.js files for each individual component.