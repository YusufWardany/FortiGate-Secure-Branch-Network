# Web Filter Validation

## Test evidence

Screenshot: [Blocked Web Filter result](../screenshots/security/web-filter-blocked-result.jpg)

The browser result shows a request to `http://www.bing.com/` blocked. The result page identifies the URL Source as `Local URLfilter Block`.

## Configuration evidence

The profile named `forbidden` has static URL filtering enabled. The visible entries `www.youtube.com`, `www.bing.com`, and `fast.com` are enabled with the action `Block`. The complete supporting configuration capture is included in the prepared evidence pack; the public gallery retains the blocked-result screenshot as the primary validation proof.

## Result and limitation

The available evidence supports that the local static URL filter blocked the tested Bing URL in this lab session. It should not be described as a FortiGuard category-based block: the URL Source field identifies the local URL filter, and the dashboard reports unavailable FortiGuard connectivity.

The screenshot validates this particular local URL-filter test; it does not prove that FortiGuard category services were available.
