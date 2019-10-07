If you have any problems upgrading Paragon get help in the `#paragon-working-group` Slack channel.

# Steps

### 1. To install the newest Paragon run in your project folder:

`npm install --save @edx/paragon@latest`

### 2. Uninstall edX Bootstrap if your project currently uses it: 

`npm uninstall --save @edx/edx-bootstrap`

### 3. Update SCSS imports. Remove imports of edx-bootstrap and old paragon SCSS and add the new usage.

**Remove lines like these:**
```
@import "~@edx/edx-bootstrap/scss/edx/theme.scss";
@import "~@edx/paragon/src/index.scss";
```

**Add these two lines:**
```
@import "~@edx/paragon/scss/edx/theme.scss";
@import "~@edx/paragon/scss/edx/fonts.scss";
```
For an example see this PR (https://github.com/edx/frontend-app-ecommerce/pull/68/files#diff-5ab26e17c78a72ee4bc1774adbcf305e)

### 4. Start your app and do a visual check.

If you find layout or visual issues please send them to #paragon-working-group in Slack.

### 5. Update component usages

Some component prop APIs have changed. With your dev server running, you will see warnings in the console indicating if you are using deprecated prop APIs for a component. Update to use the new props. API documentation lives here (https://edx.github.io/paragon/).

### 6. Run tests `npm run test`

**Check Snapshots:** Your snapshot tests will likely fail due to minor changes in outputted markup. Review them and then update the snapshots: `npm run test -- -u`.

**Fix Enzyme Tests:** Enzyme tests may fail depending on how your tests inspect the The Virtual React DOM. (A higher order component, wraps many updated components and therefore inserts an extra node in the virtual DOM. See `Admin.test.jsx` in this PR (https://github.com/edx/frontend-app-admin-portal/pull/210/files#diff-e8a684dc44ddd02aa2beaee4c2e8133b). You may need to leverage `wrapper.hostNodes()` to get a reference to HTML elements you used to be interacting with. See https://airbnb.io/enzyme/docs/api/ShallowWrapper/hostNodes.html for documentation.


