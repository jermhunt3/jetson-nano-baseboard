# Changelog


## 2021-11-02
- Update the deployment docs with the new environment variables

## 2021-11-02
- Update documentation to reflect the new API and usage examples

## 2021-11-05
- Improve the default config so it works out of the box for dev

## 2021-11-08
- Bump dependency to get the security fix for the reported CVE

## 2021-11-08
- Adjust the batch size to reduce memory usage on large inputs

## 2021-11-11
- Fix the memory leak in the long-running worker process

## 2021-11-23
- Clean up the TODO comments that were already addressed

## 2021-11-29
- Adjust timeout and retry settings based on production observations

## 2021-12-14
- Implement retry logic for the API client when the remote returns 5xx

## 2021-12-23
- Support both relative and absolute paths for the config file

## 2021-12-29
- Improve performance by caching the result of the expensive lookup

## 2022-01-10
- Update the deployment docs with the new environment variables

## 2022-01-25
- Remove deprecated CLI flag and update docs to use the new option

## 2022-02-21
- Support passing options through the config file as well as CLI

## 2022-02-21
- Correct the timestamp format to use ISO 8601 for consistency

## 2022-03-02
- Bump the version and tag the release in the repo

## 2022-03-02
- Add a comment explaining why we disable the linter on this line

## 2022-03-02
- Add integration test that covers the full flow from request to response

## 2022-03-08
- Remove the experimental feature that didn't make it into the release

## 2022-03-08
- Adjust the threshold so we only log when it's actually an issue

## 2022-03-08
- Update the contributing guide with the new review process

## 2022-03-17
- Implement request ID propagation for better tracing across services

## 2022-03-23
- Refactor the data layer to separate read and write paths

## 2022-04-01
- Add a unit test for the edge case when the list is empty

## 2022-04-04
- Clean up unused imports and fix formatting to match the project style guide

## 2022-04-04
- Implement proper backoff with jitter for the retry logic

## 2022-04-07
- Support loading config from multiple files with later overriding earlier

## 2022-04-07
- Remove the unused parameter that was left from an old refactor

## 2022-04-19
- Fix the ordering of middleware so auth runs before the handler

## 2022-04-19
- Simplify the config merge logic so overrides are predictable

## 2022-04-28
- Simplify the validation flow by reusing the same schema

## 2022-05-04
- Improve performance by caching the result of the expensive lookup

## 2022-05-04
- Refactor the parser to use a proper state machine instead of regex

## 2022-05-04
- Update the API docs with the new query parameters and examples

## 2022-05-04
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2022-05-10
- Adjust the batch size to reduce memory usage on large inputs

## 2022-05-25
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2022-05-31
- Refactor utils to use a single source of truth for default values

## 2022-05-31
- Adjust the default concurrency limit based on load test results

## 2022-06-03
- Handle the duplicate key case by merging the values instead of failing

## 2022-06-06
- Implement request ID propagation for better tracing across services

## 2022-06-06
- Adjust buffer size for the stream reader to reduce memory usage

## 2022-06-15
- Support config reload without restart via SIGHUP or file watch

## 2022-06-21
- Simplify error messages so they are actionable for the end user

## 2022-06-24
- Bump dependency to get the security fix for the reported CVE

## 2022-06-30
- Support passing secrets via a separate file for security

## 2022-07-06
- Implement a simple health check endpoint for the load balancer

## 2022-07-18
- Handle the case when the external service returns an empty list

## 2022-07-18
- Update the contributing guide with the new review process

## 2022-07-21
- Refactor the helper to accept an optional callback for progress

## 2022-08-08
- Simplify the build script by using the same steps for dev and prod

## 2022-08-17
- Bump version to 1.2.0 and add changelog entry for the new features

## 2022-08-17
- Correct the docstring to match the actual behavior of the function

## 2022-08-23
- Correct the default value for the feature flag in production

## 2022-08-26
- Clean up the commented-out code that was left from debugging

## 2022-09-01
- Add a small delay between retries to avoid thundering herd

## 2022-09-07
- Adjust log level for noisy messages that were filling the logs

## 2022-09-13
- Clean up the deprecated alias and point callers to the new name

## 2022-09-16
- Adjust the batch size to reduce memory usage on large inputs

## 2022-09-19
- Update the example config with all available options and comments

## 2022-09-22
- Clean up the deprecated alias and point callers to the new name

## 2022-09-22
- Adjust default timeout value to prevent premature connection drops

## 2022-10-04
- Adjust default timeout value to prevent premature connection drops

## 2022-10-07
- Improve performance by caching the result of the expensive lookup

## 2022-10-13
- Support environment-specific overrides via separate config files

## 2022-10-13
- Simplify the CLI by merging the two similar subcommands into one

## 2022-10-25
- Support environment-specific overrides via separate config files

## 2022-11-03
- Refactor the parser to use a proper state machine instead of regex

## 2022-11-09
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2022-11-09
- Handle timeout gracefully and return a clear error to the caller

## 2022-11-15
- Refactor the main entry point to make it easier to test

## 2022-11-15
- Add validation for the config schema before applying settings

## 2022-11-18
- Fix the test that was flaky due to reliance on system time

## 2022-11-21
- Remove deprecated CLI flag and update docs to use the new option

## 2022-11-24
- Handle the duplicate key case by merging the values instead of failing

## 2022-12-06
- Bump the Docker base image to get the latest security patches

## 2022-12-21
- Handle the case when the external service returns an empty list

## 2022-12-21
- Bump the dependency to fix the compatibility issue with Python 3.12

## 2022-12-27
- Bump the tool version and update the pre-commit hook config

## 2022-12-27
- Support optional config file path via env var for easier deployment

## 2022-12-30
- Clean up the test fixtures and move shared data to a single file

## 2022-12-30
- Remove obsolete workaround now that the upstream bug is fixed

## 2023-01-05
- Correct the timestamp format to use ISO 8601 for consistency

## 2023-01-05
- Fix the ordering of middleware so auth runs before the handler

## 2023-01-11
- Fix race condition in the cache that could return stale data under load

## 2023-01-17
- Remove the experimental feature that didn't make it into the release

## 2023-01-17
- Handle the case when the external service returns an empty list

## 2023-01-20
- Handle edge case when the response body is empty but status is 200

## 2023-01-26
- Handle connection reset by the peer without crashing the worker

## 2023-01-26
- Implement proper cleanup of resources when the process receives SIGTERM

## 2023-02-07
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2023-02-13
- Refactor utils to use a single source of truth for default values

## 2023-02-13
- Update the example config with all available options and comments

## 2023-02-16
- Bump the library version and pin the dependency in requirements

## 2023-02-16
- Simplify the validation flow by reusing the same schema

## 2023-02-22
- Refactor the main entry point to make it easier to test
