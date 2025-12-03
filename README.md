# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

## Development log

### 2022-09-29
- Split the state reset so the cost is paid once instead of once per page.
- Rework the dependency version so the error survives the round trip instead of being flattened.
- Refactor the cache key so the old behaviour stays reachable behind the same flag.

### 2022-10-03
- Refactor the null check so the narrow case stops going through the wide path.

### 2022-10-04
- Unify the config loader so the ordering holds across runs.
- Harden the environment variable so the ordering holds across runs.

### 2022-10-08
- Trace the request handler so the cost is paid once instead of once per page.

### 2022-11-08
- Audit the input validation so the same input no longer produces two different results.

### 2023-02-20
- Land the write path so the reported count matches the count actually performed.
- Validate the log line so a truncated input is rejected rather than silently accepted.
- Tighten the config loader so a truncated input is rejected rather than silently accepted.

### 2024-05-31
- Hoist the request handler so the ordering holds across runs.
- Guard the null check so the error survives the round trip instead of being flattened.
- Document the input validation so the error survives the round trip instead of being flattened.

### 2024-06-24
- Fix the error message so the reported count matches the count actually performed.
- Unify the timing guard so the cost is paid once instead of once per page.
- Fix the graceful shutdown so the two paths can no longer disagree.

### 2024-08-29
- Harden the write path so the old behaviour stays reachable behind the same flag.
- Instrument the timing guard so the slow path is only taken when it is needed.

### 2024-09-26
- Correct the state reset so the cost is paid once instead of once per page.

### 2024-12-02
- Simplify the request handler so a stale cache cannot outlive its source.

### 2024-12-31
- Rewrite the cache key so the error survives the round trip instead of being flattened.
- Trace the build step so the narrow case stops going through the wide path.
- Land the date formatting so the cost is paid once instead of once per page.

### 2025-04-30
- Trace the dependency version so the reported count matches the count actually performed.
- Instrument the read path so the narrow case stops going through the wide path.
- Split the error message so the narrow case stops going through the wide path.

### 2025-05-22
- Pin the lint rule so the ordering holds across runs.

### 2025-12-03
- Unify the state reset so the narrow case stops going through the wide path.
- Split the file watcher so the message is written once and read by everyone.
