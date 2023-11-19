# Examples

This section provides various examples demonstrating how to use the iCanLoadJS Performance Testing Module for different scenarios and configurations.

## Basic Example

Perform a basic performance test with default settings:

```javascript
const icanloadjs = require('icanloadjs');

const url = 'https://example.com/api';
const numRequests = 100;
const numVirtualUsers = 5;

icanloadjs.runIcan(url, 'GET', numRequests, numVirtualUsers);
```
## Customized Example

Customize your performance test by adjusting parameters and thresholds:
```javascript
const icanloadjs = require('icanloadjs');

const url = 'https://example.com/api';
const numRequests = 200;
const numVirtualUsers = 10;
const data = { key: 'value' };
const thresholds = {
  maxFailedChecks: 10,
  // Add more thresholds as needed
};

icanloadjs.runIcan(url, 'POST', numRequests, numVirtualUsers, data, thresholds);
```
## Multiple Virtual Users

Run a performance test with multiple virtual users:
```javascript
const icanloadjs = require('icanloadjs');

const url = 'https://example.com/api';
const numRequests = 50;
const numVirtualUsers = 3;

icanloadjs.runIcan(url, 'GET', numRequests, numVirtualUsers);
```
## Additional Thresholds

Set additional thresholds for response times:
```javascript
const icanloadjs = require('icanloadjs');

const url = 'https://example.com/api';
const numRequests = 100;
const numVirtualUsers = 5;
const thresholds = {
  maxFailedChecks: 5,
  maxResponseTime: 1000, // Maximum allowed response time in milliseconds
};

icanloadjs.runIcan(url, 'GET', numRequests, numVirtualUsers, thresholds);
```

Feel free to explore and modify these examples based on your specific testing scenarios and requirements.

## Next Steps

After exploring these examples, you can delve deeper into the [Metrics](Metrics) and [Thresholds](Thresholds) sections to understand the metrics provided by the module and how to set thresholds for your tests.