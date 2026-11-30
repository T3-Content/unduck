# Unduck

DuckDuckGo's bang redirects are too slow. Add the following URL as a custom search engine in your browser to use all of DuckDuckGo's bangs, but much faster.

```
https://unduck.link?q=%s
```

## Why is it so much faster?

DuckDuckGo handles its redirects server-side. Its DNS is... not always great. The result is that redirects often take ages.

I've solved this by doing all the work client-side. Once you've visited https://unduck.link, the page is cached and doesn't need to be downloaded again unless the cache is cleared or invalidated. Your device does the redirects, not me.

The redirect code is inline in the HTML, along with the 150 most popular bangs. Searches with one of those bangs, or with no bang at all, redirect before anything else loads. The remaining bangs require just one additional cached file (`public/bangs.txt`).

## Bangs

The bang list comes from DuckDuckGo. To update it, run `pnpm sync-bangs` and commit the result.

To add or override a bang, edit `scripts/custom-bangs.json` and run `pnpm sync-bangs`.
