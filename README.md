# Appium Test · Android UI automation prototype

A Python and FastAPI experiment that wraps an **Appium** test runner for **Android**. It explores how a test can work across both native screens and an embedded WebView, and wait for an element to be ready before checking it.

| Building block | What it demonstrates |
| --- | --- |
| **FastAPI + Pydantic** | Submitting test jobs to a Python runner and validating inputs. |
| **Appium + UiAutomator2** | Android UI automation and native/WebView context changes. |
| **Selenium explicit waits** | Waiting for an expected UI state instead of relying on a fixed delay. |

## Where this fits with Flutter

For tests inside an app you own, start with [Flutter’s integration testing tools](https://docs.flutter.dev/cookbook/testing/integration/introduction). This prototype illustrates the separate Android QA problem of testing across native UI and an embedded WebView. It does **not** provide Dart widget locators, iOS coverage, or a generic Flutter scraping tool.

## Status

Legacy prototype, not production-ready. The checked-in examples are app-specific and are **not** a safe runnable demo. A portfolio demo should use an owned Android sample app, fictional records, and a non-sensitive screen assertion. Do not expose the API or use real credentials or accounts.
