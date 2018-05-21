# FAQ

The following questions are sourced from Slack, Issues, and just about anywhere else you can think of. Feel free to contribute by writing your own question/response, or contributing to existing responses.

### How does one contribute a new question/response to this FAQ?
Use an h3 (`###`) for the question title, then place the response immediately below it.

### How do I update my project to a new version of react-static?
Go to your project folder and run

```
yarn upgrade react-static
```

Then head over to [Changelog](https://github.com/nozzle/react-static/blob/master/CHANGELOG.md) and make the manual changes if necessary.

### How do I add meta tags to every page base on route data?

Make a component that accepts the meta tag props like `descriptions, canonicalUrl` and then render those tags in the `<Head>` component. See gist [here](https://gist.github.com/sudarshang/4576fbd351b5f0751b4178c015d47942) for a more detailed example

### How do I get debug output from react-static?

Run it so
```
react-static start --debug
```

### How do I change the port used by react-static start?

See
```
config.devServer.port
```

### What's the node stage?

The `node` stage is almost the same as `production`

`node` means that the app is being compiled for execution in the node context
This `node` bundle is needed for rendering all of the routes in SSR
Since node does not directly support many of the features that browsers do, there is a separate (but similar) stage just for that
eg. For some css setups, you may want to use `style-loader` in development, `extract-text-plugins` in production, and completely disable css importing in `node` since it doesn’t support it (edited)
It is rare to check for `node` in the client
And often that you will check for it in the `webpack` config option
On the client, the main concern is whether `document` is available

### How to test react-static during development using an example or other project?

- Run `yarn link` in the react-static directory
- Run `yarn start` in the react-static directory (this watches react-static for changes and rebuilds on the fly)
- Run `yarn link react-static` in the directory you would like to test
- You can now use react-static in that directory and it will use the previously linked modules from the main react-static directory

### To support IE 11, I need to add `babel-polyfill`. How to do this?

`import 'babel/polyfill'` first line of ./src/index.js

### How do I render markdown content?

Check the markdown example

https://github.com/nozzle/react-static/blob/master/examples/markdown/static.config.js
