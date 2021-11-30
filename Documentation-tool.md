# Documentation tool: Bit

**Installation:**

First things first, we need to setup Bit.

**Create a Free bit.dev Account**

Head over to bit.dev and create your free account. Enter a username and password or use your GitHub account to authenticate. Welcome to Bit! Make sure that you remember your username; you'll need it during this tutorial. Every time you see <username>, replace it with your own username.

**Create a Component scope:**

When you are logged into bit.dev you can create a scope. A scope is a remotely-hosted set of components that are ready to be shared and used across your applications.

1. Click the New button in the header and choose scope.

2. Name the new scope react-tutorial (or choose a different name, as long as you remember it).

3. Decide if the scope is private or public.

-Public - Components in public scopes are visible to everyone.
-Private - Components in private scopes are available to invitees only.

**Install Bit CLI:**

Install Bit CLI on your computer using npm:

```npm install bit-bin -g```

Visit [Install Bit](https://docs.bit.dev/docs/installation) for other installation methods.

If you have Bit installed, verify the installation by running the command:

```bit --version```

**Login to Your Bit Account**

Authenticate Bit to your bit. dev account. From the command-line run:

```bit login```

This will open your browser where you can log into your account. If you are already logged in, a success message will be displayed. You are now ready to start using Bit.

As part of the login process, Bit sets up your local configuration. You can see your configuration by typing:

```bit config```

In addition, Bit adds the npm registry used by Bit to your npmrc configuration. (by default located in $HOME/.npmrc according to your OS).

# Source Code Documentation:

```// App.js
import ProductList from '@bit/<username>.react-tutorial.product-list';
function App() {
  return (
    <div className="App">
      <ProductList />
    </div>
  );
}
```

# Documentation Tool: Styleguidist

Styleguidist will display your components’ JSDoc comment blocks. Also, it will pick up props from propTypes declarations and display them in a table.

**Source Code Documentation:**

```import React from 'react'
import PropTypes from 'prop-types'
/**
 * General component description in JSDoc format. Markdown is *supported*.
 */
export default class Button extends React.Component {
  static propTypes = {
    /** Description of prop "foo". */
    foo: PropTypes.number,
    /** Description of prop "baz". */
    baz: PropTypes.oneOfType([PropTypes.number, PropTypes.string])
  }
  static defaultProps = {
    foo: 42
  }

  render() {
    /* ... */
  }
}
```