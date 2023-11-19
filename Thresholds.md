# Thresholds

Thresholds in the iCanLoadJS Performance Testing Module allow you to set predefined limits for certain metrics. These limits help you validate the success or failure of your performance test based on specific criteria.

## Setting Thresholds

To set thresholds for your performance test, include a thresholds object when calling the runIcan function. For example:
```javascript
const thresholds = {
  maxFailedChecks: 5,
  // Add more thresholds as needed
};

icanloadjs.runIcan(url, method, numRequests, numVirtualUsers, data, thresholds);
```

## Available Thresholds

* maxFailedChecks: Sets the maximum allowed failed checks. If the number of failed checks exceeds this threshold, the test is considered failed.

```javascript
const thresholds = {
  maxFailedChecks: 5,
};
```
* Add More Thresholds: Depending on your testing requirements, you can add additional thresholds for other metrics like maximum response time, minimum response time, etc

```javascript
const thresholds = {
  maxFailedChecks: 5,
  maxResponseTime: 1000, // Example: Maximum allowed response time in milliseconds
  // Add more thresholds as needed
};
```

## Example
```javascript
const thresholds = {
  maxFailedChecks: 5,
  maxResponseTime: 1000,
};

icanloadjs.runIcan(url, method, numRequests, numVirtualUsers, data, thresholds);
```

In this example, the test will fail if the number of failed checks exceeds 5 or if the maximum response time exceeds 1000 milliseconds.

Next Steps

With thresholds set, you can run performance tests and automatically validate their success or failure based on the defined criteria. Explore the [Metrics](Metrics) section to understand the metrics provided by the module.
