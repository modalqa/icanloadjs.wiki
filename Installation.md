# Installation

This page provides instructions on how to install the iCanLoadJS Performance Testing Module for conducting performance tests on HTTP endpoints.

## Prerequisites

Before installing the module, ensure that you have the following prerequisites installed on your system:

* [Node.js](https://nodejs.org/): The module is designed to run on Node.js. Install Node.js by following the instructions on the official website.
* [npm](https://www.npmjs.com/): npm is the package manager for Node.js. It is typically included with Node.js installation. Ensure that npm is available in your command line.

## Installation Steps

Follow these steps to install the iCanLoadJS Performance Testing Module:

* Open a terminal or command prompt.
* Run the following command to install the module:

```bash
npm install icanloadjs
```
This command downloads and installs the iCanLoadJS module and its dependencies.
* Once the installation is complete, you can start using the module in your Node.js projects.

## Verify Installation

To verify that the iCanLoadJS module is installed successfully, you can create a simple test script:

* Create a new JavaScript file (e.g., test.js).
* Add the following code to the file:

```javascript
const icanloadjs = require('icanloadjs');
console.log('iCanLoadJS module is installed successfully!');

```
* Save the file and run it using the following command:
```bash
node test.js

```
If the installation is successful, you should see the message "iCanLoadJS module is installed successfully!" in the console.

## Next Steps
Now that you have successfully installed the iCanLoadJS module, you can proceed to [Usage](https://chat.openai.com/link-to-usage-section) to learn how to use the module for performance testing.
