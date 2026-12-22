# Omni Preprint Manager (`preprint`)

# About

`preprint` is an academic preprint and publication manager for the [Omni Shell Framework](https://github.com/omnishell/omni). It provides a unified CLI and interactive `fzf` interface across four major scholarly platforms:

- **arXiv** (`arxiv`) — Search, metadata inspection, PDF download, and SWORD/package submission preparation.
- **Zenodo** (`zenodo`) — REST API integration (production and sandbox) for listing depositions, searching records, inspecting metadata, downloading PDFs, uploading files, and publishing records.
- **HAL** (`hal`) — Open archive search, author publication listing, metadata inspection, PDF downloading, and SWORD v2 (`hal+xml` / `zip`) deposit support.
- **ORCID** (`orcid`) — Public and authenticated v3.0 API support for searching researchers, browsing author profiles, inspecting works, adding new work metadata records, and automatically resolving external DOIs/arXiv IDs to downloadable PDFs.

## Key Features

- **Unified Multi-Database Interface**: Use the same commands (`database`, `list`, `get`, `search`, `download`, `send`) across `arxiv`, `zenodo`, `hal`, and `orcid`.
- **Interactive `fzf` Pagination & Actions**: Browse search results and profile entries interactively with in-menu pagination (`..` for previous page, `...` for next page), press `Enter` to inspect full abstract/metadata, or press `Ctrl-D` to immediately download the PDF.
- **Cross-Repository PDF Resolution**: When downloading a record from ORCID or HAL that references an arXiv ID or external open-access PDF, `preprint` automatically resolves and fetches the PDF.
- **Persistent Credential Management**: Store profile IDs, API tokens, and sandbox settings cleanly in `$OMNIRC` (`PREPRINT_CONF`) or provide them via environment variables.

## Prerequisites

- `curl`, `awk`, `sort`, `tar`
- `fzf` (optional, recommended for interactive `search`, `get`, and `download` menus)

---

# Install

## Via the Official `omni` Provider

```bash
omni providers install omni
omni tools use preprint --provider omni
```

## From a Local Directory

```bash
omni tools use -p /path/to/omni/preprint
```

## Directly from GitHub

```bash
omni tools use -u https://github.com/omnishell/preprint.git
```

---

# Usage

```bash
preprint <database|list|get|search|download|send> [options]
```

## 1. Database & Credential Configuration (`preprint database`)

Configure profile identifiers, API tokens, or credentials for `arxiv`, `zenodo`, `hal`, and `orcid`. Settings are persisted in `$OMNIRC` (`PREPRINT_CONF`).

```bash
# View configuration status for all supported databases
preprint database ls
preprint db ls

# Show provider capabilities (deposit/update/publish/source/auth)
preprint db providers

# Configure arXiv profile / SWORD credentials
preprint database set arxiv --profile <author_id> [--orcid <orcid_id>] [--user <user>] [--pass <pass>]

# NOTE: `preprint send/update -d arxiv` uses arXiv's SWORD deposit API, which
# arXiv restricts to approved proxy submitters. A normal arxiv.org account
# cannot deposit through SWORD even with valid credentials; request access from
# https://arxiv.org/support/general_help first. SWORD Basic auth expects the
# arXiv username shown at https://arxiv.org/user/ (case-sensitive, and not
# necessarily the account email), and each deposit must include a
# corresponding-author email (--email or an `email:` metadata field).

# Configure Zenodo access token / API key and sandbox mode
preprint database set zenodo --token <zenodo_access_token> [--sandbox|--no-sandbox]
# --api-key is accepted as an alias for --token
preprint database set zenodo --api-key <zenodo_api_key>

# Configure HAL author ID (idHal) and credentials
preprint database set hal --profile <idhal_or_name> [--orcid <orcid_id>] [--user <user>] [--pass <pass>]

# Configure ORCID iD and OAuth client credentials (for writing works)
preprint database set orcid --profile <0000-0000-0000-0000> \
  --client-id <orcid_client_id> \
  --client-secret <orcid_client_secret> \
  [--redirect-uri <registered_redirect_uri>] \
  [--sandbox|--no-sandbox]

# Authorize the client and store the resulting access/refresh tokens
# Default scope is /authenticate (read-only)
preprint database auth orcid

# To add/update works, authorized Member API credentials must request:
preprint database auth orcid --scope /activities/update

# A pre-existing bearer token can still be supplied directly
preprint database set orcid --profile <0000-0000-0000-0000> --token <orcid_token>

# Remove stored configuration for a database
preprint database rm <arxiv|zenodo|hal|orcid>
```

`preprint db auth orcid` runs the three-legged ORCID OAuth flow. It prints an
authorization URL using the configured client ID, scope, and redirect URI;
after authorizing, paste the redirected URL or authorization code back into
the terminal. The access token and refresh token are stored in `$OMNIRC`.
The redirect URI must exactly match one registered for the ORCID client.

The default scope is `/authenticate`, matching a standard ORCID Public API
client. Adding or updating works requires ORCID Member API credentials and the
`/activities/update` scope.

When sending to Zenodo with `--from <url>` and no local file, `preprint`
downloads the source PDF automatically. For example:

```bash
# Cross-post a Hexagon paper to Zenodo (creates a draft)
preprint paper send -d zenodo --from https://hexagonmath.org/abs/2612.00951

# Create and publish immediately
preprint paper send -d zenodo --from https://hexagonmath.org/abs/2612.00951 -p
```

### Supported Environment Variable Overrides

You can also supply credentials via environment variables:

- **arXiv**: `ARXIV_PROFILE`, `ARXIV_ORCID`, `ARXIV_USER`, `ARXIV_PASS`
- **Zenodo**: `ZENODO_TOKEN` (or `ZENODO_API_KEY`), `ZENODO_ORCID`, `ZENODO_SANDBOX=1`
- **Hexagon**: `HEXAGON_TOKEN`, `HEXAGON_PROFILE`, `HEXAGON_ORCID`, `HEXAGON_API_URL`, `HEXAGON_SANDBOX=1`
- **HAL**: `HAL_PROFILE`, `HAL_ORCID`, `HAL_USER`, `HAL_PASS`, `HAL_TOKEN`
- **ORCID**: `ORCID_ID` (or `ORCID_PROFILE`), `ORCID_TOKEN`, `ORCID_CLIENT_ID`, `ORCID_CLIENT_SECRET`, `ORCID_REDIRECT_URI`, `ORCID_OAUTH_SCOPE`, `ORCID_SANDBOX=1`, `ORCID_INSECURE=1`

---

## 2. Listing Your Publications (`preprint list`)

List publications associated with your configured profile/account in a database:

```bash
preprint list [entries] <arxiv|zenodo|hal|orcid> \
  [-s|--sort <time|alpha>] \
  [-r|--reverse] \
  [-n|--max <N>]
```

**Examples:**

```bash
# List your latest 20 arXiv preprints sorted by date
preprint ls arxiv -s time -n 20

# List your Zenodo depositions in alphabetical order
preprint ls zenodo -s alpha

# List works on your configured ORCID profile
preprint ls orcid
```

---

## 3. Searching Databases (`preprint search`)

Query `arxiv`, `zenodo`, `hal`, or `orcid` by keyword, title, author, or identifier:

```bash
preprint search <query> -d|--database <arxiv|zenodo|hal|orcid> \
  [-s|--sort <time|alpha>] \
  [-r|--reverse] \
  [-n|--max <page_size>] \
  [-D|--download] \
  [-o|--output <path>] \
  [-l|--no-fzf]
```

- By default, results open in an interactive `fzf` viewer:
  - Select `... (Next Page)` or `.. (Prev Page)` to paginate through remote API results.
  - Press `Enter` on an entry to view detailed metadata (and optionally download its PDF, or browse an author's works when searching `orcid`).
  - Press `Ctrl-D` on an entry to immediately download its PDF.
- Pass `-l` / `--no-fzf` for plain non-interactive terminal output.
- Pass `-D` / `--download` to proceed directly to PDF download upon selection.

**Examples:**

```bash
# Interactive search on arXiv with 25 results per page
preprint search "quantum error correction" -d arxiv -n 25

# Non-interactive search on HAL
preprint search "homomorphic encryption" -d hal --no-fzf

# Search researchers on ORCID and browse their publications interactively
preprint search "Ada Lovelace" -d orcid
```

---

## 4. Inspecting Entry Details (`preprint get`)

Fetch and display complete metadata (title, authors, publication date, DOI, abstract, PDF link) for a specific record ID, or pick interactively from your profile entries if `<id>` is omitted:

```bash
preprint get [<id>] -d|--database <arxiv|zenodo|hal|orcid> \
  [-D|--download] \
  [-o|--output <path>] \
  [-s|--sort <time|alpha>] \
  [-r|--reverse] \
  [-n|--max <N>]
```

**Examples:**

```bash
# Inspect a specific arXiv preprint and prompt to download
preprint get 2301.00001 -d arxiv -D

# Interactively pick one of your Zenodo records to inspect
preprint get -d zenodo
```

---

## 5. Downloading PDFs (`preprint download`)

Download the PDF for a specific entry ID (or choose interactively from your configured profile if `<id>` is omitted):

```bash
preprint download [<id>] -d|--database <arxiv|zenodo|hal|orcid> [-o|--output <file_or_dir>]
preprint dl [<id>] -d|--database <arxiv|zenodo|hal|orcid> [-o|--output <file_or_dir>]
```

**Examples:**

```bash
# Download an arXiv PDF to ./papers/
preprint dl 2301.00001 -d arxiv -o ./papers/

# Download a HAL record PDF
preprint download hal-01234567 -d hal
```

---

## 6. Submitting & Publishing Works (`preprint send`)

Upload a manuscript/archive or register a publication metadata record (`send`, `push`, or `publish`):

```bash
preprint send [<file>|-f|--from <url>] -d|--database <arxiv|zenodo|hal|orcid> \
  [-m|--meta <meta_file>] \
  [-t|--title <title>] \
  [-a|--author "Last, First; Last2, First2"] \
  [--orcid "0000-...;0000-..."] \
  [-A|--abstract <abstract_text>] \
  [-c|--category <category>] \
  [--doi <doi>] \
  [--id <provider:id>] \
  [--url <url>] \
  [--journal <journal_title>] \
  [--type <work_type>] \
  [--date <YYYY-MM-DD>] \
  [--dry-run] \
  [--publish]
```

### Cross-Posting (`preprint paper transfer`)

Transfer entries between providers without manually supplying every metadata field:

```bash
# Transfer one entry
preprint paper transfer --from zenodo --to hal --id 4031161 -c math.CT

# Transfer all published entries
preprint paper transfer --from arxiv --to zenodo --all -y

# Preview without writing anything
preprint paper transfer --from hexagon --to arxiv --all -c math.CT --dry-run

# Include drafts and filter by title
preprint paper transfer --from zenodo --to orcid --all --include-drafts \
  --filter "Hilbert"
```

Use `preprint db providers` to see which providers support deposit, update, publish, removal, source fetching, and authentication.

HAL's SWORD API does not support draft staging (`In-Progress`). Sends and
transfers to HAL are submitted directly to HAL's validation workflow, so
`-p/--publish` does not apply to HAL. HAL also requires at least one affiliated
author: `preprint` uses `--affiliation`/metadata `affiliation` when provided,
and otherwise resolves the first available author ORCID's current employment.
Affiliation names are resolved to registered HAL/AURéHAL structure IDs before
submission. HAL SWORD deposits also require the HAL account (or token owner)
to have accepted the current Terms of Use at <https://hal.science/cgu>; if not,
HAL returns HTTP 403 until they are accepted.

When the source record exposes author ORCID iDs (Hexagon Math, Zenodo, and
Crossref DOI records do), transfers forward them to the target provider. For
example, a Hexagon paper sent to Zenodo keeps each author's `orcid` in the
Zenodo creator metadata; HAL receives `<idno type="ORCID">` per author.

For local-file sends with no source metadata, Zenodo, HAL, and Hexagon can use
a fallback ORCID iD stored for the target; it is attached to the first author:

```bash
preprint db set zenodo --orcid 0000-0002-1825-0097
preprint send paper.pdf -d zenodo -m paper.meta
```

Passing `--orcid` directly to `send` (a semicolon-separated list aligned with
`--author`) overrides the configured fallback.

`--dry-run` can also be used directly with `send`:

```bash
preprint paper send -d arxiv -f https://zenodo.org/records/4031161 \
  -c math.CT --dry-run
```

### Metadata File Format (`-m|--meta`)

Instead of passing every flag on the command line, you can provide a `key: value` metadata file:

```yaml
title: Optimal Bounds for Distributed Consensus
authors: Doe, Jane; Smith, John
orcid: 0000-0002-1825-0097;0000-0003-3717-6774
abstract: We present a tight lower bound...
category: cs.DC
doi: 10.5281/zenodo.1234567
date: 2025-05-01
```

**Examples:**

```bash
# Upload a draft PDF and metadata to Zenodo (creates draft deposition; add --publish to finalize)
preprint send paper.pdf -d zenodo -m paper.meta

# Add a new publication work record to your ORCID profile
preprint send -d orcid \
  --title "Optimal Bounds for Distributed Consensus" \
  --type "preprint" \
  --id arxiv:2505.00001 \
  --date "2025-05-01"

# Or pass just a publication URL and let `preprint` collect the metadata
preprint send -d orcid -f https://zenodo.org/records/1234567
preprint send -d orcid --from https://hal.science/hal-02907902
preprint send -d orcid https://arxiv.org/abs/2505.00001
```

`-f/--from` identifies the source record to resolve; `--url` sets an explicit work URL.
When only a source URL is supplied, `preprint` resolves metadata for supported sources:

- arXiv URLs (`arxiv.org/abs/...`, `arxiv.org/pdf/...`)
- Zenodo records and DOI URLs (`zenodo.org/records/...`, `10.5281/zenodo...`)
- HAL URLs (`hal.science/...`)
- Hexagon Math URLs (`hexagonmath.org/abs/...`)
- Other DOI URLs via Crossref

Explicit flags and metadata-file values override resolved values.
