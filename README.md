# Property Locator

Property Locator searches Israeli rental and purchase listings and checks whether a Yad2 ad is still live. This repository publishes the standalone CLI binaries. The source repository is private.

The program looks up Yad2 and Madlan by default. `--source all` also searches Homeless, Komo, OnMap, Ashtrom, and Facebook Marketplace. Yad2 and Madlan use the same filters as their websites. The other sources use the filters their public pages expose. A filter a source cannot apply is reported as a warning. A missing fact is not treated as a match.

One file is enough to run a search. The binary does not need Node, Bun, or a browser installed for a saved session. If a site challenges the request and no saved session exists, the CLI opens Chrome or Edge once so you can pass that check, then saves the session for later runs.

## Download

Latest release: https://github.com/TGilany/property-locator-releases/releases/latest

| Platform | File |
| --- | --- |
| macOS (Apple Silicon) | [property-locator-darwin-arm64](https://github.com/TGilany/property-locator-releases/releases/latest/download/property-locator-darwin-arm64) |
| macOS (Intel) | [property-locator-darwin-x64](https://github.com/TGilany/property-locator-releases/releases/latest/download/property-locator-darwin-x64) |
| Linux (x64) | [property-locator-linux-x64](https://github.com/TGilany/property-locator-releases/releases/latest/download/property-locator-linux-x64) |
| Linux (ARM64) | [property-locator-linux-arm64](https://github.com/TGilany/property-locator-releases/releases/latest/download/property-locator-linux-arm64) |
| Windows (x64) | [property-locator-windows-x64.exe](https://github.com/TGilany/property-locator-releases/releases/latest/download/property-locator-windows-x64.exe) |
| Checksums | [SHA256SUMS.txt](https://github.com/TGilany/property-locator-releases/releases/latest/download/SHA256SUMS.txt) |

Linux or macOS:

```bash
curl -L "https://github.com/TGilany/property-locator-releases/releases/latest/download/property-locator-linux-x64" -o property-locator
chmod +x property-locator
./property-locator --help
```

On macOS, download `property-locator-darwin-arm64` or `property-locator-darwin-x64` instead, then `chmod +x` that file. On Windows, download the `.exe` and run it from a terminal.

Check the file against `SHA256SUMS.txt` before you rely on it:

```bash
sha256sum -c SHA256SUMS.txt
```

Older releases used `rental-locator-*` filenames. Current releases use `property-locator-*`.

## What a run does

A search reads listings from the selected marketplaces and prints them. On a terminal it opens an interactive table. When you pipe the output, or pass `--json`, it prints JSON. `--pretty` forces the table even when stdout is not a terminal.

The default search is rentals on Yad2 and Madlan together. Listings without photos are hidden unless you pass `--no-image-only`. A quiet-area preference is on unless you pass `--no-prefer-quiet`. If one site fails, listings from the other site are still shown, with a warning.

`--purpose buy` or `--deal forsale` searches purchases. Ashtrom publishes rentals only and is skipped for a buy search.

```bash
# Tel Aviv apartments, 4,000–9,000 NIS
./property-locator --city 5000 --min-price 4000 --max-price 9000 --property apartment --json

# A city name is mapped to the Yad2 city id
./property-locator --city "hod hasharon" --min-rooms 3 --max-price 9000 --json

# Madlan only
./property-locator --source madlan --city "הוד השרון" --min-rooms 3 --max-price 8000 --json

# Hebrew or English, parsed locally
./property-locator --query "דירת 3 חדרים בהוד השרון עד 8000 עם חניה" --json
./property-locator --query "3 rooms in Hod Hasharon up to 8000 with parking" --dry-run
```

`--dry-run` prints the resolved filters as JSON and does not contact a marketplace.

`--query` recognizes cities in the built-in catalog, rent or buy, room counts and ranges (`4+`, `4 ומעלה`), floor ranges (`קומה 4-50`), budgets (`up to 8000`, `8k`, `8,000`), and common amenities (`חניה`, `parking`, `lift`, `safe room`, `ממ״ד`). An explicit flag wins over the same value parsed from the query. A price is applied only when the wording states a bound. A query that matches nothing, and that has no explicit filters, stops with guidance instead of searching the whole country.

Paste a marketplace search URL and the CLI copies its filters and infers the source:

```bash
./property-locator --url "https://www.yad2.co.il/realestate/rent/tel-aviv-area?city=5000&minPrice=4000"
./property-locator --url "https://www.madlan.co.il/for-rent/הוד-השרון-ישראל"
```

Do not combine a search URL with `--source both` or `--source all`.

## Check that a Yad2 ad is still live

A listing that appeared in search can already be gone. Before you rely on a Yad2 ad, check that token in the same run:

```bash
./property-locator --source yad2 --item vk00dc90 --json
./property-locator --item token1,token2 --json
./property-locator --url "https://www.yad2.co.il/realestate/item/vk00dc90" --json
```

`--item` accepts one token or a comma-separated list. A Yad2 item URL works too, both `https://www.yad2.co.il/realestate/item/<token>` and `https://www.yad2.co.il/item/<token>`. Several tokens share one session. The command always prints one JSON document, in input order, including on a terminal.

`status` is one of:

| Status | Meaning |
| --- | --- |
| `live` | The item payload says the ad is active now (`statusId` 1, or an equivalent active marker). `listing` uses the same shape as a search result. |
| `gone` | The ad was removed, or Yad2 returned a non-active status. `listing` is null. |
| `blocked` | Yad2 returned a bot-validation page. That is neither live nor gone. |
| `error` | The response was ambiguous. The result includes `message`. |

`verifiedVia` is `item` when the item payload itself was read. It is `search` only when the item endpoint could not be classified and a fresh search page still contained that token. A token missing from that page stays `error`. Absence does not prove the ad is gone.

Exit 0 means every token was `live` or `gone`. Exit 2 means at least one token was `blocked` or `error`; the JSON is still printed. Exit 1 means the arguments are invalid. Search flags such as `--city` are rejected in an item check, so a typo cannot fall through into a broad search. `--raw` adds the marketplace payload on each result. `--dry-run` prints the tokens and does not contact Yad2.

The listing includes price, rooms, address, dates, photos, seller type, and the structured details used by search. Shelter facts are separate: `checks.shelter.unit` is an in-unit safe room (ממ״ד, from `inProperty.includeSecurityRoom`), `checks.shelter.building` is a building shelter, and `checks.shelter.floor` is a floor shelter.

## Local web UI

```bash
./property-locator ui
./property-locator ui --port 3000
```

This serves the bundled search UI on `127.0.0.1` only. The default port is 3000. The terminal prints the URL when the server starts.

## Filters

`./property-locator --help` lists every flag. The ones used most often:

| Flag | Effect |
| --- | --- |
| `--source <name>` | `both` (default: Yad2 + Madlan), `all`, or one of `yad2`, `madlan`, `homeless`, `komo`, `onmap`, `ashtrom`, `facebook` |
| `--purpose rent\|buy` | Rent or buy. `--deal rent\|forsale` is the same choice. |
| `--city <id-or-name>` | City id or name. Comma-separated names search each city with the same other filters. |
| `--min-price`, `--max-price` | Price bounds |
| `--min-rooms`, `--max-rooms` | Room bounds |
| `--min-floor`, `--max-floor` | Floor bounds |
| `--min-sqm`, `--max-sqm` | Area in square meters |
| `--property <list>` | `apartment`, `garden`, `house`, `penthouse`, `duplex`, `studio`, `unit`, `basement`, `triplex`, `semi-detached`, `tourism`, `sublet`, or a Yad2 id |
| `--features <list>` | Amenities such as `parking`, `elevator`, `balcony`, `shelter`, `furniture`. Hebrew aliases such as `חניה` and `ממ״ד` map onto those names. |
| `--seller private,agent` | Private sellers, agencies, or both |
| `--immediate` | Available now |
| `--no-fee` | No broker fee, where the source publishes that fact |
| `--page <n>` | Result page. The default is 1. A Madlan page is 50 listings. |
| `--json` | Print JSON. This is already the default when stdout is not a terminal. |
| `--no-image-only` | Keep listings that have no photos |
| `--no-prefer-quiet` | Do not prefer a quiet area |
| `--no-harvest` | Do not open a browser when a site blocks the request |

## Sessions

Yad2 and Madlan sit behind bot checks. The CLI stores a session next to the directory where you run it: `.yad2-cookies`, `.madlan-cookies`, and `.<source>-cookies` for the other sources. A later search reuses that file and does not open a browser.

When the file is missing or rejected, the CLI harvests a session once in a headless Chrome or Edge window. If the site still shows a challenge, a visible window opens for you to complete it. The window closes after the session is saved. `--harvest` refreshes the session on purpose. `--no-harvest` refuses to open a browser and fails that request instead.

`--cookie`, `--cookie-file`, `--token`, and `--uzlc` supply a session for a single marketplace. `--uzlc` is the Yad2 request header. Do not share those files. They are credentials for your browser session.

## Optional services

Both are off unless you set them. Put them in the environment, or in a `.env` file in the directory where you start the CLI. The binary reads that file and does not print the values.

`TYPESAFE_API_KEY` enables AI interpretation of unfamiliar query wording, duplicate matching across Yad2 and Madlan, quietness classification, and `--prefer` ranking. Without a key, the local parser and explicit flags still run. `--no-typesafe` skips the AI calls even when a key is set.

`DATAIMPULSE_PROXY` is an optional residential HTTP proxy (`http://login:password@host:port`). Marketplace requests start on a direct connection. After a site blocks one source, later requests for that source can retry through the proxy. `--proxy-first` uses the proxy from the first request. Leave the variable unset to stay on a direct connection. The CLI stops using the proxy at the plan cap and continues those requests directly.

## Interactive table

In the table: `↑` and `↓` move, Enter opens the listing, `←` and `→` change page, `r` reloads, `q` quits. `Tab` opens settings for sources, language, TypeSafe, the quiet preference, and photos. Click a row to select it. Double-click, or press `d`, for details. Inside details, Enter opens the selected link in your browser.

The seller column shows `פרטי` for a private seller and `נדל"ן` for an agency. `-` means the feed did not say. A merged Yad2 and Madlan row keeps both links. When one is private and the other is an agency, the row shows both.
