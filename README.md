# logo-assets

A static, categorized collection of **685 logo PNGs**. Each file is stored in a category folder and named with a normalized logo name plus its SVGL catalog ID, which keeps duplicate names distinct.

## Browse categories

| Category | PNGs |
| --- | ---: |
| `adobe` | 56 |
| `ai` | 68 |
| `analytics` | 5 |
| `authentication` | 3 |
| `browser` | 12 |
| `cms` | 10 |
| `community` | 7 |
| `compiler` | 8 |
| `config` | 1 |
| `crypto` | 22 |
| `cybersecurity` | 2 |
| `database` | 20 |
| `design` | 17 |
| `devtool` | 11 |
| `education` | 8 |
| `entertainment` | 9 |
| `framework` | 49 |
| `google` | 17 |
| `hardware` | 1 |
| `hosting` | 11 |
| `iot` | 1 |
| `language` | 35 |
| `library` | 69 |
| `marketplace` | 7 |
| `microsoft` | 1 |
| `music` | 4 |
| `payment` | 3 |
| `platform` | 5 |
| `secrets` | 1 |
| `social` | 25 |
| `software` | 193 |
| `sync-engine` | 1 |
| `themes` | 1 |
| `vercel` | 1 |
| `voidzero` | 1 |

## Get an image

Fetch a file directly from GitHub Raw. For example:

```text
https://raw.githubusercontent.com/itsfizys/logo-assets/main/software/stripe-662.png
```

Use [`index.json`](./index.json) for the category counts and complete catalog. Each item includes its name, category, repository path, direct raw URL, and source asset URL. In code, construct a URL from the `base_url` value and an item's `path`.

## Format and variants

The files are 512 × 512 transparent PNGs. For catalog entries with light/dark alternatives, the light variant was selected where available. Each logo is placed under the first category listed for it in the source catalog; this repository contains one PNG per catalog entry.

## Source and rights

The logo artwork was retrieved from the [SVGL logo catalog](https://api.svgl.app/). Brand names and artwork remain the property of their respective owners. This repository is a static export; inclusion does not imply endorsement or grant additional rights to use any brand asset. Check the relevant brand guidelines before reuse.
