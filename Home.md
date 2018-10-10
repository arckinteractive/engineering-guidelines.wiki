# Unit testing Vue components

This guide will serve as a reference for writing useful unit tests for Vue components. The first section will contain a set of guiding principles for writing tests against Vue components, with code examples. The second section will use a "cookbook" approach to demonstrate how to solve common problems encountered when testing Vue components.

**Contents**

1. [General guidelines](#general-guidelines)
    1. [Arrange, Act, Assert](#arrange-act-assert)
    1. [Given, When, Then](#given-when-then)
    1. [Clean up after yourself](#clean-up-after-yourself)
    1. [Keep assertions simple](#keep-assertions-simple)
    1. [Stub sparingly](#stub-sparingly)
    1. [Verify argument lists](#verify-argument-lists)
    1. [Avoid testing external code](#avoid-testing-external-code)
1. [Testing asynchronous methods](#testing-asynchronous-methods)
1. [Testing watchers](#testing-watchers)
1. [Setting state, props, etc](#setting-state-props-etc)
1. [Additional reading](#additional-reading)

## General guidelines

Writing useful unit tests for Vue components can be challenging, especially for those new to test-driven or behavior-driven development. Following a few simple guidelines can help increase the value of your tests.

## Arrange, Act, Assert

Unit tests should all have the same basic anatomy. **Arrange** the code under test at the top of your test function. **Act** by executing the code under test. **Assert** the actual results against your expectations.

When all tests follow the same pattern, they become much more readable and understandable. Rather than rushing through writing tests to save time now, write tests consistently so that you or your teammates will be able to easily understand the intent of your tests several months from now.

Set up and arrange your test cases as close to the assertions as possible to limit the potential for side effects to leak in from the outside.

### Bad

Avoid defining components and stubs outside of your tests, **without proper teardown**, to prevent side-effects from creeping their way in. In most cases, it is ideal to have your test setup orchestration live alongside your assertions.

```js
describe('SomeComponent', () => {
    // wrapper and vm are singletons
    wrapper = shallowMount(SomeComponent);
    const vm = wrapper.vm;

    // ...

    describe('firstMethod', () => {
        beforeEach(() => {
            // secondMethod is now stubbed for every test that follows
            vm.secondMethod = sandbox.stub();

            // Acting on firstMethod in beforeEach make tests that follow
            // more difficult to reason about.
            vm.firstMethod();
        });

        // ...

        it('should call secondMethod', () => {
            // What method is being tested again? In large test suites,
            // you may have to scroll up to find out.
            expect(vm.secondMethod).to.have.been.calledOnce;
        });

        // ...
    });

    // ...

    describe('secondMethod', () => {
        beforeEach(() => {
            vm.secondMethod();
        });

        it('should set someBoolean to true', () => {
            // This test fails, because secondMethod is a stub
            expect(vm.someBoolean).to.be.true;
        });
    });
});
```

### Good

In most cases, your setup should live in the innermost possible lexical scope &mdash; ideally in the same scope as your assertions.

```js
it('should look like this', () => {
    // Arrange
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.toggleEditUser = sandbox.stub();

    // Act
    vm.saveUser();

    // Assert
    expect(vm.toggleEditUser).to.have.been.calledOnce;
});
```

### Good

When using a describe block to group behavioral test cases, it may be appropriate to do some setup in `beforeEach`, **as long as the tests share the same orchestration.**

Applying these principles to our *bad* example above, we can ensure that tests are easier to reason through and more durable.

Additionally, make sure to tear down any test constructs that can pollute other tests.

```js
describe('SomeComponent', () => {
    let sandbox;
    let wrapper;

    const getWrapper = () => shallowMount(SomeComponent);

    // The outermost beforeEach will run before inner
    // beforeEach declarations
    beforeEach(() => {
        sandbox = sinon.createSandbox();
    });

    // The outermost afterEach, ensuring components will
    // be properly destroyed
    afterEach(() => {
        sandbox.restore();
        wrapper.destroy();
        wrapper = null;
    });

     // ...

    describe('firstMethod', () => {
        const id = 1;

        beforeEach(() => {
            // Arrange
            wrapper = getWrapper();
            wrapper.setProps({ id });
        });

        it('should call secondMethod', () => {
            // Arrange
            const vm = wrapper.vm;

            // Act
            // secondMethod is stubbed in this test only and can not leak outside
            vm.secondMethod = sandbox.stub();

            vm.firstMethod();

            // Assert
            expect(vm.secondMethod).to.have.been.calledWith(id);
        });

        // ...

        it('should set selectedId', () => {
            const vm = wrapper.vm;

            // Declaring the method under test here adds clarity
            // especially when scrolling through a large test suite.
            vm.firstMethod();

            expect(vm.selectedId).to.equal(id);
        });

        // ...
    });

    // ...

    describe('secondMethod', () => {
        it('should set someBoolean to true', () => {
            wrapper = getWrapper();
            const { vm } = wrapper;

            vm.secondMethod();

            // secondMethod no longer has any side-effects, so this test passes
            expect(vm.someBoolean).to.be.true;
        });
    });
});
```

## Given, When, Then

Just like good acceptance criteria in a user story, a good behavioral test should follow the *Given, When, Then* format. This aids in relating your test criteria back to the user stories or bugs you are testing against. It also has the additional benefit of making you think more carefully about how your component should behave.

### Bad

When testing behavior, try to avoid dumping all of your tests into a single bucket. If you find that you are using "if" or "when" in your `it` descriptions, it is probably appropriate to group them within `describe` blocks. `describe` blocks can be nested as deep as necessary to clearly communicate behavioral context.

```js
describe('someMethod', () => {
    it('sets loading to true when called', () => {
        // ...
    });

    it('dispatches an action', () => {
        // ...
    });

    it('calls $toast when it succeeds', () => {
        // ...
    });

    it('sets loading to false when it succeeds', () => {
        // ...
    });

    it('calls $error when it fails', () => {
        // ...
    });

    it('sets loading to false when it fails', () => {
        // ...
    });
});
```

### Good

Group tests based on behavioral context. This exercise aids in how you are thinking about the component you are working on and groups your tests logically.

```js
describe('someMethod', () => {
    it('sets loading to true', () => {
        // ...
    });

    it('dispatches SOME_ACTION', () => {
        // ...
    });

    describe('when SOME_ACTION succeeds', () => {
        it('should call $toast', () => {
            // ...
        });

        it('should set loading to false', () => {
            // ...
        });
    });

    describe('when SOME_ACTION fails', () => {
        it('should call $error', () => {
            // ...
        });

        it('should set loading to false', () => {
            // ...
        });
    });
});
```

## Clean up after yourself

As we scale up the volume of tests we are running in our test suites, it becomes advantageous to properly tear down your components after each test. To facilitate this, we need to define `wrapper` in the uppermost `describe` block of each test module, along with an `afterEach` block.

```js
describe('SomeComponent', () => {
    let wrapper;

    const getWrapper = (propsData = {}) => {
        return shallowMount(SomeComponent, {
            ...sharedAssets(),
            propsData,
        });
    }

    // The outermost afterEach will run last, after every "it"
    // test function call, ensuring that the component's teardown
    // methods will be called, freeing up resources for
    // garbage collection.
    afterEach(() => {
        wrapper.destroy();
        wrapper = null;
    });

    // ...
})
```

## Keep assertions simple

When writing tests, strive to limit one assertion per test. This keeps the test criteria clear, and easier to understand later.

### Bad

Avoid using `expect` statements in a single test in order to keep tests succinct and easy to understand. The example below should be broken into multiple tests.

```js
describe('saveTheThing', () => {
    describe('when successful', () => {
        it('should do a bunch of stuff', () => {
            wrapper = getWrapper();
            const vm = wrapper.vm;
            const id = 1;

            wrapper.setProps({ id });
            vm.$store.dispatch = sandbox.stub().returns(Promise.resolve());
            vm.$toast = sandbox.stub();

            const promise = vm.saveTheThing();

            // Test 1
            expect(vm.$store.dispatch).to.have.been.calledWith('SAVE_THE_THING', id);

            // Test 2
            expect(vm.loading).to.be.true;

            // Assertions based on asynchronous behavior are best
            // moved into a completely separate describe block
            return promise.then(() => {
                // Test 3
                expect(vm.$toast).to.have.been.calledOnce;

                // Test 4
                expect(vm.loading).to.be.false;
            });
        });
    });
});
```

### Good

Ideally, each test should focus on asserting a single aspect of the component's behavior.

```js
describe('saveTheThing', () => {
    // Break individual aspects of behavior into separate tests
    it('should dispatch SAVE_THE_THING', () => {
        wrapper = getWrapper();
        const { vm } = wrapper;
        const id = 1;

        wrapper.setProps({ id });
        vm.$store.dispatch = sandbox.stub().returns(Promise.resolve());

        vm.saveTheThing();

        expect(vm.$store.dispatch).to.have.been.calledWith('SAVE_THE_THING', id);
    });

    it('should set loading to true', () => {
        wrapper = getWrapper();
        const { vm } = wrapper;

        vm.saveTheThing();

        expect(vm.loading).to.be.true;
    });

    // Nest more specific test criteria inside describe blocks
    describe('when successful', () => {
        let vm;

        beforeEach(() => {
            wrapper = getWrapper();
            vm = wrapper.vm;
            vm.$store.dispatch = sandbox.stub().returns(Promise.resolve());
        });

        it('should call $toast', async () => {
            vm.$toast = sandbox.stub();

            await vm.saveTheThing();

            expect(vm.$toast).to.have.been.calledOnce;
        });

        it('should set loading to false', async () => {
            await vm.saveTheThing();

            expect(vm.loading).to.be.false;
        });
    });
});
```

## Stub sparingly

The goal of your unit tests should be to isolate behavior and test it against your expectations in an environment that closely reflects reality. Of course, it is often necessary to stub or mock certain things, like HTTP requests &mdash; otherwise it would be an integration test, not a unit test. However, seek to avoid stubbing parts of your components unnecessarily. This can lead to scenarios where you are building out a fake environment solely to facilitate making tests pass.

### Bad

Avoid proactively stubbing or mocking things that may not be necessary.

```js
let vm;

beforeEach(() => {
    wrapper = getWrapper();
    vm = wrapper.vm;

    // If we stub every depenency of the function under test,
    // are we testing the function or the stubs?
    vm.$store.dispatch = sandbox.stub().returns(Promise.resolve({ id: 1 }));
    vm.$store.commit = sandbox.stub();
    vm.$t = sandbox.stub().returns('hello world');
    vm.$toast = sandbox.stub();
    vm.$emit = sandbox.stub();
    vm.someMethod = sandbox.stub();
});

it('should hopefully pass', () => {
    vm.doSomething(1);

    expect(vm.someMethod).to.have.been.calledWith(1);
});
```
### Good

Only stub the things that are necessary to validate the expected behavior of your tests.

```js

it('should hopefully pass', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    // If all we care about is verifying that someMethod was called,
    // then stub it inside of your test as part of your setup
    vm.someMethod = sandbox.stub();

    vm.doSomething(1);

    expect(vm.someMethod).to.have.been.calledWith(1);
});
```

## Verify argument lists

It is good practice to verify argument lists when stubbing other component methods, store actions or mutations, and emitting events. Verifying these argument lists can often prevent regressions from slipping through unnoticed and have the side benefit of yielding more helpful error messaging. However, there are certain exceptions, such as verifying that `$error` or `$toast` have the expected i18n strings.

### Bad

Simply checking the mutation name is insufficient. The `expected false to be true` error message this generates is certainly not that helpful.

```js
it('should commit SOME_MUTATION', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    wrapper.setProps({ id: 1 });
    wrapper.setData({ firstName: 'John', lastName: 'Doe' });
    vm.$store.commit = sandbox.stub();

    vm.setSomeValue();

    expect(vm.$store.commit.calledWith('SOME_MUTATION')).to.be.true;
});
```

### Good

Testing the actual argument list yields a much more helpful error message, and more importantly, can catch regressions if expected values disappear.

```js
it('should commit SOME_MUTATION', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    wrapper.setProps({ id: 1 });
    wrapper.setData({ firstName: 'John', lastName: 'Doe' });
    vm.$store.commit = sandbox.stub();

    vm.setSomeValue();

    expect(vm.$store.commit).to.have.been.calledWith('SOME_MUTATION', {
        id: 1,
        firstName: 'John',
        lastName: 'Doe'
    });
});
```

## Avoid testing external code

Do not test any code that is outside of your direct influence. Avoid testing the internals of any libraries your code depends upon. Effort testing Vue's routing system, the DOM API, or Design System components is wasted. **Instead, focus your energy on testing the public APIs of your own components.**

### Bad

Avoid wasting time by testing internals of code your component depends on.

```js
it('should open the popover', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.$refs.popover.toggleable_toggle = sandbox.stub();

    vm.open();

    expect(vm.$refs.popover.toggleable_toggle).to.have.been.calledOnce;
    expect(vm.$refs.popover.active).to.be.true;
});
```

### Good

Prefer testing the public API of your component. Verify the data members in your component have the correct values.

```js
it('should open the popover', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.open();

    expect(vm.showPopover).to.be.true;
});
```

### Bad

Avoid testing the actual DOM. "Smoke tests" or "end to end tests" are typically better suited for verifying this sort of criteria.

```js
it('should open the popover', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.open();

    const popover = vm.$refs.popoverContainer.querySelector('.popover');

    expect(popover).not.to.be.null;
});
```

### Good

If you must test the contents of the DOM, test the virtual DOM via [Vue Test Utils' wrapper API](https://vue-test-utils.vuejs.org/api/wrapper/).

```js
it('should open the popover', () => {
    wrapper = shallowMount(SomeComponent);
    const { vm } = wrapper;

    vm.open();

    const popover = wrapper.find('.popover');

    expect(popover.exists()).to.be.true;
});
```

Methods should be tested to verify return values, data mutations, events, or store operations. If a method dispatches an event or a store action, verify that the correct event or action was dispatched with the appropriate arguments.

## Testing asynchronous methods

Testing asynchronous methods on Vue components can be tricky if you do not understand how [Mocha](https://mochajs.org/#asynchronous-code) and [Vue](https://vuejs.org/v2/api/#Vue-nextTick) work together.

In order for Mocha tests to properly bubble assertion errors up to the test suite, tests must either return a promise or call the `done` callback function that is passed in as the first argument in every `it` test.

In Vue, if `$nextTick`'s argument list is empty, it will return a promise. If it is necessary to call `$nextTick` in a test, prefer returning the promise. In all other cases, prefer using `async` and `await` to test asynchronous functions, and return a promise from the function under test.

### Very Bad

Using `vm.$nextTick` or `setTimeout` without returning a promise or calling `done()` swallows exception failures.

```js
it('should be true', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.$store.dispatch = sandbox.stub().returns(Promise.resolve());

    vm.someMethod();

    vm.$nextTick(() => {
        // This throws an assertion error, but because done() isn't
        // called the exception is swallowed by Mocha.
        expect(false).to.be.true;
    });
});
```

### Bad

Using `setTimeout` couples the deferral to an arbitrary time delay. This results in brittle tests and increases the potential for external side-effects to creep in.

```js
it('should call $toast', (done) => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.$store.dispatch = sandbox.stub().returns(Promise.resolve());
    vm.$toast = sandbox.stub();

    vm.someMethod();

    setTimeout(() => {
        expect(vm.$toast).to.have.been.calledOnce;
        done();
    });
});
```

### Bad

Though prefereable to `setTimeout`, due to its event-based nature, `$vm.nextTick` forces the test suite to have to wait to make assertions, which causes tests to run slower, and can also be vulnerable to side-effects.

```js
it('should call $toast', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.$store.dispatch = sandbox.stub().returns(Promise.resolve());
    vm.$toast = sandbox.stub();

    vm.someMethod();

    return vm.$nextTick().then(() => {
        expect(vm.$toast).to.have.been.calledOnce;
    });
});
```

### Good

Use `async` and `await` to clean up messy asynchronous test code. **NOTE: In order to use `async` and `await`, the function under test must return a promise.**

```js
it('should call $toast', async () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.$store.dispatch = sandbox.stub().returns(Promise.resolve());
    vm.$toast = sandbox.stub();

    await vm.someMethod();

    expect(vm.$toast).to.have.been.calledOnce;
});
```

## Testing watchers

While using computed props or store getters are typically preferable to using watchers, watchers are often valuable when integrating third party libraries.

Vue props are immutable by the component itself, so it will be necessary to use [Vue Test Utils wrapper API](https://vue-test-utils.vuejs.org/api/wrapper/) to properly test watchers. When testing a watcher, the desired updates are not propagated until after the next component update cycle, so it will be necessary to make assertions within `$nextTick`. **Make sure to return the promise from `$nextTick`.**

### Bad

Component props can not be mutated directly.

```js
it('should update data member with prop change', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    vm.value.label = 'label2';

    return vm.$nextTick().then(() => {
        expect(vm.filter.label).to.equal('label2');
    });
});
```

### Good

Use the `setProps` method of [Vue Test Utils wrapper API](https://vue-test-utils.vuejs.org/api/wrapper/#setprops-props) to send prop changes to the component.

```js
it('should update data member with prop change', () => {
    wrapper = getWrapper();
    const { vm } = wrapper;

    wrapper.setProps({
        value: {
            label: 'label2',
        },
    });

    return vm.$nextTick().then(() => {
        expect(vm.filter.label).to.equal('label2');
    });
});
```

## Setting state, props, etc

In all Vue components, props are immutable &mdash; **and state should be considered immutable.** When setting up a test, it is not possible to set the value of state or props directly.

### Setting initial state

```js
describe('SomeComponent', () => {
    // Define an immutable default state.
    const DEFAULT_STATE = Object.freeze({
        list: [],
        selectedContact: null,
    });

    // Accept state as an argument to getWrapper, and pass
    // it into the getSharedAssets helper function.
    const getWrapper = (state = DEFAULT_STATE) => {
        return shallowMount(SomeComponent, {
            ...getSharedAssets(state),
        });
    };

    describe('showList computed', () => {
        describe('when contact list is not empty', () => {
            it('should be true', () => {
                const list = [{ id: 1 }, { id: 2 }];

                // Use a spread operator to make a local copy of state, overriding
                // values as needed.
                wrapper = getWrapper({ ...DEFAULT_STATE, list });

                const result = wrapper.vm.showList;

                expect(result).to.be.true;
            });
        });
    });
});
```

### Setting prop values

Thanks to Vue Test Utils, setting prop values can be very simple, using the [set props function](https://vue-test-utils.vuejs.org/api/wrapper/).

```js
describe('showList computed', () => {
    describe('when editing is false', () => {
        it('should be true', () => {
            wrapper = getWrapper();

            // Use setProps to send prop changes to the component
            wrapper.setProps({ editing: false });

            const result = wrapper.vm.showList;

            expect(result).to.be.true;
        });
    });
});
```

You can also set initial props when wiring up the wrapper.

```js
describe('SomeComponent', () => {
    // Define immutable default props.
    const DEFAULT_PROPS = Object.freeze({
        editing: true,
    });

    // Accept props as an argument to getWrapper, and pass
    // it as an option via mount or shallowMount.
    const getWrapper = (propsData = DEFAULT_PROPS) => {
        return shallowMount(SomeComponent, {
            ...getSharedAssets(),
            propsData,
        });
    };

    describe('showList computed', () => {
        describe('when editing is false', () => {
            it('should be true', () => {
                // Use a spread operator to make a local copy props, overriding
                // values as needed.
                wrapper = getWrapper({ ...DEFAULT_PROPS, editing: false });

                const result = wrapper.vm.showList;

                expect(result).to.be.true;
            });
        });
    });
});
```

## Additional reading

The opinions in this document were informed by these works.

1. [Unit testing with Vue, Part 1](https://medium.com/pixelmatters/unit-testing-with-vue-approach-tips-and-tricks-part-1-b7d3209384dc) &mdash; Covers some of the basics, testing store code, etc.
1. [Unit testing with Vue, Part 2](https://medium.com/pixelmatters/unit-testing-with-vue-approach-tips-and-tricks-part-2-61abc10b2d33) &mdash; Dives deeper into testing components.
1. [Testing promises with mocha](https://wietse.loves.engineering/testing-promises-with-mocha-90df8b7d2e35) &mdash; Great comparison of different ways of testing asynchronous functions in Mocha.
1. [async/await Explained](https://tutorialzine.com/2017/07/javascript-async-await-explained) &mdash; Great quick explanation of how `async` and `await` currently work in JavaScript with Babel.
1. [The Art of Unit Testing](https://www.manning.com/books/the-art-of-unit-testing) &mdash; Examples are in .NET, but covers the basics of writing good tests **really** well.
