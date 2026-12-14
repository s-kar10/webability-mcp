# Friday report — installation checks
Follow-up measurements taken December 14, 2026. The hosted requests were anonymous POSTs to `https://api.webability.io/check-install` with the public page URL as the only input.

## Shopify before launch

The hosted API followed `https://sadiq-install-lab.myshopify.com/` to `/password` and returned HTTP 200, `state: "not_installed"`. Its absence evidence listed zero script URLs and an observation duration of 10,064 ms. It advised adding the tag. An independent public GET confirmed the password form at the final URL. The storefront behind it was unobserved.

The branch now returns an unsuccessful check when the final URL identifies the Shopify password gate. This applies even if the gate itself loads a widget. MCP returns a tool error without an installation state. The CLI writes “We could only inspect the Shopify password page. Check again when the storefront is public.” to stderr and exits 2.

**For Sid:** detect the gate in the hosted browser before classifying the install. The existing HTTP 502 `check_failed` envelope can carry the scope in `sentence` and the post-launch action in `nextStep`, with no installation state. This also covers custom domains, where the API client only receives the final URL and script evidence. A path named `/password` alone does not establish Shopify ownership. Local stdio can inspect the Shopify form on those domains.

## WordPress

The shared public site's root answered a direct GET with HTTP 200. The hosted installation API returned HTTP 502 in 20.703 s and again in 20.883 s. Both bodies were plain text (`error code: 502`) without an installation state. The widget's status on this site is unknown. The existing laptop WordPress lab remains the local stdio test target.

For investigation, the public root is `https://wordpress-lwwwkg4w8o4o04wwo84kso0s.webability.io/`. The API responses were dated 14:59:32 and 15:00:28 UTC on December 14, with edge request IDs `a69e1231ba569950-YYZ` and `a69e138d284036b3-YYZ`.

## Framer timing

All three checks of the public Framer lab found the widget held by consent. The original MCP smoke and Group 1 were separate requests.

| Request | Observed duration | Measurement boundary |
| --- | ---: | --- |
| Original hosted-mode MCP smoke | 18.416 s | MCP handler elapsed time, including the live API call |
| Group 1 anonymous POST | 19.090397 s | Client total, HTTP 200, blocked |
| December 14 anonymous POST | 18.645020 s | Client total, HTTP 200, blocked |

The December POST spent 0.137588 s preparing the connection (including DNS, TCP and TLS), 18.505185 s from ready-to-send to first response byte, and 0.002247 s receiving the remainder. The middle interval includes request transit, edge and API processing, browser work and return transit. The response provided neither server phase timings nor a Server-Timing header. Its date was 14:59:51 UTC and its edge request ID was `a69e12b3cf324e59-YYZ`.

A separate local Chromium run on the same Framer URL took 0.716 s to open the session and 0.881 s to navigate through the load event. The first DOM inspection took 0.037 s and already found the consent-held widget. This probe added no consent delay. It supplies a local comparison only.

**For Sid:** correlate the December edge request with API and browser logs, or trace a fresh check. Record request arrival, browser acquisition, navigation start and load, observation start and finish (including any wait for consent evidence), and response completion. Those boundaries can separate queue/setup, page load, observation and remaining API time. Neither November total can be split retrospectively without its trace. The available timings do not establish whether a 10-second target is feasible.
