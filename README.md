# archives-lite demo

A demo of [archives-lite](https://github.com/nakamura196/archives-lite): a finding-aid site for four collections of the
National Archives of Japan (太政官・内閣関係, 28,074 records), built from the single CSV file `site/records.csv`.

- Site: https://nakamura196.github.io/archives-lite-demo/
- Documentation: https://nakamura196.github.io/archives-lite/

## How it is built

`site/` holds the data and settings. On every push to `main`, `.github/workflows/pages.yml` checks out archives-lite at the
commit named in `ENGINE_REF`, builds the site from `site/` and publishes it on GitHub Pages. Image sizes are read from
`site/image-sizes.json`, so the build sends no request to the National Archives server.

## Data and credit

The records are the catalogue data of the National Archives of Japan Digital Archive (CC0), rearranged for archives-lite.
Images are linked by URL and not stored here. Source, terms and what was changed: [site/README.md](site/README.md).

国立公文書館所蔵。
