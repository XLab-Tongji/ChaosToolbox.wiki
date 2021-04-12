# K6 Learning Report

official website:[k6.io](https://k6.io/)

## What is k6?

k6 is a developer-centric, free and open-source load testing tool built for making performance testing a productive and enjoyable experience.

Using k6, you'll be able to catch performance regression and problems earlier, allowing you to build resilient systems and robust applications.

## Use cases

k6 users are typically Developers, QA Engineers, and DevOps. They use k6 for testing the performance of APIs, microservices, and websites. Common k6 use cases are:

- ### Load testing

  k6 is optimized for minimal consumption of system resources. It’s a high-performance tool designed for running tests with high load ([spike](https://k6.io/docs/test-types/stress-testing#spike-testing-in-k6), [stress](https://k6.io/docs/test-types/stress-testing/), [soak tests](https://k6.io/docs/test-types/soak-testing/)) in pre-production and QA environments.

- ### Performance monitoring

  k6 provides great primitives for [performance testing automation](https://k6.io/docs/testing-guides/automated-performance-testing/). You could run tests with a small amount of load to continuously monitor the performance of your production environment.

## What k6 does not

- Does not run in a browser
- Does not run in NodeJS