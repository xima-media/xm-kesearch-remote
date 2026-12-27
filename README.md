> [!IMPORTANT]
> This extension is no longer maintained and the repository is archived. Its successor is the `sitemap` adapter of
> [xima/xima-typo3-kesearch-extended](https://github.com/xima-media/xima-typo3-kesearch-extended) for TYPO3 13.4 and
> 14.3 with ke_search 7.5, which indexes websites by their sitemap during the normal ke_search indexing run, without a
> separate fetch task or file cache. See
> [Indexing a website by its sitemap](https://docs.typo3.org/p/xima/xima-typo3-kesearch-extended/main/en-us/ExternalSources/Index.html#external-sources-sitemap).

# TYPO3 extension `xm_kesearch_remote`

This extension adds a new indexer for [ke_search](https://extensions.typo3.org/extension/ke_search) that fetches and indexes remote websites. The remote website needs to offer a `sitemap.xml`.

## Installation

```
composer require xima/xm-kesearch-remote
```

## Configuration

Create a new indexer and select `xm_kesearch_remote`. Add the URL to the remote sitemap which contains the links to index.

![Remote Indexer Backend](Documentation/Images/remote-indexer.jpg)

The indexer will crawl all links in the sitemap and cache the fetched content as json files. In the extension configuration you can change the cache directory.

To reduce the amount of downloaded data, you can filter the DOM with a css-like filter in the `Filter` field.

You can select a specific language the indexed data will be assigned to.


