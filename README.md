# PajeeSEO.online V4 Debug/Fix

This version fixes the common deployment issue where Keyword/Visibility works but PageSpeed does not return stable results.

## What changed

- PageSpeed now runs **mobile and desktop as separate API calls** instead of one long backend request.
- Input URLs are normalized to **HTTPS** when possible, because `http://` redirects often cause PageSpeed or Cloudflare fetch failures.
- The UI now shows PageSpeed progress step-by-step and displays the exact backend error if a strategy fails.
- The API retries PageSpeed without an API key if the configured key has referrer/quota/permission restrictions.
- Organic Visibility reuses Step 1 keyword ranking data to save SERP API quota.
- `/api/seo?action=diagnostics` remains available for checking env variables and API health.

## Vercel Environment Variables

Add these in Vercel Project Settings > Environment Variables, then redeploy:

```txt
PAGESPEED_API_KEY=your_google_pagespeed_api_key
SERPAPI_KEY=your_serpapi_key_optional
SERP_COUNTRY=pk
SERP_LANGUAGE=en
GOOGLE_CSE_API_KEY=optional_existing_google_cse_key
GOOGLE_CSE_ID=optional_existing_cse_id
```

## Test URLs after deploy

Replace the domain and keyword with your own:

```txt
/api/seo?action=health
/api/seo?action=diagnostics&url=https://rosastores.pk/&keyword=rosa%20store
/api/seo?action=pagespeed&url=https://rosastores.pk/&strategy=mobile
/api/seo?action=pagespeed&url=https://rosastores.pk/&strategy=desktop
/api/seo?action=audit&url=https://rosastores.pk/
```

## Important

If PageSpeed fails only for one specific website, open the same URL in Google PageSpeed Insights manually. Some Cloudflare/firewall rules block Google's Lighthouse fetcher or slow down the main resource.
