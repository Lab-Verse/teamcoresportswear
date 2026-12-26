# Team Core analytics browser QA

Verified on 26 December 2026 between 12:47 and 12:48 UTC against `https://teamcoresportswear.org/`, active release `/opt/teamcore/releases/20261104-01`. User authorization covered publication and public browsing tests. The candidate adds the supplied Google snippet immediately after `<head>` in the storefront source and deployed HTML template.

## Results

| Acceptance check | Observed result |
| --- | --- |
| Published container | `GTM-TPR6M7NR` fetched once with HTTP 200 |
| Initial homepage page view | Real browser POST to `analytics.google.com/g/collect`, `tid=G-Q5GH7K9NEX`, `en=page_view`, homepage `dl`, HTTP 204 |
| Homepage to catalogue | Clicked the rendered “View all uniforms” link to `/products`. Browser emitted the corresponding `page_view`, HTTP 204 |
| Catalogue to contact | Clicked Main navigation “Contact” to `/contact`. Browser emitted the corresponding `page_view`, HTTP 204 |
| Duplicate events | Exactly one GA4 `page_view` per visited URL. Event sequence 1, 2, 3 with matching titles and referrers |
| SPA navigation | Both link transitions retained the client document. Container fetched once, initial document request occurred once |
| Console and network | Clean official Playwright MCP run had zero console errors or warnings and no failed requests or HTTP 4xx/5xx responses |
| HTML coverage | Release executor checked all 66 sitemap pages, public-host login/account/checkout shells, and an actual 404. Expected first head block and both existing verification tags passed |

The browser used official Playwright MCP with standard navigation, locator clicks, snapshots, screenshots and network inspection. No browser evaluation, injected events, analytics configuration changes or fabricated collection requests were used. Desktop viewport was 1440×900 for SPA checks. The initial homepage event occurred at the browser's starting 1280×720 viewport before resize.

## Evidence and reproduction

Network request indexes 2, 36, 53 and 57 identify the container load and the three successful GA4 requests. Selected fields, excluding client identifiers, are saved in `.local/analytics-browser-evidence/mcp-analytics-results.json`. Screenshots are `mcp-products.png` and `mcp-contact.png` in the same directory. `mcp-contact-snapshot.md` records the final page. Release HTTP coverage is in `.local/analytics-http-verification-20261226.json`.

To reproduce, open a fresh browser context at the public homepage, observe the container request, click “View all uniforms”, then click the Main navigation “Contact” link. Inspect actual collection requests for destination `G-Q5GH7K9NEX`, event `page_view`, the current page location and HTTP 204. Check one event per route and inspect console errors. No form submission is required.

## Recovery and coverage limits

Earlier local Chrome and Edge CLI attempts suffered `net::ERR_NETWORK_CHANGED` on site resources and an analytics request. They did not establish collection acceptance. The first script matched only `google-analytics.com`; the observed endpoint was `analytics.google.com`. That instrumentation matcher was corrected, and independent Playwright MCP network inspection supplied the successful evidence above. Transport-affected artifacts remain in `.local/analytics-browser-evidence/attempt1-network-changed.json`, `attempt2-chrome-results.json` and `attempt3-edge-progress.json`.

Browser QA passes for the bounded published installation and tested SPA route transitions. GA4 account reports, reporting latency, conversions, consent behavior and other browsers/devices were outside this task. Public forms, accounts, transactions and outbound messages were untouched. No unresolved defect was found in the clean acceptance run.
