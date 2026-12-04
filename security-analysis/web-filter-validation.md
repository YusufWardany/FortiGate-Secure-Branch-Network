# Web Filter Validation

## Configured Control

The captured FortiGate Web Filter profile is named `forbidden`. It contains enabled static URL-filter entries for:

- `www.youtube.com`
- `www.bing.com`
- `fast.com`

The configured action is **Block**.

## Test Outcome

A browser request to `http://www.bing.com/` was blocked. The result page identifies the URL source as `Local URLfilter Block`.

This supports the conclusion that the local static URL-filter rule blocked the tested request.

## What This Does Not Prove

- It does not demonstrate FortiGuard category-based filtering.
- It does not demonstrate a successful IPS or Antivirus detection.
- It does not establish that all URL variants, HTTPS paths, or client applications are covered.
- It does not represent a test against a production network.

## Suggested Follow-Up

Repeat the test for each configured entry and capture the client request, FortiGate URL-filter configuration, and corresponding traffic log. Record the exact URL, protocol, test endpoint, timestamp, and observed block result.
