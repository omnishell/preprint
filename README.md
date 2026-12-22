```python
                                                   /00             /00
                                                  |__/            | 00
  /000000   /000000   /000000   /000000   /000000  /00 /0000000  /000000
 /00__  00 /00__  00 /00__  00 /00__  00 /00__  00| 00| 00__  00|_  00_/
| 00  \ 00| 00  \__/| 00000000| 00  \ 00| 00  \__/| 00| 00  \ 00  | 00
| 00  | 00| 00      | 00_____/| 00  | 00| 00      | 00| 00  | 00  | 00 /00
| 0000000/| 00      |  0000000| 0000000/| 00      | 00| 00  | 00  |  0000/
| 00____/ |__/       \_______/| 00____/ |__/      |__/|__/  |__/   \___/
| 00                          | 00
| 00                          | 00
|__/                          |__/
```

# About

`preprint` is an academic preprint and publication management tool for the [Omni framework](https://github.com/omnishell/omni). It searches, inspects, downloads, transfers, and publishes papers across arXiv, Zenodo, HAL, ORCID, and supported source providers.

# Install

## Dependencies

- `bash`, `awk`, `curl`, `sort`, `tar`
- Optional: `fzf` (interactive pickers), `nc` (OAuth callback)

## Installation

```bash
omni providers install omni
omni tools use preprint --provider omni
```

# Basic Usage

```bash
# Configure a provider
preprint db set zenodo --token "$ZENODO_TOKEN"

# Search and download a paper
preprint search "quantum error correction" -d arxiv
preprint download 2301.00001 -d arxiv -o ./papers/

# Send a manuscript
preprint paper send paper.pdf -d zenodo -m paper.meta
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc preprint`.
